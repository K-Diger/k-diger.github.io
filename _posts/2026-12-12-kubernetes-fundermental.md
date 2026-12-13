---

title: "쿠버네티스를 받치는 기술"
date: 2026-12-12
categories: [Kubernetes]
tags: [Kubernetes]
layout: post
toc: true
math: false
mermaid: true
series: kubernetes
series_order: 0

---

## Process

리눅스의 실행단위는 `task_struct`로 관리된다. 프로세스는 하나 이상의 쓰레드를 포함하고 있고 쓰레드는 주소/공간/파일 디스크립터 등 여러 자원을 공유할 수 있다.

- `fork()`는 호출한 task와 유사한 자식 프로세스를 만든다. 메모리는 보통 Copy-on-Write(COW, 실제 쓰기가 발생할 때 페이지를 복사하는 방식)로 공유하다가 변경 시 분리한다.
- `clone()`은 flag로 주소/공간/파일디스크립터 등의 공유 여부를 더 세밀하게 지정한다. 리눅스 쓰레드 생성도 이 동작을 사용한다.
- `execve()`는 현재 프로세스의 실행 이미지를 새 프로그램으로 교체한다. PID는 유지되지만 코드/데이터/스택 등 주소 공간은 새 실행 파일 기준으로 구성된다.
- `wait()`계열은 부모가 자식 종료 상태를 회수한다. 종료된 자식의 상태를 부모가 회수하지 않으면 좀비가 남을 수 있다.

컨테이너의 PID 1은 해당 PID namespace내의 첫 프로세스이다. Host에서 같은 task는 다른 PID로 보일 수 있고 컨테이너 PID 1은 signal 전달과 종료된 자식 회수(reaping)에 주의해야한다.

## Namespace

Namespace는 프로세스가 바라보는 커널 자원의 **이름과 가시 범위**를 분리한다. 컨테이너마다 별도 커널이 생기는 것이 아니라 Host 커널의 namespace 기능을 사용한다.

- **PID 네임스페이스**는 프로세스가 바라보는 PID 번호 공간을 분리한다. 즉, 컨테이너 내부의 PID 1은 HOST의 PID1과 다른 프로세스인 것이다.
- **네트워크 네임스페이스**는 인터페이스, IP주소, 라우트, neighbor table, socket, port space 등 네트워크 상태를 분리한다. 
POD단위 네트워크 모델에서는 같은 POD의 컨테이너가 네트워크 네임스페이스를 공유한다.
  - **Interface**는 `eth0`, `lo`, `veth`처럼 패킷을 주고받는 네트워크 장치의 논리적인 접점이다.
  - **IP address**는 L3에서 목적지 네트워크가 Host를 식별하는 주소이다.
  - **Route Table**는 목적지 IP에 대해 다음 홉과 출력 Interface를 결정하는 경로 표이다.
  - **ARP**는 IPv4에서 같은 L2 링크의 IP주소에 대응하는 MAC 주소를 알아내는 프로토콜이다.
  - **NDP**는 IPv6에서 Neighbor Solicitation/Advertisement등을 통해 이웃 주소와 도달 가능성을 확인하는 프로토콜이다.
  - **Socket**은 애플리케이션이 TCP/UDP 통신을 위해 여는 커널 엔드포인트이다. local/remote, IP/port, Protocol, State등이 연결된다.
  - **Port**는 IP 주소 하나 안에서 어느 애플리케이션 socket으로 전달할지 구분하는 Transport 계층의 식별자이다.
  - Route Table이 어느 다음 홉으로 보낼지 결정하고 neighbor table은 그 다음 홉의 MAC주소가 무엇인지 찾는다.
- **마운트 네임스페이스**는 프로세스가 보는 마운트 목록을 분리한다. 어떤 파일시스템이 어떤 경로에 연결되어 있는지를 독립적으로 구성한다.
- **UTS 네임스페이스**는 hostname과 NIS domain name관점을 분리한다. DNS에 이름과 자동 등록하는 기능은 아니다.
- **IPC 네임스페이스**는 시스템 V IPC 객체와 POSIX message queue의 이름 공간을 분리한다.
- **유저 네임스페이스**는 namespace 안 UID/GID를 Host UID/GID와 별도로 매핑한다. 컨테이너 내부 UID 0을 Host의 비특권 UID에 대응시킬 수 있다.
- **Cgroup 네임스페이스**는 프로세스가 보는 cgroup경로의 관점을 분리한다. 실제 자원 제한은 cgroup controller가 수행한다.
- **Time 네임스페이스**는 monotonic/boottime clock의 offset 관점을 분리한다.

Kubernetes의 Namespace API객체는 Pod, Service, ConfigMap 등 Kubernetes리소스를 이름/권한/범위로 나누는 논리적 경계이고 리눅스 네임스페이스와 다른 계층이다.

따라서 Kubernetes Namespace를 만들었다해서 리눅스의 별도 커널이 생기는 것은 아니다.

또한, 네임스페이스가 있다고해서 보안 격리가 갖춰지는 것은 아니고, `capabilites`, `seccomp`, `LSM`, `User Namespace`, `read-only filesystem`, `device` 접근통제를 같이 봐야한다.

## Cgroup

Cgroup은 프로세스를 계층으로 묶어 CPU/Memory/IO/Process 같은 자원을 계측하고 제한한다. 네임스페이스가 자원의 가시성을 분리한다면 Cgroup은 사용량과 상한을 제한한다.

- `cpu.max`는 quota/period 형식의 CPU 상한으로, 예를 들어 50000 100000은 100ms 주기마다 50ms의 CPU 시간만 허용하므로 약 0.5 CPU에 해당한다.
- `cpu.weight`는 CPU 경쟁 상황에서 상대적인 실행 비중을 정한다. 절대 상한이 아니다.
- `cpu.stat`는 사용 시간과 throttling 관련 카운터를 확인하는 파일이다.
- `CPU throttling`은 cgroup이 quota를 소진해 다음 period까지 CPU 실행이 제한되는 현상으로, CPU limit을 설정했다고 애플리케이션이 항상 일정한 처리량을 보장받는 것은 아니다.
- `memory.current`은 해당 cgroup의 현재 메모리 사용량이다.
- `memory.max`hard limit이 아니라 메모리 사용을 억제하는 경계다. 초과하면 reclaim과 throttling 성격의 압박이 발생할 수 있다.
- `Memory reclaim`은 커널이 page cache 등 회수 가능한 메모리를 확보하는 과정이다.
- `memory.events`는 high/max/OOM 등 메모리 제한과 관련된 이벤트 카운터이다.
- `io.max, io.weight`는 block I/O의 속도 상한과 경쟁 시 상대 가중치이다.
- `pids.max` cgroup 안에서 생성할 수 있는 process/thread 수 제한이다.

- CPU limit이 높아도 CPU quota때문에 throttling이 생길 수 있다.
- 커널의 CPU 스케줄러는 실행 가능한 Task 중 다음에 CPU를 사용할 Task를 선택한다. 
- Run Queue는 CPU에서 실행되기를 기다리는 Task 대기열이다.
- 컨텍스트 스위치는 CPU가 한 Task의 실행 상태를 저장하고 다른 Task로 전환하는 과정이다.
- 메모리는 Virtual Address를 물리 페이지에 매핑한다.
- 페이지 폴트는 접근한 Virtual Page가 현재 Page Table 상태로 바로 처리되지 않을 때 발생한다.
- 페이지 캐시는 파일 I/O 데이터를 메모리에 보관해 반복되는 DISK 접근을 줄인다.

Kubernetes의 CPU requests는 스케줄러가 배치할 때 고려하는 예약 기준이고, CPU limits은 실행 중 cgroup 제한으로 여겨진다.

Memory requests도 배치 기준이며 limits는 메모리 상한으로 동작한다.

Right Sizing이 중요하다. CPU가 너무 널널해도 자원 낭비이고, CPU가 너무 부족하면 성능 병목이 될 수 있다. (ex: 노드 한대가 죽어 트래픽이 다른 노드로 파드가 옮겨져갔을 때 다 처리할 수 있도록 상한을 조절 할 수 있다.)

## VFS와 OverlayFS

VFS(Virtual File System)은 ext4/XFS/tmpfs등 서로 다른 파일시스템을 공통 인터페이스로 다루게 하는 커널 계층이다.

파일을 찾을 때 inode(파일 객체의 메타데이터), dentry(디렉터리 엔트리와 이름 탐색 캐시), superblock(마운트된 파일시스템 인스턴스 정보)등이 사용된다.

컨테이너의 이미지의 각 Layer는 파일 추가/변경/삭제 내역을 담은 읽기 전용 filesystem diff이다. OverlayFS는 여러 디렉터리를 하나의 파일 트리처럼 합친다.

- `lowerdir`는 이미지의 읽기 전용 layer이다.
- `upperdir`는 컨테이너가 새로 쓰거나 수정한 내용을 저장하는 쓰기 layer이다.
- `workdir`는 OverlayFS이 copy-up/rename 같은 내부 파일 작업에 쓰는 작업 디렉터리이다.
- `merged view` `lowerdir`와 `upperdir`를 합쳐 컨테이너 프로세스에 하나의 디렉터리 트리처럼 보여주는 결과이다.
- `copy-up`는 `lowerdir`에만 있는 파일을 수정해야 할 때 `upperdir`로 복사한 뒤 변경하는 동작이다.
- `whiteout`는 읽기 전용 `lowerdir`의 파일을 삭제한 것처럼 `merged view`에서 가리기 위해 `upperdir`에 남기는 표시.

이미지 layer는 여러 컨테이너가 공유할 수 있지만 쓰기 layer는 컨테이너별로 분리된다.

따라서 컨테이너 내부 파일을 수정해도 원본 이미지 layer가 바뀌지 않는다. 쓰기 layer는 컨테이너 생명주기에 종속되므로 속 데이터는 Volume으로 분리한다.

## 컨테이너 보안 격리

네임스페이스만으로는 보안 격리가 완성되지 않는다.

컨테이너는 Host 커널을 공유하므로 **무엇을 볼 수 있는지(Namespace)**, **어떤 자원을 얼마나 쓰는지(Cgroup)**, **어떤 특권 작업을 할 수 있는지(Capabilities)**, **어떤 system call과 객체에 접근할 수 있는지(seccomp)**를 함께 제한해야한다.

- `Capabilities`는 root 권한을 CAP_NET_ADMIN, CAP_NET_RAW, CAP_SYS_ADMIN 같은 단위로 나눈다.
  - `CAP_NET_ADMIN`은 interface/route/firewall 변경
  - `CAP_NET_RAW`는 raw/packet socket
  - `CAP_SYS_ADMIN`은 mount 등 광범위한 관리 작업과 연결되므로 최소 권한만 부여한다.
  - `drop: ["ALL"]`후에 필요한 capability만 추가하는 구성을 기본으로 검토한다.
- `seccomp`는 syscall번호와 인자를 검사해 system call을 허용/거부하는 필터이다. BPF 기반으로 동작하며 런타임 프로세스가 지정한 RuntimeDefault, 혹은 직접 관리하는 Localhost Profiled을 적용할 수 있다.
- `allowPrivilegeEscalation` false: 컨테이너 프로세스가 exec 과정에서 권한을 올리는 것을 제한하며 Linux의 no_new_privs와 연결된다.
- `runAsNonRoot`는 컨테이너 프로세스가 UID 0으로 실행되지 않도록 요구한다. 이미지의 기본 USER와 Pod securityContext를 일치시켜야 한다.
- `privileged: true`는 capability 몇 개를 추가하는 수준보다 훨씬 넓은 권한을 부여하므로 특별한 이유 없이 사용하지 않는다.

## OCI / CRI / CNI

- `OCI (Open Container Initiative)`는 컨테이너 이미지와 실행 환경의 표준을 정의한다. Image Specification은 이미지 형식, Runtime Specification은 컨테이너 실행 bundle/config 형식을 다룬다.
  - - `runc`는 OCI Runtime Specification에 따라 실제 Linux 컨테이너 프로세스를 생성하는 저수준 OCI runtime이다.
- `CRI (Container Runtime Interface)`는 kubelet이 container runtime과 통신하기 위한 Kubernetes API 계약이다. kubelet은 CRI의 RuntimeService와 ImageService를 이용해 Pod sandbox와 container lifecycle을 요청한다.
  - `containerd`는 image content, snapshot, container/task lifecycle 등을 관리하는 container runtime daemon.
- `CNI (Container Network Interface)`는 runtime이 컨테이너 네트워크를 설정할 때 plugin과 주고받는 규격이다. CNI plugin은 interface 연결, IPAM, route 설정 등을 수행한다.

POD 생성 흐름은 다음과 같다. kubelet → CRI(containerd) → sandbox 생성 → CNI ADD → image unpack/snapshot → OCI runtime(runc)로 container process 실행

## 정리

### Namespace와 cgroups는 각각 어떤 문제를 해결하는가?

Namespace는 프로세스가 바라보는 커널 자원의 이름과 가시 범위를 분리하고, cgroups는 프로세스 그룹의 자원 사용량을 계측하고 제한한다.

- PID namespace는 보이는 프로세스와 PID 번호 공간을
- Network namespace는 interface·IP·route·socket 같은 네트워크 상태를 분리한다.
- cgroups는 CPU 시간, 메모리, I/O, 프로세스 수 등을 제어한다.

따라서 Namespace는 “무엇이 보이는가”, cgroups는 “얼마나 사용할 수 있는가”를 담당한다. 컨테이너는 보통 두 기능을 함께 사용해 격리된 실행 환경과 자원 제한을 만든다.

- Namespace만으로 CPU나 메모리 사용량이 제한되지는 않는다. 프로세스 목록을 숨겼다고 CPU를 독점하지 못하게 되는 것은 아니다.
- cgroups만으로 프로세스 목록이나 네트워크 인터페이스가 분리되지는 않는다. 자원 사용량을 묶고 제한할 뿐, 별도의 프로세스·네트워크 관점을 만들지는 않는다.
- 둘 다 보안의 전부는 아니다. 권한은 Capabilities, syscall 표면은 seccomp, 파일·객체 접근은 LSM, UID/GID 매핑은 User Namespace 등으로 추가 제한한다.
- Kubernetes의 Namespace API 객체는 리소스 이름·권한 범위를 나누는 논리적 구획이며, Linux Namespace와 같은 기능이 아니다.

### 컨테이너 내부 PID 1과 Host PID는 어떤 관계인가?

- 보통 컨테이너 내부의 PID 1과 Host에서 보이는 PID는 서로 다른 프로세스가 아니라 같은 커널 task를 서로 다른 PID namespace 관점에서 본 번호다.

- PID namespace마다 PID 번호 공간이 따로 있으므로, 컨테이너 안에서는 첫 프로세스가 PID 1이지만 Host PID namespace에서는 예를 들어 PID 28416으로 보일 수 있다.
- 하나의 프로세스는 자신이 속한 PID namespace와 그 상위 namespace마다 각각의 PID를 가진다.

- 컨테이너의 PID 1은 단순히 번호만 1인 프로세스가 아니다. 해당 PID namespace의 init 역할을 하며, 고아 프로세스를 정리하고 종료된 자식의 상태를 회수하는 HOST PID 1의 역할을 수행한다.
- 이 PID 1이 종료되면 커널은 해당 PID namespace의 나머지 프로세스도 SIGKILL로 종료한다.
- 따라서 애플리케이션이 PID 1로 직접 실행된다면 signal 처리와 자식 프로세스 회수에 주의해야 한다.
- 필요하면 tini 같은 init 프로세스를 두거나 애플리케이션이 signal을 올바르게 전달하고 자식을 회수하도록 구성한다.

### CPU limit과 Memory limit이 장애로 나타나는 양상은 어떻게 다른가?

- CPU limit 초과는 주로 throttling으로 나타난다.
  - cpu.max의 quota를 해당 period 안에 모두 사용하면 다음 period가 시작될 때까지 그 cgroup의 실행이 제한된다.
  - 프로세스가 바로 죽지는 않지만 CPU를 사용할 수 없는 시간이 생겨 처리량이 떨어지고 요청 지연이 증가한다.
  - 심하면 readiness/liveness probe가 timeout 날 수 있다.
- Memory limit 초과는 메모리 회수가 실패했을 때 OOM kill로 나타날 수 있다.
  - Memory limit은 cgroups의 메모리 상한으로 관리된다.
  - 사용량이 상한에 접근하면 커널은 먼저 회수 가능한 메모리를 reclaim하려고 하고, 메모리 압박을 해결하지 못하면 해당 cgroup의 OOM 처리 과정에서 프로세스를 종료할 수 있다.
  - Kubernetes에서는 컨테이너 종료 사유가 OOMKilled로 보이고, 재시작 정책에 따라 컨테이너가 다시 시작될 수 있다.

### seccomp가 파일 읽기를 막는 정책인가? 아니라면 어떤 계층이 담당하는가?

- seccomp는 프로세스가 커널에 요청하는 system call 자체를 필터링하는 기능이다.
- syscall 번호와 인자 값을 BPF 필터로 검사해서 허용하거나 오류 반환, signal 전달, 프로세스 종료 등의 동작을 결정한다.
- 예를 들어 openat() syscall 자체를 거부하면 파일을 여는 동작 전반을 막을 수 있지만, seccomp 필터가 openat() 인자가 가리키는 사용자 메모리의 경로 문자열을 직접 역참조해 /etc/secret만 차단하는 식으로 동작하지는 않는다.

- 특정 파일을 읽을 수 있는지는 기본적으로 VFS의 DAC 권한 검사와 LSM 정책이 담당한다.
- DAC는 파일의 UID/GID와 permission bit, ACL을 기준으로 접근을 판단한다.
- AppArmor는 프로파일의 경로 규칙을 활용하고, SELinux는 파일과 프로세스에 붙은 security label/type 및 정책을 기준으로 접근을 판단한다.
- readOnlyRootFilesystem은 root filesystem의 쓰기를 막는 설정이지 읽기 권한을 차단하는 설정은 아니다.

### CRI, OCI, CNI는 각각 누가 누구와 통신하기 위한 규격인가?

- CRI는 Kubernetes의 kubelet과 컨테이너 런타임 사이의 통신 인터페이스다.
  - kubelet은 gRPC 기반 CRI의 RuntimeService와 ImageService를 호출해 Pod sandbox·컨테이너 lifecycle과 이미지 관리를 요청한다. containerd나 CRI-O가 이 인터페이스를 구현한다.

- CNI는 컨테이너 런타임과 네트워크 플러그인 사이의 인터페이스다.
  - 런타임이 Pod의 네트워크를 구성할 때 CNI를 호출한다.
  - CNI는 network namespace에 interface를 연결하고 IPAM으로 주소를 할당하며 route 등을 설정한다.
  - 일반적인 CNI 호출은 실행 파일에 명령과 JSON 설정을 전달하는 형태이며 CRI처럼 kubelet과 plugin이 직접 gRPC 통신하는 구조가 아니다.

- OCI는 컨테이너 이미지와 실행 환경의 표준 규격 모음이다. 
  - OCI Image Specification은 manifest·config·layer 등 이미지 형식을 정의하고, OCI Runtime Specification은 컨테이너 실행 bundle과 config 및 runtime 동작의 표준을 정의한다.
  - runc는 OCI Runtime Specification을 구현하는 저수준 runtime의 대표적인 예다.

- 일반적인 Kubernetes 노드에서는 kubelet이 CRI를 호출하고 CRI가 containerd같은 컨테이너 런타임을 호출한다. 
  - 컨테이너 런타임은 네트워크 구성을 위해 CNI를 호출하고, runc 같은 low-level runtime으로 컨테이너 프로세스를 시작한다.



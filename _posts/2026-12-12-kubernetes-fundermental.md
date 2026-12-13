---
title: "쿠버네티스를 받치는 기술"
date: 2026-12-12
categories: [Kubernetes]
tags: [Kubernetes, Linux, Container]
layout: post
toc: true
math: false
mermaid: true
series: kubernetes
series_order: 0
---

## Process

Linux에서 스케줄러가 실행하는 단위는 `task_struct`로 표현되는 **task**다. 커널은 일반적으로 스레드 하나를 task 하나로 관리한다. 하나의 프로세스는 여러 task(스레드)를 포함하는 thread group이며, 이 스레드들은 주소 공간·파일 디스크립터 테이블 같은 자원을 공유할 수 있다.

- `fork()`는 호출한 프로세스와 유사한 자식 프로세스를 만든다. 메모리는 보통 **Copy-on-Write(COW)** 방식으로 공유한다. COW는 실제 쓰기가 발생하기 전까지 페이지를 공유하고, 쓰기 시점에 필요한 페이지를 복사하는 방식이다.
- `clone()`은 flag로 주소 공간, 파일 디스크립터 테이블, 파일 시스템 정보, signal handler 등의 공유 여부를 선택한다. Linux 스레드 생성도 `clone()` 계열 동작을 사용한다.
- `execve()`는 현재 프로세스의 실행 이미지를 새 프로그램으로 교체한다. PID는 유지되지만 코드·데이터·스택 등 주소 공간이 새 실행 파일 기준으로 구성된다.
- `wait()` 계열은 부모가 자식의 종료 상태를 회수한다. 부모가 종료 상태를 회수하지 않은 자식은 **Zombie Process**로 남을 수 있다. 좀비는 실행 중인 프로세스가 아니라 종료됐지만 종료 정보가 아직 회수되지 않은 task다.

컨테이너의 PID 1은 해당 PID Namespace에서 처음 만들어진 프로세스다. 같은 커널 task가 Host PID Namespace에서는 다른 PID(예: 28416)로 보일 수 있다. 즉, 컨테이너 PID 1과 Host PID 28416은 서로 다른 프로세스가 아니라 **동일한 task를 서로 다른 PID Namespace에서 본 결과**일 수 있다.

PID Namespace의 첫 프로세스는 해당 namespace의 init 역할도 맡는다.

- 고아가 된 자식 프로세스를 인계받는다.
- 종료된 자식의 상태를 `wait()`로 회수(reap)해야 한다.
- PID 1이 종료되면 커널은 해당 PID Namespace의 나머지 프로세스를 종료한다.
- Shell script가 PID 1이면 signal forwarding과 자식 프로세스 회수가 제대로 되는지 확인해야 한다. 단일 애플리케이션 컨테이너라면 exec-form `ENTRYPOINT` 또는 마지막 `exec`가 유용하다.

## Namespace

Namespace는 프로세스가 바라보는 커널 자원의 **이름과 가시 범위**를 분리한다. 컨테이너마다 별도 커널이 생기는 것이 아니라 Host 커널의 Namespace 기능을 이용한다.

- **PID Namespace**는 프로세스가 바라보는 PID 번호 공간을 분리한다. 컨테이너 안의 PID 1이 Host에서는 PID 28416으로 보이는 식이다.
- **Network Namespace**는 네트워크 인터페이스, IP 주소, 라우팅 테이블, Neighbor Table, Socket, Port 공간 등 네트워크 상태를 분리한다. Kubernetes의 일반적인 Pod 네트워크 모델에서는 같은 Pod의 컨테이너가 하나의 Network Namespace를 공유한다.
  - **Interface**는 `eth0`, `lo`, `veth`처럼 패킷이 드나드는 논리적인 네트워크 장치다.
  - **IP Address**는 L3에서 네트워크 인터페이스를 식별하는 주소다.
  - **Route Table**은 목적지 IP를 기준으로 다음 홉(Next Hop)과 출력 인터페이스를 결정한다.
  - **Neighbor Table**은 다음 홉의 IP에 대응하는 MAC 주소와 도달 상태를 보관한다. IPv4는 ARP, IPv6는 NDP로 주소를 알아낸다.
  - **ARP**는 같은 L2 링크에서 IPv4 주소에 대응하는 MAC 주소를 찾는 프로토콜이다.
  - **NDP(Neighbor Discovery Protocol)**는 IPv6에서 Neighbor Solicitation/Advertisement 등을 사용해 이웃의 L2 주소와 도달 가능성을 확인한다.
  - **Socket**은 애플리케이션이 TCP/UDP 통신을 위해 사용하는 커널 엔드포인트다. 프로토콜, 로컬/원격 IP와 Port, 연결 상태 등을 가진다.
  - **Port**는 하나의 IP 주소 안에서 어느 Transport Socket으로 전달할지 구분하는 식별자다.
  - Route Table이 다음 홉을 정하고, Neighbor Table이 그 다음 홉의 MAC 주소를 찾는다. 둘은 서로 다른 역할이다.
- **Mount Namespace**는 프로세스가 보는 Mount Table을 분리한다. 어떤 파일시스템이 어떤 경로에 연결되어 있는지를 독립적으로 구성한다.
- **UTS Namespace**는 Hostname과 NIS Domain Name 관점을 분리한다. DNS에 이름을 등록하는 기능은 아니다.
- **IPC Namespace**는 System V IPC 객체와 POSIX Message Queue의 이름 공간을 분리한다.
- **User Namespace**는 namespace 안의 UID/GID를 Host UID/GID와 별도로 매핑한다. 컨테이너 내부 UID 0을 Host의 비특권 UID에 대응시킬 수 있다. Capability도 User Namespace 범위와 함께 해석해야 한다.
- **Cgroup Namespace**는 프로세스가 보는 cgroup 경로의 관점을 분리한다. 실제 자원 제한은 cgroup controller가 수행한다.
- **Time Namespace**는 `CLOCK_MONOTONIC`, `CLOCK_BOOTTIME`의 offset 관점을 분리한다. 모든 시스템 시계를 독립적으로 만드는 기능은 아니다.

Kubernetes의 **Namespace API 객체**는 Pod, Service, ConfigMap 등의 Kubernetes 리소스를 이름과 권한 범위로 나누는 논리적 구획이다. Linux Namespace와는 다른 계층의 개념이다.

따라서 Kubernetes Namespace를 만들었다고 Linux 커널이나 커널 Namespace가 새로 생기는 것은 아니다.

Namespace만으로 보안 격리가 완성되는 것도 아니다. 컨테이너는 Host 커널을 공유하므로 권한, System Call, 파일·객체 접근, UID/GID, Device 노출을 별도로 제한해야 한다.

## Cgroup

Cgroup(Control Group)은 프로세스를 계층으로 묶어 CPU·Memory·I/O·프로세스 수 등의 자원 사용량을 계측하고 제한한다. Namespace가 **무엇이 보이는지**를 분리한다면 Cgroup은 **얼마나 사용할 수 있는지**를 제어한다.

Cgroup v2는 단일 계층(Unified Hierarchy)을 사용하며 각 controller가 해당 계층에서 자원을 관리한다.

- `cpu.max`는 `quota period` 형식의 CPU 사용량 상한이다. 예를 들어 `50000 100000`은 100ms period마다 CPU 50ms를 사용할 수 있다는 뜻으로, 장기 평균 약 0.5 CPU에 해당한다.
- `cpu.weight`는 CPU 경쟁 상황에서 상대적인 실행 비중을 정한다. 절대 CPU 상한이 아니다.
- `cpu.stat`은 사용 시간과 throttling 관련 카운터를 제공한다. `nr_periods`, `nr_throttled`, `throttled_usec` 등을 함께 확인한다.
- **CPU Throttling**은 Cgroup이 해당 period의 quota를 소진해 다음 period까지 CPU 실행이 제한되는 현상이다. 프로세스가 반드시 종료되는 것은 아니지만 처리량이 떨어지고 Request Latency가 증가할 수 있다.
- `memory.current`는 해당 cgroup의 현재 메모리 사용량이다.
- `memory.max`는 메모리 **Hard Limit**이다. 커널은 초과 상황에서 먼저 회수 가능한 메모리를 reclaim하고, 회수에 실패해 제한을 넘는 상황이 지속되면 cgroup OOM 처리로 프로세스를 종료할 수 있다.
- `memory.high`는 `memory.max`와 달리 즉시 OOM을 유발하는 상한이 아니다. 이 경계를 넘으면 메모리 회수와 throttling 성격의 압박을 유발해 사용량을 낮추도록 한다.
- `memory.events`는 `high`, `max`, `oom`, `oom_kill` 등 메모리 제한 관련 이벤트 카운터를 제공한다.
- `io.max`는 Block I/O의 IOPS/대역폭 상한을 설정하고, `io.weight`는 경쟁 상황에서 상대적인 I/O 비중을 조정한다.
- `pids.max`는 cgroup 안에서 생성할 수 있는 task 수를 제한한다. Linux에서 스레드도 별도 task로 계산된다.

CPU Limit과 Memory Limit은 장애 양상이 다르다.

- CPU Limit 초과: 주로 throttling으로 나타난다. 프로세스가 살아 있어도 CPU를 실행하지 못하는 구간이 생겨 처리량 저하와 지연이 발생한다.
- Memory Limit 초과: 커널의 reclaim이 충분하지 않으면 cgroup OOM으로 프로세스가 종료될 수 있다. Kubernetes에서는 컨테이너 종료 사유가 `OOMKilled`로 보일 수 있다.

CPU 스케줄러는 실행 가능한 Task 중 다음에 CPU를 사용할 Task를 선택한다.

- **Run Queue**는 CPU에서 실행되기를 기다리는 Task 대기열이다.
- **Context Switch**는 CPU가 한 Task의 실행 상태를 저장하고 다른 Task로 전환하는 과정이다.
- **Virtual Address**는 프로세스가 사용하는 가상 주소이며 Page Table을 통해 물리 메모리 페이지로 매핑된다.
- **Page Fault**는 접근한 가상 페이지를 현재 Page Table 상태만으로 처리할 수 없어 커널 개입이 필요한 예외다. 정상적인 Demand Paging도 Page Fault를 발생시킬 수 있으므로 모든 Page Fault가 장애는 아니다.
- **Page Cache**는 파일 I/O 데이터를 메모리에 보관해 반복적인 Disk 접근을 줄이는 캐시다.

Kubernetes에서 CPU/Memory `requests`는 주로 Scheduler의 배치 판단 기준이고, `limits`는 실행 중 Cgroup 제한과 연결된다.

- CPU Request는 CPU 사용량 상한이 아니다. CPU Limit은 CFS bandwidth quota 등으로 제한될 수 있다.
- Memory Request는 배치 기준이며 Memory Limit은 cgroup의 메모리 상한과 연결된다.
- Right Sizing은 실측 사용량, 트래픽 변화, 노드 장애 시 재배치 가능성을 함께 고려해 requests/limits를 조정하는 작업이다.

## VFS와 OverlayFS

VFS(Virtual File System)는 ext4, XFS, tmpfs 등 서로 다른 파일시스템을 공통 인터페이스로 다루게 하는 Linux 커널 계층이다.

- **Inode**는 파일의 메타데이터와 데이터 블록 정보를 관리한다. 파일 이름 자체를 저장하는 객체는 아니다.
- **Dentry(Directory Entry)**는 디렉터리 이름과 inode의 연결을 표현하고 경로 탐색 결과를 캐시한다.
- **Superblock**은 마운트된 파일시스템 인스턴스의 전체 정보를 나타낸다.

컨테이너 이미지는 여러 읽기 전용 Layer로 구성된다. OverlayFS는 여러 디렉터리를 하나의 파일 트리처럼 합쳐 컨테이너 프로세스에 보여준다.

- `lowerdir`는 컨테이너 이미지의 읽기 전용 Layer다.
- `upperdir`는 컨테이너에서 새로 쓰거나 수정한 내용을 저장하는 쓰기 Layer다.
- `workdir`는 OverlayFS가 `copy-up`, `rename` 등의 내부 파일 작업에 사용하는 디렉터리다. 일반적으로 `upperdir`와 같은 파일시스템에 있어야 한다.
- `merged view`는 `lowerdir`와 `upperdir`를 합쳐 프로세스에 하나의 디렉터리 트리처럼 보여주는 Mount 결과다.
- `copy-up`은 `lowerdir`에만 존재하는 파일을 수정해야 할 때 해당 파일을 `upperdir`로 복사한 뒤 변경하는 동작이다.
- `whiteout`은 읽기 전용 `lowerdir`의 파일을 삭제한 것처럼 `merged view`에서 가리기 위해 `upperdir`에 남기는 표시다.

이미지 Layer는 여러 컨테이너가 공유할 수 있지만 쓰기 Layer는 컨테이너별로 분리된다. 따라서 컨테이너 내부 파일을 수정해도 원본 이미지 Layer는 바뀌지 않는다. 쓰기 Layer는 컨테이너 생명주기에 종속되므로 영속 데이터는 Volume으로 분리한다.

## 컨테이너 보안 격리

Namespace와 Cgroup은 컨테이너 격리의 기반이지 완성된 보안 경계가 아니다. 컨테이너가 Host 커널을 공유하기 때문에 권한, System Call, 파일·객체, Device 접근을 함께 제한해야 한다.

- **Linux Capabilities**는 전통적인 root 권한을 `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_SYS_ADMIN` 같은 작은 권한 단위로 분리한다.
  - `CAP_NET_ADMIN`은 Network Interface, Route, Firewall 등의 관리 작업과 관련된다.
  - `CAP_NET_RAW`는 Raw/Packet Socket 사용과 관련된다.
  - `CAP_SYS_ADMIN`은 Mount 등 광범위한 관리 작업을 포함해 권한 범위가 크므로 특별한 사유 없이 부여하지 않는다.
  - `drop: ["ALL"]`로 불필요한 Capability를 제거하고 필요한 권한만 추가하는 방식을 우선 검토한다.
- **seccomp**는 System Call 번호와 인자를 검사해 호출을 허용하거나 거부하는 필터다. Linux에서는 BPF 기반 필터로 실행된다.
  - `openat()` 자체를 차단하면 파일 열기 syscall을 막을 수 있다.
  - 하지만 `openat()`의 경로 인자가 가리키는 사용자 메모리 문자열을 역참조해 `/etc/secret`만 차단하는 경로 기반 정책으로 사용할 수는 없다.
  - 불필요한 syscall 표면을 줄이는 기능이며 파일 경로 권한을 대신하지 않는다.
- **LSM(Linux Security Module)**은 커널의 보안 Hook을 통해 파일, 프로세스, Socket 등 객체 접근을 추가로 통제하는 프레임워크다.
  - **AppArmor**는 Profile에 정의한 경로 기반 규칙 등으로 프로세스의 접근을 제한한다.
  - **SELinux**는 프로세스와 객체의 Security Label 및 Type Enforcement 정책으로 접근을 판단한다.
- **DAC(Discretionary Access Control)**는 UID/GID, 파일 Permission Bit, ACL을 기준으로 기본 접근 권한을 판단한다.
- **User Namespace**는 컨테이너의 UID/GID를 Host의 다른 UID/GID로 매핑할 수 있다. 컨테이너 내부 root가 Host root와 동일한 권한을 갖지 않도록 만드는 데 사용한다.
- `allowPrivilegeEscalation: false`는 Linux의 `no_new_privs`와 연결되어 `execve()` 등을 통한 권한 상승을 제한한다.
- `runAsNonRoot: true`는 컨테이너 프로세스가 UID 0으로 실행되지 않도록 요구한다. 이미지의 기본 USER와 Pod `securityContext`를 함께 확인해야 한다.
- `readOnlyRootFilesystem: true`는 컨테이너 Root Filesystem을 읽기 전용으로 마운트한다. 읽기 권한을 막는 설정은 아니며, 쓰기가 필요한 경로는 별도 Volume이나 `emptyDir`로 제공해야 한다.
- **Device 접근 통제**는 `/dev`에 어떤 Device Node를 노출할지, Major/Minor 번호로 어떤 장치를 가리키는지, 파일 권한·LSM·Device Cgroup 정책이 접근을 허용하는지 함께 봐야 한다.
  - Kubernetes Device Plugin은 노드의 하드웨어 자원을 kubelet에 등록하고 컨테이너에 할당하는 프레임워크다. Device Plugin 자체가 모든 Device 보안 정책을 대신하는 것은 아니다.
  - Cgroup v1은 `devices` controller를 제공한다. Cgroup v2에서는 Device 접근 제어를 BPF Cgroup Device Hook 등으로 구현할 수 있다.
- `privileged: true`는 Capability 몇 개를 추가하는 수준보다 훨씬 넓은 권한을 부여한다. 특별한 요구가 없다면 사용하지 않는다.

## OCI / CRI / CNI

세 규격은 같은 역할을 하는 것이 아니다.

- **CRI(Container Runtime Interface)**는 kubelet과 컨테이너 런타임이 통신하기 위한 Kubernetes API 계약이다.
  - gRPC 기반 `RuntimeService`는 Pod Sandbox와 Container 생명주기를 요청한다.
  - `ImageService`는 이미지 Pull/Inspect/Remove 등을 처리한다.
  - containerd와 CRI-O가 대표적인 CRI 구현이다.
- **CNI(Container Network Interface)**는 컨테이너 런타임과 Network Plugin 사이의 호출 규격이다.
  - 런타임은 Pod Sandbox의 Network Namespace를 준비한 뒤 CNI Plugin을 실행해 `ADD`, `DEL`, `CHECK` 등 작업을 요청한다.
  - Plugin은 Interface 연결, IPAM 주소 할당, Route 설정 등을 수행한다.
  - CRI처럼 kubelet과 CNI Plugin이 직접 gRPC 통신하는 구조가 아니다. 일반적인 CNI 호출은 실행 파일에 환경 변수와 JSON 설정을 전달하는 형태다.
- **OCI(Open Container Initiative)**는 이미지 형식과 컨테이너 실행 환경의 표준을 정의한다.
  - **OCI Image Specification**은 Image Manifest, Config, Layer 등 이미지 형식을 정의한다.
  - **OCI Runtime Specification**은 컨테이너 실행 Bundle과 Config, Runtime 동작의 표준을 정의한다.
  - `runc`는 OCI Runtime Specification을 구현하는 저수준 Runtime의 대표적인 예다.

일반적인 Kubernetes Node에서의 관계는 다음과 같다.

1. kubelet이 CRI를 통해 containerd 등 Runtime에 Pod Sandbox 생성을 요청한다.
2. Runtime은 Sandbox와 Pod Network Namespace를 준비하고 CNI Plugin을 호출한다.
3. CNI가 Interface, IP, Route 등을 구성한다.
4. Runtime은 이미지와 Container 설정을 준비한 뒤 OCI Runtime(runc 등)으로 실제 프로세스 실행을 요청한다.

## 정리

### Namespace와 cgroups는 각각 어떤 문제를 해결하는가?

Namespace는 프로세스가 바라보는 커널 자원의 이름과 가시 범위를 분리하고, cgroups는 프로세스 그룹의 자원 사용량을 계측하고 제한한다. PID/Network/Mount Namespace는 각 자원의 관점을 분리하고, cgroups는 CPU 시간·메모리·I/O·프로세스 수 등을 제어한다. 따라서 Namespace는 “무엇이 보이는가”, cgroups는 “얼마나 사용할 수 있는가”를 담당한다. 둘 다 보안의 전부는 아니므로 Capability, seccomp, LSM, User Namespace 등으로 추가 제한한다.

### 컨테이너 내부 PID 1과 Host PID는 어떤 관계인가?

보통 같은 커널 task를 서로 다른 PID Namespace에서 본 것이다. 컨테이너 안에서는 해당 PID Namespace의 첫 프로세스라 PID 1이고, Host PID Namespace에서는 예를 들어 PID 28416일 수 있다. 하나의 프로세스는 자신이 속한 PID Namespace와 상위 Namespace마다 서로 다른 PID를 가질 수 있다. 컨테이너 PID 1은 자식 프로세스 회수와 Signal 처리에 특히 주의해야 한다.

### CPU limit과 Memory limit이 장애로 나타나는 양상은 어떻게 다른가?

CPU Limit 초과는 주로 throttling으로 나타난다. 프로세스는 살아 있지만 quota를 소진한 동안 CPU를 실행하지 못해 처리량이 떨어지고 Latency가 증가한다. Memory Limit은 회수 가능한 메모리가 부족하면 cgroup OOM으로 프로세스가 종료될 수 있으며 Kubernetes에서 `OOMKilled`로 관찰된다. 따라서 CPU 문제는 `cpu.stat`과 Latency를, Memory 문제는 `memory.current`, `memory.events`, OOM 이벤트를 함께 확인한다.

### seccomp가 파일 읽기를 막는 정책인가? 아니라면 어떤 계층이 담당하는가?

seccomp는 파일 경로가 아니라 System Call 자체를 필터링한다. `openat()`을 거부하면 파일 열기 요청 전반을 막을 수 있지만, syscall 인자가 가리키는 사용자 메모리의 경로 문자열을 읽어 특정 경로만 차단하는 정책은 만들 수 없다. 파일 경로 접근은 DAC(UID/GID·Permission·ACL)와 LSM(AppArmor·SELinux)이 담당한다. Root Filesystem 쓰기 제한은 `readOnlyRootFilesystem`으로 별도 구성한다.

### CRI, OCI, CNI는 각각 누가 누구와 통신하기 위한 규격인가?

CRI는 kubelet과 Container Runtime 사이의 gRPC API 계약이고, CNI는 Container Runtime이 Network Plugin을 호출하기 위한 규격이다. OCI는 둘처럼 통신하는 API가 아니라 Container Image와 Runtime의 표준 규격 모음이다. containerd가 CRI를 제공하고 CNI Plugin을 호출하며 runc 같은 OCI Runtime으로 실제 프로세스를 실행하는 구조로 연결된다.

### 심화 질문

#### Namespace와 cgroups를 함께 적용해도 남는 보안 위험은 무엇인가?

둘 다 Host 커널을 공유한다. 커널 취약점, 과도한 Capability, `privileged` 컨테이너, Host PID/Network Namespace 공유, HostPath나 Runtime Socket 노출 등이 남는 공격 경로다. seccomp로 불필요한 syscall을 제한하고, LSM으로 파일·객체 접근을 통제하며, User Namespace와 Read-only Root FS, 최소 Device 노출을 함께 적용한다. 더 강한 멀티테넌시 경계가 필요하면 gVisor나 Kata Containers처럼 별도 격리 계층을 검토한다.

#### 컨테이너 PID 1이 shell script라면 SIGTERM은 어떤 프로세스에 전달되고, 자식 프로세스는 어떻게 되는가?

Runtime은 컨테이너의 main process인 PID 1에 종료 Signal을 전달한다. PID 1이 Shell Script라면 우선 Shell이 Signal을 받는다. Shell이 자식에게 Signal을 자동 전달한다고 보장할 수 없다. 단일 앱 실행이면 `exec ./app`으로 Shell을 애플리케이션 프로세스로 교체하고, 여러 자식을 관리해야 한다면 `trap`으로 전달한 뒤 `wait`로 종료 상태를 회수한다. Tini 같은 init은 Signal 전달과 Zombie 회수에 도움을 준다.

#### CPU throttling이 발생했는지 애플리케이션 Latency와 연결해 어떻게 증명할 것인가?

같은 시간 구간에서 cgroup v2 `cpu.stat`의 `nr_throttled`, `nr_periods`, `throttled_usec` 변화와 애플리케이션 Request Duration p95/p99를 비교한다. `nr_throttled / nr_periods`는 throttling이 발생한 period의 비율이지 CPU 손실 시간 비율 자체는 아니다. Node CPU 사용률, Run Queue, CPU pressure도 함께 확인해 Node 전체 포화와 컨테이너 quota 제한을 구분한다. 이후 CPU Limit을 조정해 동일 부하에서 throttling과 Latency가 함께 줄어드는지 비교한다.

#### seccomp에서 `openat`을 허용하되 특정 경로만 제한하려면 어떤 보안 계층을 조합할 것인가?

seccomp는 `openat` syscall을 허용하고, 경로별 접근은 AppArmor Profile 또는 SELinux Type Enforcement로 제한한다. 기본 DAC(UID/GID·Permission·ACL)도 최소 권한으로 설정하고, 민감한 경로는 Mount Namespace로 격리하거나 Read-only Mount로 제공한다. Symlink, 상대 경로, 이미 열린 File Descriptor를 통한 접근도 함께 검증한다.

#### CNI Plugin이 실패하면 Pod Sandbox와 Pod Phase에는 어떤 영향이 나타나는가?

kubelet은 CRI Runtime에 Pod Sandbox 생성을 요청하고, Runtime은 네트워크 설정 과정에서 CNI `ADD`를 호출한다. `ADD`가 실패하면 Runtime의 Sandbox 생성 요청이 실패하므로 일반적으로 애플리케이션 컨테이너가 시작되지 못하고 Pod는 `Pending`에 머문다. Event에는 `FailedCreatePodSandBox`와 같은 원인이 나타날 수 있다. 단, `ContainerCreating`은 Pod Phase가 아니라 Container의 Waiting 상태/Reason이다. 새 Pod의 CNI 실패가 기존 Pod의 통신까지 반드시 중단시키는 것은 아니므로 CNI Plugin, IPAM, Node datapath의 영향 범위를 분리해야 한다.


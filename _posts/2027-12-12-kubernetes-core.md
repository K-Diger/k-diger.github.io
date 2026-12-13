---

title: "쿠버네티스 코어"
date: 2027-12-12
categories: [Kubernetes]
tags: [Kubernetes]
layout: post
toc: true
math: false
mermaid: true
series: kubernetes
series_order: 1

---

## Control Plane

Kubernetes는 Desired State를 API 객체로 선언하고 Controller가 실제 상태를 반복적으로 확인해 Desired State에 수렴시키는 시스템이다. 이 과정을 Reconciliation or Control Loop라고 한다.

- `kube-apiserver`는 모든 Kubernetes API 요청의 진입점이다.
  - 인증(Authentication)으로 요청 주체를 확인한다.
    - 클라이언트가 누구인지 확인한다. X.509 client certificate, OIDC, ServiceAccount token, webhook 등의 방식을 사용할 수 있다.
  - 인가(Authorization)로 해당 주체의 작업 권한을 확인한 뒤
    - 인증된 주체가 특정 verb/resource/namespace 작업을 할 수 있는지 판단한다. 대표 방식은 RBAC다.
  - Admission 단계에서 객체를 mutate/validate하고 저장한다. 
    - API 객체가 저장되기 전 기본값 주입, 변형, 정책 검증을 수행한다. Mutating 단계와 Validating 단계가 있으며 Kyverno나 Pod Security Admission이 이 경로에 연결된다. 
- `etcd`는 Kubernetes 상태를 저장하는 분산 key-value store이다.
  - Raft consensus로 leader와 quorum을 유지한다. quorum은 과반수 멤버가 동의해야 변경을 확정할 수 있다는 뜻이다.
- `kube-scheduler`는 아직 Node가 지정되지 않은 Pod를 감지해 배치할 Node를 고른다.
  - Filter 단계에서 조건에 맞지 않는 Node를 제외하고 Score 단계에서 후보를 점수화한다.
`kube-controller-manager`는 Deployment, ReplicaSet, Node, Job 등 여러 Controller를 실행한다.
  - Controller는 API 객체를 watch하고 실제 상태를 확인해 필요한 변경을 API Server에 요청한다.

![img.png](파드생성과정.png)

## API 요청과 상태 전파

사용자가 Deployment replicas: 3을 적용하면 다음과 같이 진행된다.

1. kubectl이 API Server에 Deployment 객체를 보낸다.
2. API Server가 인증·인가·Admission을 수행하고 객체를 etcd에 저장한다.
3. Deployment Controller가 Deployment 변화를 watch하고 ReplicaSet을 생성·갱신한다.
4. ReplicaSet Controller가 원하는 Pod 수와 실제 Pod 수를 비교해 부족한 Pod 객체를 만든다.
5. Scheduler가 Node가 지정되지 않은 Pod를 골라 spec.nodeName을 바인딩한다. 
6. 해당 Node의 kubelet이 Pod를 감지하고 CRI로 sandbox/container 생성을 요청한다. 
7. CNI가 Pod network namespace를 연결하고 IPAM으로 주소를 할당하며 route 등을 설정한다. 
8. 컨테이너가 실행되고 kubelet이 probe와 상태를 확인해 Pod 상태를 API Server에 보고한다. 

Controller는 서로 직접 함수 호출하는 구조라기보다 API Server의 객체 상태를 관찰하고 API 변경으로 협력한다. API Server/etcd는 상태 저장·전달 경로이고, Controller/Scheduler/kubelet은 각자 맡은 상태를 수렴시키는 실행 주체다.

## Scheduler와 자원 배치

Scheduler는 단순히 CPU가 남는 Node를 고르는 것이 아니다. Pod의 requests, Node allocatable, taints/tolerations, affinity, topology, volume 조건 등을 고려한다.

- `requests`는 스케줄러가 자원 배치 가능성을 판단하는 기준이다. CPU request는 CPU 사용량 상한이 아니다.
- `limits`는 컨테이너가 사용할 수 있는 자원 상한이다. CPU limit은 cgroup quota, memory limit은 메모리 상한과 연결된다.
- `Taint`는 Node에 붙여 일반 Pod가 배치되지 않도록 하는 표시이다.
- `Toleration`는 특정 taint가 있어도 Pod가 해당 Node에 배치될 수 있도록 허용하는 조건이다. Toleration만으로 그 Node에 반드시 배치되는 것은 아니다.
- `Node affinity`는 Pod가 배치될 Node의 label 조건이다.
- `Pod affinity/anti-affinity`는 다른 Pod의 위치와 연계해 함께 배치하거나 분산하는 조건이다.
- `Topology Spread Constraints`는 zone/hostname 등의 topology domain에 Pod를 얼마나 고르게 분산할지 정의한다.
- `PriorityClass / Preemption`는 중요한 Pod가 자원이 부족할 때 낮은 우선순위 Pod를 축출하고 자리를 확보할 수 있게 한다.
- `QoS` Guaranteed, Burstable, BestEffort 가 있다.
  - `Guranteed`는 Pod 내 모든 컨테이너에 CPU와 Memory 모두 request와 limit가 설정되어 있고, 각 항목의 request == limit인 경우이다. 설정한 만큼 노드에 여유가 있어야 스케줄링된다.
  - `Burstable`은 적어도 한 컨테이너에 CPU 또는 Memory의 request나 limit가 설정된 경우이다. 기준(request)만큼 확보하되, 여유가 있으면 초과 사용(burst) 가능하다.
  - `BestEffort`는 Pod 내 모든 컨테이너에 CPU와 Memory의request와 limit가 전혀 없는 경우이다. 남는 리소스를 쓰며 압박 상황에서 가장 먼저 정리 대상이 된다.
  - requests/limits 설정 방식에 따라 분류되며 Node pressure 상황에서 eviction 우선순위 판단에 영향을 준다.

## kubelet과 Pod lifecycle

kubelet은 Node마다 실행되며 API Server에서 자신이 맡은 Pod를 관찰하고 container runtime과 통신해 실행 상태를 유지한다.

- `Pod sandbox`는 Pod의 공통 네트워크 환경 등을 유지하는 실행 기반이다.
- `Init container`는 애플리케이션 컨테이너 전에 순서대로 실행되는 초기화 컨테이너로 사이드카 라고도 불린다.
- `Readiness probe`는 트래픽을 받을 준비가 되었는지 판단한다. 실패하면 일반적으로 EndpointSlice에서 ready 상태가 false가 되어 Service backend에서 제외된다.
- `Liveness probe`는 컨테이너를 재시작해야 할 정도로 비정상인지 판단한다. 실패가 지속되면 kubelet이 컨테이너를 재시작한다.
- `Startup probe`는 느리게 시작하는 애플리케이션이 초기화되는 동안 liveness/readiness probe가 성급히 실패하지 않도록 보호한다.
- `preStop hook`는 컨테이너 종료 과정에서 SIGTERM 전달 전에 실행되는 lifecycle hook이다. 종료 유예 시간 안에서 실행된다.
- `terminationGracePeriodSeconds`는 정상 종료에 허용하는 총 유예 시간이다. preStop 실행 시간도 이 시간에 포함된다.
- `SIGTERM`: 정상 종료를 요청하는 signal이다. 애플리케이션은 이를 받아 신규 요청을 중단하고 처리 중인 작업을 마무리할 수 있다.
- `SIGKILL`: 프로세스를 즉시 종료시키며 애플리케이션이 가로채거나 정리 작업을 수행할 수 없다.


Pod 삭제 시 API 객체의 종료 상태와 EndpointSlice 반영, preStop, SIGTERM, 애플리케이션 graceful shutdown, 유예 시간 초과 시 SIGKILL이 연관된다.

이 과정은 여러 컴포넌트에서 병렬로 진행될 수 있다.

![img_1.png](파드라이프사이클.png)

---
title: "쿠버네티스 코어"
date: 2026-12-12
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

Kubernetes는 **Desired State를 API 객체로 선언하고, Controller가 실제 상태를 반복적으로 확인해 Desired State에 수렴시키는 시스템**이다. 이 반복 과정을 Reconciliation 또는 Control Loop라고 한다.

- `kube-apiserver`는 Kubernetes API 요청의 진입점이다.
  - **Authentication**은 요청 주체가 누구인지 확인한다. X.509 Client Certificate, OIDC, ServiceAccount Token, Webhook 등을 사용할 수 있다.
  - **Authorization**은 인증된 주체가 특정 `verb / resource / namespace` 작업을 할 권한이 있는지 판단한다. 대표 방식은 RBAC다.
  - **Admission Control**은 API 객체가 저장되기 전에 기본값을 주입하거나 객체를 변형(Mutate)하고 정책을 검증(Validate)한다. Kyverno, Pod Security Admission 등이 이 단계에 참여한다.
  - 요청이 허용되고 검증되면 API Server가 etcd에 객체 상태를 저장한다.
- `etcd`는 Kubernetes 상태를 저장하는 분산 Key-Value Store다.
  - Raft Consensus로 Leader와 Quorum을 유지한다.
  - **Quorum**은 과반수 멤버가 동의해야 변경을 확정할 수 있다는 뜻이다. 멤버 수가 3개라면 2개 이상이 필요하다.
- `kube-scheduler`는 Node가 아직 지정되지 않은 Pod를 감지하고 배치할 Node를 고른다.
  - **Filter** 단계에서 조건에 맞지 않는 Node를 제외한다.
  - **Score** 단계에서 남은 Node에 점수를 부여해 우선순위를 정한다.
  - 선택 결과를 API Server의 Binding 요청으로 반영한다. **Binding**은 Pod의 `spec.nodeName`에 대상 Node를 기록하는 API 동작이다. Scheduler가 etcd에 직접 쓰는 구조가 아니다.
- `kube-controller-manager`는 Deployment, ReplicaSet, Node, Job 등 여러 Controller를 실행한다.
  - 각 Controller는 API Server의 `List/Watch`를 통해 객체 변화를 관찰한다. `List`는 현재 객체 상태를 조회하고, `Watch`는 이후 발생하는 객체 변경 이벤트를 스트리밍으로 받는다.
  - 실제 상태와 Desired State의 차이를 계산하고, 필요한 변경을 API Server에 요청한다.
  - Controller끼리 직접 함수를 호출하기보다 API 객체 상태를 매개로 협력한다.

![Kubernetes Pod 생성 과정: API 요청부터 Node의 컨테이너 프로세스 실행까지]({{ '/images/kubernetes/01-pod-create-flow.png' | relative_url }})

*그림 1. Control Plane의 상태 조정과 Node의 실제 실행 경로를 분리했다.*

## API 요청과 상태 전파

사용자가 `Deployment replicas: 3`을 적용하면 일반적으로 다음과 같이 진행된다.

1. `kubectl`이 Deployment 객체를 API Server에 전송한다.
2. API Server가 Authentication, Authorization, Admission 및 객체 검증을 수행하고 허용된 객체를 etcd에 저장한다.
3. Deployment Controller가 API Server의 Watch를 통해 Deployment 변화를 감지하고 ReplicaSet을 생성·갱신한다.
4. ReplicaSet Controller가 원하는 Pod 수와 실제 Pod 수를 비교해 부족한 Pod 객체를 생성한다.
5. Scheduler가 `spec.nodeName`이 지정되지 않은 Pod를 감지해 Filter/Score를 수행하고 Binding 요청으로 Node를 지정한다.
6. 해당 Node의 kubelet이 배정된 Pod를 감지하고 CRI Runtime에 Sandbox 생성을 요청한다.
7. Runtime은 Pod Sandbox와 Network Namespace를 준비하고 CNI Plugin을 호출해 Interface, IPAM, Route 등을 구성한다.
8. Runtime은 필요한 이미지를 Pull하고 Container를 생성·실행한다. 저수준 OCI Runtime이 실제 프로세스 실행을 담당한다.
9. kubelet은 상태와 Probe 결과를 API Server에 보고한다.

**중요:** Pod API 객체가 생성됐다는 것과 컨테이너 프로세스가 실행됐다는 것, Pod가 Ready라는 것은 서로 다른 단계다. CNI `ADD` 실패로 Sandbox 생성이 실패하면 Pod 객체는 존재하더라도 애플리케이션 컨테이너는 시작되지 못할 수 있다.

Controller, Scheduler, kubelet은 일반적으로 etcd에 직접 접근하지 않는다. 각자 API Server의 List/Watch를 통해 상태를 관찰하고 API 요청으로 변경한다. API Server는 상태 저장과 Watch 전달의 중심이다.

## Scheduler와 자원 배치

Scheduler는 단순히 CPU가 남아 있는 Node를 고르는 것이 아니다. Pod의 Requests, Node Allocatable, Taints/Tolerations, Affinity, Topology, Volume 조건 등을 함께 고려한다.

- `requests`는 Scheduler가 자원 배치 가능성을 판단하는 기준이다. CPU Request는 CPU 사용량 상한이 아니다.
- `limits`는 컨테이너가 사용할 수 있는 자원 상한이다. CPU Limit은 Cgroup CPU bandwidth 제한, Memory Limit은 Cgroup 메모리 상한과 연결된다.
- **Taint**는 Node에 붙여 일반 Pod가 해당 Node에 배치되거나 실행되는 것을 제한하는 표시다.
- **Toleration**은 Pod가 특정 Taint를 허용한다는 조건이다. Toleration만으로 해당 Node에 반드시 배치되는 것은 아니다.
- **Node Affinity**는 Pod가 배치될 Node의 Label 조건이다.
- **Pod Affinity / Anti-Affinity**는 다른 Pod의 위치를 기준으로 함께 배치하거나 분산하는 조건이다.
- **Topology Spread Constraints**는 Zone/Hostname 등 Topology Domain 사이에 Pod를 얼마나 고르게 분산할지 정의한다.
- **PriorityClass / Preemption**은 자원이 부족할 때 높은 우선순위 Pod를 위해 낮은 우선순위 Pod를 축출할 수 있게 한다.

Pod QoS Class는 Requests/Limits 설정에 따라 구분한다.

- **Guaranteed**는 각 컨테이너에 CPU와 Memory의 Request 및 Limit이 모두 설정되고, 각 자원에서 Request와 Limit 값이 같은 경우다.
- **Burstable**은 Guaranteed가 아니면서 적어도 하나의 컨테이너에 Request 또는 Limit이 설정된 경우다.
- **BestEffort**는 Pod의 모든 컨테이너에 CPU/Memory Request와 Limit이 없는 경우다.

QoS Class는 Node Memory Pressure에서 Pod Eviction 우선순위 판단에 영향을 준다. 실제 Eviction은 사용량과 Request의 관계, Pod Priority 등도 함께 고려한다. 따라서 “BestEffort가 모든 상황에서 무조건 가장 먼저 종료된다”라고 단정하면 안 된다.

## kubelet과 Pod lifecycle

`kubelet`은 Node마다 실행되며 API Server에서 자신이 맡은 Pod를 관찰하고 Container Runtime과 통신해 실행 상태를 유지한다.

- **Pod Sandbox**는 Pod의 공통 실행 기반이다. 일반적인 Linux Runtime에서는 `pause` 같은 infra container가 PID/Network Namespace의 생명주기를 붙잡아 같은 Pod의 애플리케이션 컨테이너가 네트워크 Namespace를 공유하도록 돕는다. 실제 구현은 Runtime에 따라 다를 수 있다.
- **Init Container**는 애플리케이션 컨테이너보다 먼저 순서대로 실행되고 정상 종료되어야 다음 Init Container/애플리케이션 컨테이너로 진행된다.
- Init Container와 **Sidecar Container**는 같은 말이 아니다. Kubernetes의 Native Sidecar는 `initContainers`에 `restartPolicy: Always`를 지정하는 형태로 정의한다. 일반 Init Container처럼 작업 후 종료되는 컨테이너와 역할이 다르다.
- **Readiness Probe**는 트래픽을 받을 준비가 되었는지 판단한다. 실패하면 Pod Ready Condition이 False가 되고 일반적인 Service Backend 선택에서 제외된다. 컨테이너를 재시작하지는 않는다.
- **Liveness Probe**는 컨테이너가 재시작되어야 할 정도로 비정상인지 판단한다. 실패가 지속되면 kubelet이 컨테이너를 재시작한다.
- **Startup Probe**는 시작이 느린 애플리케이션이 초기화되는 동안 Liveness/Readiness Probe가 성급히 실패하지 않도록 보호한다.
- **preStop Hook**은 컨테이너 종료 과정에서 Stop Signal을 보내기 전에 실행하는 Lifecycle Hook이다. `terminationGracePeriodSeconds`의 시간 예산에 포함된다. Hook이 끝나야 Runtime이 Stop Signal을 전달한다.
- `terminationGracePeriodSeconds`는 컨테이너가 정상 종료할 수 있도록 허용하는 총 유예 시간이다.
- **SIGTERM**은 정상 종료를 요청하는 Signal이다. 컨테이너 Runtime의 기본 Stop Signal이며, 애플리케이션은 이를 받아 신규 요청을 중단하고 처리 중인 작업을 마무리할 수 있다. Runtime은 이미지의 `STOPSIGNAL`을 따를 수도 있다.
- **SIGKILL**은 프로세스를 강제로 종료한다. 애플리케이션이 가로채거나 정리 작업을 수행할 수 없다.
- Kubernetes `lifecycle.stopSignal`은 이미지 `STOPSIGNAL`을 덮어쓸 수 있는 설정이다. 현재 문서 기준 Alpha 기능이며 `ContainerStopSignals` Feature Gate와 `spec.os.name` 등 버전별 조건을 확인해야 한다.

### Pod 생성 과정

1. API Server는 Pod 객체를 저장하고, Controller/Scheduler가 상태를 관찰한다.
2. Scheduler가 Node를 선택하고 Binding을 API Server에 반영한다.
3. Node kubelet이 배정된 Pod를 감지한다.
4. kubelet은 CRI의 `RunPodSandbox`를 호출한다.
5. Runtime은 Pod Sandbox와 Network Namespace를 준비하고 CNI `ADD`를 호출한다.
6. CNI Plugin은 veth 연결, IPAM 주소 할당, Route 등 네트워크 구성을 수행한다.
7. Runtime은 Image/Snapshot과 Container 설정을 준비하고 OCI Runtime으로 실제 프로세스 실행을 요청한다.
8. kubelet이 Container 상태와 Probe 결과를 관찰해 API Server에 보고한다.

실제 Image Pull과 Container 생성 세부 순서는 Runtime 구현에 따라 일부 달라질 수 있다. 중요한 경계는 kubelet이 CRI를 호출하고, Runtime이 CNI/OCI Runtime을 사용한다는 점이다.

### Pod 삭제와 Graceful Shutdown

![Pod 삭제 시 EndpointSlice 갱신과 kubelet의 컨테이너 종료가 병렬로 진행되는 과정]({{ '/images/kubernetes/02-pod-termination-flow.png' | relative_url }})

*그림 2. Control Plane의 Endpoint 상태 갱신과 Node의 프로세스 종료는 병렬·비동기로 진행된다.*

Pod 삭제 요청이 들어오면 API Server가 `deletionTimestamp`와 Grace Period를 기록한다. 이후 다음 두 경로가 병렬로 진행된다.

- **Control Plane 경로:** EndpointSlice Controller가 종료 중인 Pod Endpoint를 `terminating: true`, `ready: false`로 갱신한다. `serving`은 종료 중에도 실제로 응답을 제공하는지 나타낼 수 있다. kube-proxy, Cilium, 기타 Endpoint 소비자는 Watch를 통해 변경을 비동기적으로 반영한다.
- **Node 경로:** kubelet이 Pod 삭제를 감지하고 설정된 경우 `preStop`을 실행한 다음 Runtime에 Container Stop을 요청한다. Runtime은 보통 컨테이너 PID 1에 SIGTERM을 전달하고 애플리케이션의 종료를 기다린다. Grace Period가 만료되면 남은 프로세스에 SIGKILL이 전달될 수 있다.

`preStop`은 EndpointSlice 전파 완료를 보장하지 않는다. Control Plane 갱신과 kubelet 종료는 별도 경로이므로, 고정 `sleep`만으로 새 트래픽이 더 이상 전달되지 않는다고 보장할 수 없다. Drain이 필요하다면 Readiness 전환, 애플리케이션의 신규 요청 거부, 연결 종료 정책, 유예 시간 등을 함께 설계해야 한다.

EndpointSlice의 `ready`는 호환성을 위해 종료 중 Endpoint에서 False가 된다. `serving`은 종료 중에도 실제로 응답 가능한지를 표현한다. 일반적으로 Service Proxy는 Terminating Endpoint를 피하지만 모든 Endpoint가 종료 중인 상황에서는 `serving` 상태를 활용해 트래픽 손실을 줄일 수 있다. 실제 선택 동작은 Proxy 구현과 버전에 따라 확인해야 한다.

## 정리

### Controller와 Scheduler는 etcd에서 직접 상태를 읽고 쓰는가?

일반적으로 아니다. Controller와 Scheduler는 API Server의 List/Watch를 통해 객체 상태를 관찰하고, 변경이 필요하면 API Server에 API 요청을 보낸다. etcd는 API Server가 사용하는 지속성 저장소다. 이 구조 덕분에 각 컴포넌트는 etcd 내부 구현을 직접 알 필요가 없다.

### Pod 객체가 생성되면 바로 컨테이너가 실행되는가?

아니다. Pod 객체 저장, Scheduler의 Node Binding, kubelet의 Pod 관찰, CRI Sandbox 생성, CNI 네트워크 구성, Container 생성/실행은 각각 다른 단계다. Pod가 `Pending` 또는 Container `Waiting` 상태에 머물러도 Pod 객체는 이미 존재할 수 있다.

### CNI Plugin이 실패하면 어떤 상태가 되는가?

Runtime의 `RunPodSandbox` 과정에서 CNI `ADD`가 실패하면 Sandbox 생성 요청이 실패한다. 일반적으로 애플리케이션 컨테이너는 시작되지 못하고 Pod는 `Pending`에 머물며 Event에 `FailedCreatePodSandBox`가 나타날 수 있다. `ContainerCreating`은 Pod Phase가 아니라 Container의 Waiting Reason이다.

### Readiness Probe와 Liveness Probe는 어떻게 다른가?

Readiness는 Service 트래픽을 받을 준비가 되었는지를 판단한다. 실패하면 Pod Ready가 False가 되어 일반 Service Backend 선택에서 제외되지만 컨테이너를 재시작하지 않는다. Liveness는 컨테이너 자체가 비정상인지 판단하며 실패가 지속되면 kubelet이 컨테이너를 재시작한다. 잘못 설계한 Liveness는 일시적인 부하에도 재시작을 반복하는 장애를 만들 수 있다.

### preStop에서 EndpointSlice 전파를 기다리면 무중단 종료가 보장되는가?

아니다. EndpointSlice Controller와 kubelet의 종료 경로는 병렬·비동기다. `preStop` 실행이 EndpointSlice 업데이트 완료를 기다려 주는 것은 아니다. 애플리케이션의 신규 요청 차단, Readiness 전환, 연결 Drain, 종료 유예 시간과 실제 Proxy의 Endpoint 갱신 시간을 함께 설계해야 한다.

---
title: "쿠버네티스 네트워킹"
date: 2026-12-12
categories: [Kubernetes]
tags: [Kubernetes, CNI, Cilium, Istio, Networking]
layout: post
toc: true
math: false
mermaid: true
series: kubernetes
series_order: 2
---

## Kubernetes 주소 체계

Kubernetes 네트워킹을 이해하려면 Node IP, Pod IP, Service ClusterIP, External VIP를 먼저 구분해야 한다.

![Kubernetes의 Node IP, Pod IP, ClusterIP, External VIP와 Service 유형 및 DNS 흐름]({{ '/images/kubernetes/03-service-dns-endpointslice-flow.png' | relative_url }})

*그림 1. 주소의 역할, EndpointSlice를 통한 Backend 상태 배포, DNS 응답 이후의 데이터 경로를 분리했다.*

- **Node IP**는 Node의 NIC에 할당된 주소다. 다른 Node나 외부 네트워크가 해당 Node에 접근할 때 사용한다.
- **Pod IP**는 Pod Network Namespace에 할당된 주소다. Kubernetes Network Model에서 Pod는 고유 IP를 가지고 다른 Pod와 직접 통신할 수 있다.
- **ClusterIP**는 Service에 할당되는 가상 IP다. 일반적인 ClusterIP Service는 안정적인 서비스 진입점을 제공하고, 실제 Backend 선택은 Node의 Service Datapath가 수행한다.
- **External VIP**는 외부 Load Balancer가 제공하는 진입 주소다. Cloud Load Balancer나 MetalLB 등 구현에 따라 할당된다.

NodePort는 IP 주소가 아니라 각 Node에서 Service로 진입하기 위한 Port다. `NodeIP:NodePort` 형태로 접근한다.

## Service 유형과 DNS

- **ClusterIP**는 기본 Service 유형이다. ClusterIP가 DNS 응답으로 반환되고, 클라이언트가 해당 VIP로 연결하면 Service Datapath가 Backend Endpoint를 선택한다.
- **NodePort**는 각 Node의 지정된 Port를 열어 Service로 접근하게 한다. 기본 NodePort 범위는 `30000-32767`이지만 API Server 설정으로 바꿀 수 있다.
- **LoadBalancer**는 외부 Load Balancer 주소를 Service에 연결한다. Cloud Controller나 MetalLB 등 구현에 따라 외부 VIP가 NodePort 또는 다른 Backend 경로로 전달될 수 있다.
- **Headless Service**는 `clusterIP: None`으로 설정한다. DNS가 ClusterIP 대신 Endpoint의 Pod IP 목록을 반환하며, 클라이언트가 Endpoint 선택을 직접 수행할 수 있다. StatefulSet의 안정적인 네트워크 식별에 자주 사용한다.
- **ExternalName**은 일반적인 ClusterIP/Endpoint를 만들지 않고 DNS CNAME을 반환한다. 클라이언트는 해당 외부 DNS 이름으로 연결한다.

일반적인 Service FQDN은 다음 형태다.

`<service>.<namespace>.svc.<cluster-domain>`

예를 들어 `backend.default.svc.cluster.local`은 `default` Namespace의 `backend` Service를 가리킨다. `cluster.local`은 흔한 기본값이지만 클러스터 설정에 따라 달라질 수 있다.

**DNS 조회와 실제 TCP 연결은 별개의 동작이다.** CoreDNS가 ClusterIP를 반환했다고 해서 CoreDNS가 트래픽을 Proxy하는 것은 아니다. 애플리케이션은 DNS 응답을 받은 뒤 별도의 TCP 연결을 Service 주소로 시작한다.

- 일반 ClusterIP Service: DNS가 ClusterIP를 반환한다.
- Headless Service: DNS가 Endpoint IP를 반환한다.
- ExternalName: DNS가 CNAME을 반환한다.

DNS 캐시, TTL, `ndots`, Search Domain 설정은 조회 횟수와 응답 지연에 영향을 줄 수 있다. `ndots`는 이름에 포함된 점의 개수에 따라 Search Domain을 먼저 붙여 질의할지 절대 이름으로 질의할지에 영향을 주는 resolver 설정이다.

## EndpointSlice와 Service Discovery

Service는 안정적인 논리 주소와 Selector를 정의한다. 실제 Pod IP 목록은 EndpointSlice로 관리한다.

- **Service Selector**는 어떤 Pod가 해당 Service의 Backend인지 Label로 결정한다.
- **EndpointSlice Controller**는 Service와 Pod 상태를 관찰해 EndpointSlice 객체를 생성·갱신한다.
- **EndpointSlice**는 Endpoint의 IP, Port, Node, Zone, 조건 등을 분할해 담는다. Endpoint가 많을 때 하나의 큰 Endpoints 객체로만 관리하는 대신 여러 Slice로 나눠 관리한다.
- `ready`는 일반적으로 새 Service 트래픽을 받을 준비가 되었는지 나타낸다.
- `serving`은 Endpoint가 현재 실제로 응답을 제공하고 있는지를 나타낸다.
- `terminating`은 Pod가 삭제되어 종료 과정에 들어갔는지를 나타낸다.

Pod가 삭제되면 EndpointSlice에서 `terminating: true`가 설정되고, 호환성을 위해 `ready: false`가 된다. 다만 종료 중에도 응답할 수 있는 Endpoint는 `serving: true`일 수 있다. Service Proxy는 보통 Terminating Endpoint를 제외하지만, 모든 Endpoint가 종료 중인 경우 `serving` 상태를 활용해 트래픽 손실을 줄일 수 있다.

kube-proxy 또는 Cilium Agent는 Service와 EndpointSlice 변경을 Watch하고 해당 정보를 Node의 Datapath에 반영한다. 패킷이 들어올 때마다 API Server에 Backend를 조회하는 구조가 아니다.

## Service Load Balancing: kube-proxy와 Cilium

Service의 ClusterIP는 일반적인 Linux Interface에 직접 설정된 주소가 아니다. Service Datapath가 해당 VIP를 Backend Endpoint로 변환하거나 Socket 수준에서 Backend를 선택한다.

- **kube-proxy iptables mode**는 Netfilter Rule을 구성한다. ClusterIP/Port로 들어온 연결을 Endpoint로 DNAT하고 Conntrack이 연결과 NAT 상태를 관리한다.
- **kube-proxy IPVS mode**는 IPVS의 Virtual Server와 Real Server 구조로 Service Load Balancing을 수행한다.
- **kube-proxy nftables mode**는 nftables 기반 Rule을 구성해 Service 트래픽을 처리한다.
- **Cilium kube-proxy replacement**는 eBPF Service Datapath로 ClusterIP, NodePort 등 Service Load Balancing을 구현한다. Service/Backend 상태를 BPF Map에 반영하고 Hook 위치에 따라 Socket 또는 Packet 단계에서 Backend를 선택한다.

`DNAT(Destination NAT)`는 목적지 IP/Port를 변경한다. 예를 들어 `10.96.0.20:80`을 실제 Backend `10.244.2.12:8080`으로 바꾼다. `SNAT(Source NAT)`는 출발지 IP/Port를 변경한다. `Conntrack(Connection Tracking)`은 연결 상태와 NAT 매핑을 기록해 응답 패킷의 역변환을 처리한다.

kube-proxy와 Cilium kube-proxy replacement는 같은 Service Load Balancing 역할을 구현하는 선택지다. 일반적인 구성에서 두 구현이 동일 Service의 같은 경로를 동시에 처리한다고 가정하면 안 된다.

## Pod-to-Pod 통신: 같은 Node와 다른 Node

각 Pod는 Network Namespace를 가지며 그 안에 `lo`, `eth0` 등의 Interface와 IP, Route, Neighbor Table이 존재한다. 같은 Pod의 컨테이너는 Network Namespace를 공유하므로 동일 Pod IP와 Port 공간을 사용한다.

### 같은 Node의 Pod 간 통신

1. Source Pod의 애플리케이션이 목적지 Pod IP로 패킷을 보낸다.
2. 패킷은 Pod Network Namespace의 `eth0`에서 Host 쪽 veth Peer로 이동한다.
3. Host Network Namespace의 Route와 CNI Datapath가 목적지 Pod의 Interface를 선택한다.
4. Destination Pod의 veth Peer를 통해 해당 Pod Network Namespace로 전달된다.

`veth pair`는 서로 연결된 가상 Ethernet Interface 두 개다. 한쪽이 Pod Network Namespace에, 다른 쪽이 Host Network Namespace에 놓인다. 모든 CNI가 Linux Bridge를 사용하는 것은 아니다. Cilium은 eBPF와 Routing을 이용해 Bridge 없이 전달할 수 있다.

### 다른 Node의 Pod 간 통신

다른 Node에 있는 Pod로 전달할 때는 CNI가 구성한 Node 간 Routing을 사용한다. 대표적으로 Overlay와 Native Routing 방식이 있다.

- **Underlay Network**는 Node 사이의 실제 물리/가상 네트워크다. NIC(Network Interface Card), Switch, Router, VLAN, IP Routing 등을 사용해 Node IP 간 통신을 제공한다. **L2**는 Ethernet/MAC 기반 링크 계층이고, **L3**는 IP 주소와 Routing을 다루는 네트워크 계층이다.
- **Overlay Network**는 Underlay 위에 별도의 논리적 네트워크를 만든다. Pod의 Inner Packet을 Node 간 Tunnel의 Outer Packet으로 **캡슐화(Encapsulation)**하고 수신 Node에서 외부 Header를 제거(**Decapsulation**)한다.
  - Inner Header에는 원래 Pod Source/Destination IP가 남는다.
  - Outer Header에는 Source/Destination Node IP가 들어간다.
  - VXLAN은 일반적으로 UDP 4789 포트를 사용하고 Cilium의 기본 VXLAN 포트는 8472다. Geneve는 UDP 6081을 사용한다. 실제 포트는 구현 및 설정을 확인해야 한다.
  - **MTU(Maximum Transmission Unit)**는 한 링크에서 전송할 수 있는 L3 Packet의 최대 크기다. 캡슐화 Header만큼 Inner Packet에 사용할 수 있는 MTU가 줄어든다. **PMTU Discovery(Path MTU Discovery)**는 목적지까지의 경로에서 허용되는 최대 Packet 크기를 알아내는 과정이며, ICMP 차단이나 MTU 불일치가 있으면 대용량 전송만 멈추거나 지연되는 문제가 생길 수 있다.
- **Native Routing**은 Overlay Tunnel 없이 Underlay가 Pod CIDR 경로를 직접 알고 라우팅하는 방식이다. Node별 Pod CIDR Route를 정적 Route, Cloud Route 또는 BGP 등으로 배포할 수 있다.
- **BGP(Border Gateway Protocol)**는 Router 사이에서 IP Prefix 경로를 광고·교환하는 Routing Protocol이다. Cilium BGP Control Plane은 Node의 Pod CIDR 등 경로를 외부 Router에 광고하도록 구성할 수 있다.

![Same-node와 Cross-node Pod 통신, Underlay·Overlay·Native Routing, ARP/NDP와 Neighbor Table 흐름]({{ '/images/kubernetes/07-pod-packet-underlay-overlay-neighbor.png' | relative_url }})

*그림 2. Same-node는 Host 내부 veth/Datapath로 전달할 수 있고, Cross-node는 Overlay 또는 Native Routing을 사용한다.*

## Route Table, Neighbor Table, ARP/NDP

패킷 전달 시 Route Table과 Neighbor Table을 혼동하지 않아야 한다.

1. **Route Table**은 목적지 IP에 맞는 경로를 찾는다. 여러 경로가 일치하면 가장 구체적인 Prefix를 고르는 **Longest Prefix Match**를 적용해 출력 Interface와 Next Hop을 결정한다.
2. Next Hop이 정해지면 **Neighbor Table**에서 Next Hop IP에 대응하는 MAC 주소를 찾는다. Cache에 유효한 항목이 있으면 재사용한다.
3. MAC 주소를 모르면 IPv4는 ARP, IPv6는 NDP를 통해 알아낸다. 즉 ARP/NDP는 매 Packet마다 실행되는 것이 아니라 Neighbor Cache에 필요한 항목이 없거나 갱신이 필요할 때 동작한다.
4. Ethernet Frame의 Destination MAC을 채워 출력 Interface로 보낸다.

목적지가 같은 Subnet이면 보통 목적지 IP 자체가 Next Hop이 된다. 다른 Subnet이면 Gateway IP가 Next Hop이 되므로 최종 목적지 Pod의 MAC이 아니라 Gateway의 MAC을 조회한다.

## 외부에서 클러스터로 들어오는 트래픽

일반적인 North-South 트래픽 흐름은 다음과 같다.

`Client → DNS → External LB/VIP → Node/Service → Ingress Gateway → Service/Endpoint → Pod`

- DNS는 외부 도메인을 External VIP로 해석한다.
- Cloud Load Balancer 또는 MetalLB가 VIP로 들어오는 트래픽을 Node/Service로 전달한다.
- MetalLB **L2 Mode**는 선택된 Node의 Speaker가 ARP(IPv4)/NDP(IPv6) 응답을 통해 VIP의 도달성을 광고한다. 같은 L2 네트워크에서 VIP에 대한 MAC 해석 결과가 해당 Node로 향하도록 만드는 동작이지, MetalLB Speaker가 Pod에 직접 Proxy하는 기능은 아니다.
- MetalLB **BGP Mode**는 Speaker가 외부 Router와 BGP Session을 맺고 LoadBalancer IP Prefix 경로를 광고한다. L2 Mode와 BGP Mode는 VIP를 네트워크에 알리는 서로 다른 방식이다.
- Node에 도착한 Service 트래픽은 kube-proxy 또는 Cilium Datapath가 Backend로 전달한다.
- Istio Ingress Gateway를 사용하는 경우 Envoy Gateway가 외부 TLS 종료, Host/Path/Header 기반 L7 Routing 등을 수행한 뒤 내부 Workload로 연결한다.

`externalTrafficPolicy: Cluster`는 Node가 다른 Node의 Endpoint로도 전달할 수 있어 출발지 IP가 SNAT될 수 있다. `Local`은 해당 Node의 로컬 Endpoint로만 전달해 원본 Client IP 보존에 유리하지만, 요청을 받은 Node에 로컬 Endpoint가 없으면 트래픽을 처리하지 못할 수 있다. 실제 동작은 LB와 Service 구현에 따라 확인한다.

## Istio Sidecar: Envoy가 트래픽을 처리하는 과정

Istio Sidecar Mode는 각 Application Pod에 Envoy Proxy를 배치한다. 애플리케이션은 기존처럼 TCP 연결을 만들지만 Pod Network Namespace의 Traffic Capture Rule이 트래픽을 Envoy로 Redirect한다.

![Istio Sidecar에서 App A의 요청이 Envoy A, Node/CNI Datapath, Envoy B를 거쳐 App B에 도달하는 흐름]({{ '/images/kubernetes/04-istio-sidecar-kube-proxy-flow.png' | relative_url }})

*그림 3. Sidecar Proxy의 제어 설정 배포와 App-to-App 데이터 경로를 분리했다.*

- **Istio CNI / iptables**는 Pod Network Namespace에서 Inbound/Outbound TCP 트래픽을 Envoy로 Redirect하도록 Rule을 구성한다. `REDIRECT`는 목적지 Port를 로컬 Proxy Port로 바꾸는 방식이고, `TPROXY`는 원래 목적지 정보를 보존한 채 Transparent Proxy Socket으로 전달하기 위해 Policy Routing 등을 함께 사용한다.
- 일반적인 Sidecar 구성에서 Envoy Outbound Listener는 `15001`, Inbound Listener는 `15006`을 사용한다. 실제 포트와 캡처 방식은 REDIRECT/TPROXY, 제외 포트, Host Network 사용 등에 따라 달라질 수 있다.
- DNS 조회는 TCP 애플리케이션 연결보다 먼저 일어난다. Sidecar Mode에서 DNS Proxy Capture는 선택 기능이며 기본적으로 활성화된다고 가정하면 안 된다. 별도 설정이 없다면 DNS는 일반적인 Pod DNS 경로(CoreDNS 등)로 질의하고, 애플리케이션 TCP 연결이 Sidecar Capture 대상이 된다.
- **Envoy**는 Istiod로부터 **xDS(Envoy Discovery Service API)** 설정을 받는다. xDS는 Control Plane이 Proxy에 Listener, Route, Cluster, Endpoint, Secret 정보를 동적으로 전달하는 API 계열이다.
  - `LDS(Listener Discovery Service)`는 Proxy가 어떤 주소/Port에서 Listen할지 전달한다.
  - `RDS(Route Discovery Service)`는 HTTP 요청을 어떤 Route/Cluster로 보낼지 전달한다.
  - `CDS(Cluster Discovery Service)`는 Upstream Cluster 정보를 전달한다.
  - `EDS(Endpoint Discovery Service)`는 Cluster에 속한 실제 Backend Endpoint 목록을 전달한다.
  - `SDS(Secret Discovery Service)`는 인증서와 Secret 정보를 전달한다.
- **PeerAuthentication**은 Workload 간 mTLS 모드를 정의하고, **AuthorizationPolicy**는 인증된 주체가 어떤 요청을 할 수 있는지 허용/거부한다.
- Source Envoy가 mTLS로 암호화한 트래픽은 Destination Envoy가 복호화하고 AuthorizationPolicy 등을 평가한 뒤 Application으로 전달한다.

### Istio EDS와 kube-proxy의 관계

애플리케이션이 ClusterIP로 연결하더라도 항상 kube-proxy의 DNAT을 거치는 것은 아니다.

1. 애플리케이션의 연결은 Sidecar Outbound Capture를 거쳐 Envoy로 전달된다.
2. Envoy가 EDS로 받은 Pod IP Endpoint를 직접 선택해 Upstream Connection을 만들면, 해당 연결은 ClusterIP VIP를 대상으로 하지 않으므로 kube-proxy의 ClusterIP DNAT을 거치지 않을 수 있다.
3. 반대로 Envoy Upstream이 ClusterIP를 대상으로 연결하거나 Mesh Capture에서 제외된 일반 Service 트래픽이면 kube-proxy/Cilium Service Datapath가 VIP를 Backend로 변환할 수 있다.

따라서 실제 경로를 설명할 때는 “Service를 사용했으니 무조건 kube-proxy를 탄다”라고 가정하지 말고, Envoy가 선택한 Upstream 주소와 CNI/Service LB 설정을 확인해야 한다.

## Istio Sidecar + Cilium 통합

Cilium이 CNI로 Pod 네트워크를 담당하는 것과 kube-proxy를 대체하는 것은 별도의 설정이다.

![Istio Sidecar와 Cilium의 kube-proxy 유지 및 완전 대체 구성, eBPF Hook별 역할]({{ '/images/kubernetes/05-istio-cilium-integration.png' | relative_url }})

*그림 4. kube-proxy 유지 구성과 Cilium kube-proxy replacement 구성을 구분했다.*

- **kube-proxy 유지:** `kubeProxyReplacement: false`가 기본값이며 Cilium과 Istio를 함께 사용할 때 공식 Cilium 가이드가 권장하는 단순 통합 경로다. kube-proxy가 ClusterIP Service Load Balancing을 담당하고 Cilium은 CNI, Routing, NetworkPolicy 등 다른 Datapath 기능을 담당한다.
- **kube-proxy 완전 대체:** `kubeProxyReplacement: true`로 Cilium이 Service Load Balancing까지 담당한다. Istio Proxy Redirection과 충돌하지 않도록 공식 통합 가이드에서 `socketLB.hostNamespaceOnly: true`, `cni.exclusive: false` 설정을 요구한다.
  - `socketLB.hostNamespaceOnly: true`는 Pod Network Namespace 안에서 Socket LB가 ClusterIP를 Backend IP로 먼저 바꾸는 것을 피하고, 필요한 경우 TC Datapath에서 Service Lookup을 수행하도록 한다.
  - `cni.exclusive: false`는 Istio CNI와 같은 다른 CNI Plugin이 Node에서 동작할 수 있도록 CNI 설정을 조정한다.

### eBPF Hook은 적용 위치와 역할이 다르다

- **Socket BPF**는 `connect()`(TCP/Connected UDP), `sendmsg()`/`recvmsg()`(UDP) 같은 Socket System Call 경로에서 Service IP를 Backend Socket 주소로 바꿀 수 있다. 이를 Socket-Level Load Balancing이라고 한다.
- **TC BPF**는 Network Interface의 Ingress/Egress Packet 경로에 붙는다. veth, Tunnel 등에서 Packet Forwarding, Policy, NAT, Service LB 등에 활용된다.
- **XDP**는 지원되는 NIC Driver의 매우 이른 Receive 경로에서 실행될 수 있다. 모든 Pod veth 패킷이 XDP를 통과하는 것은 아니다.
- **BPF Verifier**는 eBPF 프로그램을 커널에 적재하기 전에 메모리 접근과 제어 흐름 등을 정적으로 검사해 안전하지 않은 실행을 거부한다.
- **BPF Map**은 eBPF 프로그램과 User Space Agent가 공유하는 Key-Value 자료구조다. Service/Backend, Conntrack, Policy 등의 상태를 담을 수 있으며 실제 Map 구성과 이름은 Cilium 버전·설정에 따라 달라진다.

모든 패킷이 `Socket BPF → TC → XDP` 순서로 실행되는 것은 아니다. Socket Hook, TC Hook, XDP는 서로 다른 Hook Point이며 적용 위치와 목적이 다르다.

Cilium과 Istio L7 Policy를 동시에 운영할 때는 정책 책임을 구분해야 한다. **L3 Policy**는 IP/CIDR와 Identity, **L4 Policy**는 TCP/UDP 등 Protocol과 Port, **L7 Policy**는 HTTP Method/Path/Header 등 애플리케이션 계층 정보를 기준으로 판단한다. Cilium 공식 가이드는 Cilium과 Istio의 L7 HTTP Policy를 같은 경로에서 동시에 사용하는 것을 Split-Brain 위험 때문에 권장하지 않는다. Istio mTLS로 암호화된 Application Payload는 Cilium L7에서 평문 HTTP Header로 볼 수 없다.

## Istio Ambient: ztunnel과 Waypoint

Ambient Mode는 Pod마다 Sidecar를 주입하는 대신 Node-local `ztunnel`을 기본 L4 Proxy로 사용한다. L7 Routing, HTTP Authorization, HTTP Telemetry가 필요할 때 선택적으로 Waypoint Envoy를 추가한다.

![Istio Ambient의 기본 ztunnel L4 경로와 Waypoint를 사용하는 L7 경로, Cilium 네트워크 경계]({{ '/images/kubernetes/06-istio-ambient-cilium-flow.png' | relative_url }})

*그림 5. Waypoint가 없는 L4 경로와 Waypoint를 거치는 L7 경로를 분리했다.*

- **Istio CNI**는 Ambient에 참여하는 Pod의 Network Namespace에 Traffic Redirection Rule을 구성해 Inbound/Outbound 트래픽을 Node-local ztunnel이 처리하도록 연결한다.
- **ztunnel**은 Node마다 실행되는 L4 Proxy다. Workload Identity, mTLS, L4 Authorization, Telemetry를 처리하지만 Application HTTP Header를 해석하거나 HTTP Routing을 수행하지 않는다.
- **HBONE(HTTP-Based Overlay Network Environment)**은 HTTP CONNECT 기반의 Tunnel Protocol이다. Istio Ambient에서는 HTTP/2와 mTLS를 이용해 Workload 간 암호화된 L4 Tunnel을 구성한다. **논리적인 Proxy 역할은 ztunnel이 담당하지만, 실제 HBONE Encapsulation은 Source Pod Network Namespace에서 이뤄지고 Decapsulation은 Destination Pod Network Namespace에서 이뤄진다.** 따라서 그림의 `Source ztunnel → Destination ztunnel`은 논리적인 처리 경로를 나타낸다.
- **Waypoint Proxy**는 Envoy 기반의 L7 Proxy다. `istio.io/use-waypoint` 등으로 대상 Service/Namespace에 Waypoint를 지정한 경우 해당 트래픽을 처리한다. Waypoint는 HBONE으로 전달된 트래픽을 받아 L7 정책을 적용하며, 처리 후 Destination ztunnel로 두 번째 HBONE 연결을 만든다.
  - Waypoint가 없는 기본 경로는 Source ztunnel → HBONE → Destination ztunnel → Pod다.
  - Waypoint가 필요한 Service 경로는 Source ztunnel → HBONE #1 → Waypoint Envoy → HBONE #2 → Destination ztunnel → Pod로 흐른다.
  - Waypoint는 HTTP Routing, L7 AuthorizationPolicy, Retry/Timeout 등 L7 기능을 처리한다.

### Ambient + Cilium의 책임 경계

Cilium은 Pod/Node Routing, Service Datapath, L3/L4 NetworkPolicy 등을 담당하고 Istio Ambient는 Workload Identity, mTLS, L4/L7 Mesh Policy를 담당한다.

- HBONE 내부의 Application Payload는 mTLS로 암호화되므로 Cilium이 이를 HTTP Header 등 L7 데이터로 해석할 수 없다.
- Cilium의 L3/L4 정책은 Network Datapath의 관찰 지점과 실제 경로에 따라 적용된다. Waypoint가 개입하면 Destination ztunnel이 원본 Workload가 아니라 Waypoint의 Identity를 보게 될 수 있다. Source Identity에 의존하는 L4 정책은 어느 지점에서 평가할지 설계해야 한다.
- Cilium VXLAN/Geneve가 HBONE을 항상 한 번 더 감싼다고 가정하면 안 된다. Cilium의 Overlay/Native Routing 모드와 Ambient Redirection 경로를 함께 확인해야 한다.
- Istio Ambient의 Waypoint와 Cilium L7 Policy를 같은 트래픽에 중복 적용할 경우 정책 책임과 암호화 경계를 명확히 설계해야 한다.

## 정리

### Pod A가 `backend.default.svc.cluster.local:80`을 호출할 때 Pod B의 IP는 누가 알려주는가?

일반 ClusterIP Service라면 CoreDNS가 Service의 ClusterIP를 반환한다. CoreDNS가 Pod B의 IP를 알려주는 것이 아니다. Service와 Pod 상태를 관찰하는 EndpointSlice Controller가 Backend 목록을 EndpointSlice에 기록하고, kube-proxy 또는 Cilium Agent가 Service와 EndpointSlice 변화를 Watch해 Node의 Datapath를 갱신한다. 실제 연결 시 Datapath가 Backend를 선택해 Pod IP/Port로 전달한다. Headless Service는 예외적으로 DNS가 Endpoint Pod IP를 직접 반환한다.

### 다른 Node의 Pod로 패킷을 보낼 때 최종 Pod MAC 주소를 ARP로 찾는가?

일반적으로 Node 간 Underlay에서 최종 Pod MAC을 직접 찾는 것이 아니다. Route Table이 목적지 Pod CIDR의 Next Hop으로 Remote Node 또는 Gateway를 선택하면 Neighbor Table은 그 Next Hop IP에 대응하는 MAC을 찾는다. Overlay라면 Inner Pod Packet을 Outer Node IP/UDP Tunnel Packet으로 캡슐화해 전송한다. Native Routing이라면 Underlay가 Pod CIDR 경로를 직접 알고 있어야 한다.

### Istio Sidecar를 적용하면 kube-proxy는 항상 동작하는가?

아니다. 앱 연결은 Sidecar의 Outbound Capture를 통해 Envoy로 전달된다. Envoy가 EDS로 실제 Pod IP를 직접 선택하면 ClusterIP VIP가 Upstream 목적지가 아니므로 kube-proxy의 ClusterIP DNAT을 거치지 않을 수 있다. Envoy가 ClusterIP를 대상으로 연결하거나 Sidecar Capture에서 제외된 Service 트래픽은 kube-proxy/Cilium Service Datapath를 거칠 수 있다.

### Cilium과 Istio를 함께 쓸 때 kube-proxy를 제거하려면 무엇을 확인해야 하는가?

Cilium 공식 Istio 통합 가이드는 kube-proxy 유지 구성을 기본 권장한다. 완전 대체를 선택한다면 `kubeProxyReplacement: true`, `socketLB.hostNamespaceOnly: true`, `cni.exclusive: false`를 함께 확인해야 한다. Socket LB가 Pod Network Namespace에서 ClusterIP를 먼저 바꾸면 Istio Proxy Redirection과 충돌할 수 있으므로 Host Namespace Only 설정이 중요하다.

### Ambient에서 ztunnel과 Waypoint는 각각 무엇을 처리하는가?

ztunnel은 Node-local L4 Proxy로 Workload Identity, mTLS, L4 Authorization과 Tunnel 전달을 담당한다. HTTP Header를 해석하지 않는다. Waypoint는 선택적으로 배치하는 Envoy 기반 L7 Proxy로 HTTP Routing, Header 기반 Authorization, Retry/Timeout, L7 Telemetry 등을 처리한다. Waypoint가 없는 Workload는 ztunnel만으로 L4 Secure Overlay를 사용할 수 있다.

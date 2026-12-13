---

title: "쿠버네티스 네트워킹"
date: 2027-12-12
categories: [Kubernetes]
tags: [Kubernetes]
layout: post
toc: true
math: false
mermaid: true
series: kubernetes
series_order: 0

---

## Istio + kube-proxy CNI 트래픽 요청 처리 흐름

![img_1.png](img_1.png)

1. External Client → External LoadBalancer
   2. 외부 사용자가 클러스터 진입점(NLB/Cloud LB/NodePort)으로 요청을 보낸다. 이때 서비스의 externalTrafficPolicy가 Cluster인지 Local인지에 따라 이후 노드 진입 시 SNAT 발생 여부가 결정된다.

2. External LoadBalancer → Istio Ingress Gateway
   3. 로드밸런서가 트래픽을 Istio Ingress Gateway(Envoy 인그레스 파드)로 전달한다. 게이트웨이는 Gateway 및 VirtualService 설정을 기준으로 외부 TLS를 종료하고 L7 라우팅과 내부 mTLS 세션을 시작한다.

3. Istio Ingress Gateway → Node A 커널 & veth pair
   4. 게이트웨이가 결정한 목적지 서비스(ClusterIP) 트래픽이 veth pair를 통해 호스트 네트워크 네임스페이스로 내려가 kube-proxy(iptables/IPVS)와 conntrack을 거쳐 백엔드 파드 IP로 DNAT된다.

4. Istio Ingress Gateway → Sidecar Envoy A / 대상 파드 사이드카
   5. 라우팅된 인그레스 패킷이 목적지 파드의 인바운드 iptables(ISTIO_REDIRECT)를 거쳐 로컬 Sidecar Envoy로 진입해 mTLS 복호화 및 AuthorizationPolicy 검사를 거친 뒤 앱에 전달된다.

5. Pod A App → CoreDNS
   6. 동일/타 노드 통신을 시작할 때 Pod A의 App Container A가 대상 서비스 FQDN(service.ns.svc.cluster.local)을 CoreDNS에 질의해 ClusterIP를 응답받는다.

6. Pod A App → iptables REDIRECT 15001/15006
   7. Pod A의 앱이 ClusterIP로 요청을 송신하면, 파드 네트워크 네임스페이스의 iptables(OUTPUT 체인 ISTIO_REDIRECT)가 패킷을 가로채 로컬 Sidecar Envoy A 포트(15001)로 리다이렉트한다.

7. Sidecar Envoy A 내부 처리
   8. Sidecar Envoy A가 istiod로부터 받은 xDS(VirtualService, DestinationRule, PeerAuthentication, AuthorizationPolicy)를 적용해 엔드포인트 선택, L7 라우팅, mTLS 암호화를 수행한다.

8. Sidecar Envoy A → Node A vethA1 ↔ vethA2 & 커널
   9. 암호화된 아웃바운드 패킷이 vethA1 ↔ vethA2를 건너 Node A 호스트 커널로 진입한다. 여기서 kube-proxy(iptables 또는 IPVS 해시 테이블)가 ClusterIP를 실제 대상 파드 IP로 DNAT하고 conntrack 테이블에 연결 상태를 기록한다.

9. Node A 커널 iptables/kube-proxy/conntrack 분기
    10. DNAT으로 확정된 목적지 파드 IP가 동일 노드(10.244.1.9)인지 타 노드(10.244.2.12)인지 커널 라우팅 테이블이 판별해 동일 노드 경로(10) 또는 타 노드 경로(11)로 분기한다.

10. Node A vethC1 ↔ vethC2 → Sidecar Envoy C → Pod C App [동일 노드]
    11. 동일 노드의 Pod C 대상인 경우, Linux Bridge/로컬 라우팅과 vethC1 ↔ vethC2를 거쳐 Pod C의 인바운드 iptables → Sidecar Envoy C(mTLS 복호화·검증) → App Container C로 전달된다.

11. Node A Linux Bridge & Routing Table → CNI Datapath [타 노드 준비]
    12. 타 노드의 Pod B 대상인 경우, Node A의 라우팅 테이블/ARP 및 CNI 데이터패스가 VXLAN/Geneve 오버레이 캡슐화(또는 BGP/네이티브 라우팅 설정)를 수행한다.

12. Node A ↔ Node B 노드 간 전송
    13. 캡슐화된(또는 네이티브 라우팅되는) 패킷이 물리/가상 네트워크 인터커넥트를 통해 Worker 2(Node B)로 전송된다.

13. Node B CNI Transport → iptables/conntrack → vethB1 ↔ vethB2
    14. Node B 커널이 VXLAN/Geneve 디캡슐레이션과 conntrack/iptables 인바운드 처리를 거친 뒤 vethB1 ↔ vethB2를 통해 Pod B 네트워크 네임스페이스로 패킷을 밀어 넣는다.

14. Sidecar Envoy B → Pod B App
    15. Pod B의 인바운드 iptables가 패킷을 Sidecar Envoy B(포트 15006)로 보내 mTLS 복호화 및 AuthorizationPolicy 검증을 마친 뒤 App Container B에 최종 전달한다.

## Istio + Cilium 트래픽 요청 처리 흐름

![img.png](img.png)

1. External Client → External L4/L7 LoadBalancer
   2. 외부 클라이언트가 NLB/ALB/NodePort로 요청을 보내며, externalTrafficPolicy 설정에 따라 출발지 IP 보존 또는 노드 SNAT 여부가 정해진다.

2. External LoadBalancer → Istio Ingress Gateway
   3. 유입된 트래픽이 Istio Ingress Gateway 파드로 들어가 Gateway 및 VirtualService 규칙에 따라 외부 TLS 종료와 L7 라우팅, 클러스터 내부 mTLS 시작이 이루어진다.

3. Istio Ingress Gateway → Node A veth / Cilium eBPF
   4. 게이트웨이를 나온 내부 트래픽이 veth를 통해 호스트의 Cilium eBPF 데이터패스로 내려가 백엔드 서비스 로드밸런싱 및 목적지 파드 탐색 단계로 진입한다.

4. Node A Cilium eBPF → 대상 파드 veth
   5. Cilium의 Service LB Map과 Endpoint Map 조회를 통해 백엔드 파드 IP로 DNAT된 패킷이 대상 파드의 veth 인터페이스로 전달된다.

5. Pod A App → CoreDNS DNS 질의
   6. Pod A의 App Container A가 호출할 서비스 이름(service.ns.svc.cluster.local)을 CoreDNS에 조회해 ClusterIP를 획득한다.

6. Pod A App → Sidecar Envoy A 리다이렉션
   7. Pod A의 앱이 송신한 패킷이 파드 내 리다이렉션 규칙(포트 15001/15006)에 의해 로컬 Sidecar Envoy A로 전달된다.

7. Sidecar Envoy A mTLS & L7 정책 처리
   8. Sidecar Envoy A가 istiod로부터 동기화받은 VirtualService, DestinationRule, AuthorizationPolicy를 평가하고 페이로드를 mTLS로 암호화한다.

8. Sidecar Envoy A → vethA1 ↔ vethA2 & eBPF Hook Points
   9. 패킷이 vethA1 ↔ vethA2를 건너면서 소켓 레벨(sockops/connect), TC(Traffic Control), XDP, cilium_host/cilium_net 등 Cilium eBPF 커널 훅을 트리거한다.

9. BPF Maps & Kernel NAT — Service LB/Endpoint/Conntrack/CiliumNetworkPolicy
    10. eBPF 프로그램이 iptables 체인 순회 대신 해시 기반 BPF Maps를 직접 조회해 Service LB 엔드포인트 선택, DNAT/SNAT, Conntrack Map 기록, CiliumNetworkPolicy L3/L4 검증을 한 번에 수행한다.

10. Node A vethC1 ↔ vethC2 → Sidecar Envoy C → Pod C App [동일 노드]
    11. 목적지가 같은 노드의 Pod C이면 오버레이 캡슐화 없이 eBPF 패스트 패스와 vethC1 ↔ vethC2를 통해 Sidecar Envoy C로 바로 넘어가고, mTLS 복호화·L7 검증 후 App Container C에 도달한다.

11. Node A Cilium Tunnel 캡슐화 준비 [타 노드]
    12. 목적지가 원격 노드의 Pod B이면 Host Datapath A가 설정에 따라 VXLAN/Geneve 오버레이 헤더로 캡슐화(또는 BGP/네이티브 라우팅 경로 선택)한다.

12. Node A ↔ Node B 노드 간 전송
    13. 캡슐화된 패킷이 노드 간 네트워크를 통해 Worker 2(Node B)의 터널 엔드포인트로 전송된다.

13. Node B eBPF Decap & Conntrack/CiliumNetworkPolicy → vethB1 ↔ vethB2
    14. Node B의 Cilium eBPF 데이터패스가 터널 헤더를 제거(Decapsulation)하고 Conntrack Map 및 CiliumNetworkPolicy를 확인한 뒤 vethB1 ↔ vethB2를 통해 Pod B로 전달한다.

14. Sidecar Envoy B → Pod B App
    15. Pod B의 Sidecar Envoy B(포트 15006)가 mTLS 복호화와 L7 AuthorizationPolicy 필터링을 완료한 뒤 App Container B에 패킷을 전달한다.

## Istio Ambient (ztunnel + Waypoint) + Cilium 트래픽 요청 처리 흐름

1. External Client → External Cloud LoadBalancer & kube-apiserver
   2. 외부 요청이 NLB/NodePort로 유입된다. (상단 컨트롤 플레인 영역의 kube-apiserver & etcd가 모든 파드·서비스·정책 상태를 저장하는 기준점이 된다.)

2. External LoadBalancer → Istio Ingress Gateway & istiod 동기화
   3. 로드밸런서에서 전달된 요청이 Istio Ingress Gateway로 들어와 TLS 종료 및 Gateway/VirtualService 기반 L7 라우팅을 수행한다. (상단 istiod는 xDS와 SPIFFE/SPIRE HBONE mTLS 인증서를 배포한다.)

3. CoreDNS 서비스 디스커버리
   4. 클러스터 내부에서 서비스 이름을 호출할 때 CoreDNS가 service.ns.svc.cluster.local 도메인을 ClusterIP로 변환해 응답한다.

4. cilium-operator IPAM & 정책 관리
   5. cilium-operator와 각 노드의 cilium-agent가 파드 IP 대역(IPAM)과 CiliumNetworkPolicy 및 eBPF 맵을 동기화한다.

5. Sidecarless Pod A App → CoreDNS 및 Istio/Cilium CRD 적용
   6. 사이드카가 없는 Pod A의 App Container A가 통신을 시작하기 위해 CoreDNS로 서비스 주소를 조회하며, Gateway, VirtualService, DestinationRule, PeerAuthentication, AuthorizationPolicy, CiliumNetworkPolicy 규칙이 데이터패스에 반영되어 있다.

6. Pod A App → vethA1 ↔ vethA2 직접 호스트 진입
   7. Pod A에는 사이드카 프록시가 없으므로, 앱에서 나간 패킷이 로컬 Envoy를 거치지 않고 vethA1 ↔ vethA2를 통해 곧바로 Node A의 호스트/Ambient 계층으로 내려간다.

7. Node A Cilium eBPF Datapath & BPF Maps 처리
   8. sockops/TC/XDP 훅과 Service LB Map, Endpoint Map, Conntrack Map이 동작해 kube-proxy 없이 ClusterIP를 백엔드 파드 IP로 DNAT(및 필요 시 SNAT)하고 CiliumNetworkPolicy L3/L4 검사를 수행한다.

8. Node A Node ztunnel A L4 & HBONE mTLS 터널링
   9. L4 메시 에이전트인 Node ztunnel A가 워크로드 SPIFFE 아이덴티티로 패킷을 감싸 HBONE(HTTP-Based Overlay Network Environment, TCP/HTTP2 기반 mTLS 터널) 세션을 생성한다.

9. Shared Waypoint Proxy A L7 정책/인가 [L7 필요 시]
    10. 대상 서비스나 네임스페이스에 VirtualService, DestinationRule, L7 AuthorizationPolicy가 설정된 경우 트래픽이 공유 Waypoint Proxy A(Envoy 기반 L7 프록시)로 전달되어 L7 규칙을 집행한다.

10. Node A vethC1 ↔ vethC2 → Sidecarless Pod C App [동일 노드]
    11. 동일 노드의 Pod C가 목적지라면 Node ztunnel A에서 HBONE mTLS 터널을 종단한 뒤 vethC1 ↔ vethC2를 거쳐 사이드카 없이 App Container C에 바로 전달된다.

11. Node A Cilium CNI Tunnel Encap [타 노드 준비]
    12. 타 노드의 Pod B가 목적지라면 HBONE mTLS로 암호화된 패킷이 Cilium CNI 설정에 따라 VXLAN/Geneve 터널 헤더로 캡슐화(또는 BGP/네이티브 라우팅 선택)된다.

12. Node A ↔ Node B 노드 간 전송
    13. 캡슐화된 HBONE 패킷이 노드 간 네트워크 인터커넥트를 통해 Worker 2(Node B)로 전송된다.

13. Node B Cilium Tunnel Endpoint 디캡슐레이션 & BPF Maps
    14. Node B의 Cilium eBPF 계층이 VXLAN/Geneve 외곽 헤더를 벗기고 BPF Maps와 CiliumNetworkPolicy를 검증한다.

14. Node B Node ztunnel B & Shared Waypoint Proxy B
    15. Node ztunnel B가 HBONE mTLS 암호화를 해제하고 워크로드 신원을 검증하며, 수신 측 L7 정책이 구성된 경우 Shared Waypoint Proxy B에서 L7 필터링을 추가로 수행한다.

15. Node B vethB1 ↔ vethB2 → Sidecarless Pod B App
    16. 최종 복호화·검증이 끝난 일반 TCP/HTTP 패킷이 vethB1 ↔ vethB2를 건너 사이드카가 없는 Pod B의 App Container B에 전달된다.

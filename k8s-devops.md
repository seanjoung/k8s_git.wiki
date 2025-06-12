쿠버네티스란? 컨테이너화된 애플리케이션의 배포, 스케일링, 관리를 자동화하는 오픈소스 플랫폼.

노드란? 쿠버네티스 클러스터를 구성하는 워커 머신.

Pod란? 쿠버네티스에서 배포되는 가장 작은 단위. 하나 이상의 컨테이너를 포함.

컨트롤 플레인이란? 클러스터를 제어하고 관리하는 마스터 노드의 구성 요소 집합.

워커 노드란? Pod을 실행하는 노드.

Deployment란? 애플리케이션의 원하는 상태를 선언적으로 정의하는 객체.

Service란? Pod 집합에 대한 안정적인 접근점을 제공하는 객체.

ReplicaSet이란? 지정된 수의 Pod replica를 유지하는 객체.

Namespace란? 클러스터 리소스를 논리적으로 분할하는 방법.

ConfigMap이란? 애플리케이션 설정을 저장하는 데 사용되는 객체.

Secret이란? 민감한 정보를 저장하는 데 사용되는 객체.

Ingress란? 외부에서 클러스터 내부 서비스로의 HTTP/HTTPS 라우팅을 관리하는 객체.

PersistentVolume이란? 클러스터에서 사용 가능한 스토리지.

PersistentVolumeClaim이란? 사용자가 PersistentVolume을 요청하는 방법.

StatefulSet이란? 상태 저장 애플리케이션을 관리하는 데 사용되는 객체.

네트워킹 (5개)

CNI란? 컨테이너 네트워킹을 위한 표준 인터페이스.
Service Mesh란? 마이크로서비스 간의 통신을 관리하는 전용 인프라 계층.
kube-proxy란? 각 노드에서 서비스를 위한 네트워크 규칙을 관리하는 구성 요소.
ClusterIP란? 클러스터 내부에서만 접근 가능한 서비스 유형.
LoadBalancer란? 클라우드 제공업체의 로드 밸런서를 사용하는 서비스 유형.
스토리지 (5개)

CSI란? 컨테이너 스토리지를 위한 표준 인터페이스.
PV란? PersistentVolume의 약자.
PVC란? PersistentVolumeClaim의 약자.
StorageClass란? PV의 프로비저닝을 관리하는 객체.
볼륨 스냅샷이란? 특정 시점의 볼륨 상태를 저장하는 기능.
Helm (5개)

Helm이란? 쿠버네티스 패키지 매니저.
Chart란? Helm 패키지.
Release란? 특정 구성으로 배포된 Chart의 인스턴스.
Helm Repository란? Chart를 저장하는 곳.
Tiller란? Helm 2의 서버 측 구성 요소. (Helm 3에서는 제거됨)
CI/CD (5개)

CI/CD란? 지속적 통합/지속적 배포.
Jenkins란? CI/CD 파이프라인을 구축하는 데 사용되는 도구.
Argo CD란? GitOps를 위한 선언적 GitOps 도구.
GitOps란? Git 저장소를 통해 쿠버네티스 클러스터의 상태를 관리하는 방식.
Pipeline란? CI/CD 워크플로우를 정의하는 단계의 순서.
보안 (5개)

RBAC란? 역할 기반 접근 제어.
Service Account란? Pod에서 쿠버네티스 API에 접근하기 위해 사용하는 계정.
Security Context란? Pod 또는 컨테이너의 보안 설정.
NetworkPolicy란? Pod 간의 네트워크 트래픽을 제어하는 객체.
Pod Security Policy란? Pod에 적용되는 보안 프로필.
기타 도구 (5개)

kubectl이란? 쿠버네티스 명령줄 도구.
Prometheus란? 쿠버네티스 모니터링 시스템.
Grafana란? 메트릭 시각화 도구.
Elasticsearch/Kibana란? 로그 분석 및 시각화 도구.
Fluentd란? 로그 수집 및 전달 도구.
문제 해결 (5개)

CrashLoopBackOff란? 컨테이너가 계속해서 재시작되는 상태.
ImagePullBackOff란? 컨테이너 이미지를 가져올 수 없는 상태.
OOMKilled란? 컨테이너가 메모리 부족으로 종료된 상태.
kubectl describe 명령어는 무엇을 하는가? 리소스에 대한 자세한 정보를 표시.
kubectl logs 명령어는 무엇을 하는가? 컨테이너의 로그를 표시
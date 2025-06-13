Welcome to the k8s_git wiki!
쿠버네티스 관련 기술 질문 50개와 답변을 외우기 쉽게 간략하게 정리했습니다. 각 질문에 대해 더 자세한 내용이 필요하시면 추가 질문을 해주세요.

주요 개념 (15개)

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
kubectl logs 명령어는 무엇을 하는가? 컨테이너의 로그를 표시.


1. 쿠버네티스 아키텍처:

쿠버네티스는 크게 컨트롤 플레인(Control Plane)과 워커 노드(Worker Node)로 구성됩니다.

컨트롤 플레인: 클러스터의 두뇌 역할을 하며, API 서버, 스케줄러, 컨트롤러 매니저, etcd 등의 핵심 구성 요소를 포함합니다.
워커 노드: Pod이 실행되는 곳으로, kubelet, kube-proxy, 컨테이너 런타임 등을 포함합니다.
2. 클러스터 설계 및 구축:

온프레미스:

kubeadm: 쿠버네티스 클러스터를 구축하는 가장 일반적인 도구입니다. kubeadm init 명령어로 마스터 노드를 초기화하고, kubeadm join 명령어로 워커 노드를 클러스터에 추가합니다.
kubespray: Ansible을 기반으로 쿠버네티스 클러스터를 자동화된 방식으로 배포하는 도구입니다. 복잡한 설정을 자동화하여 구축 시간을 단축할 수 있습니다.
kops: AWS, GCP, Azure 등의 클라우드 환경뿐만 아니라 온프레미스 환경에서도 쿠버네티스 클러스터를 구축하고 관리하는 도구입니다.
클라우드 (AWS EKS 예시):

AWS 콘솔 또는 AWS CLI를 사용하여 EKS 클러스터를 생성합니다. aws eks create-cluster 명령어를 사용하여 클러스터를 생성하고, 원하는 노드 그룹을 추가합니다. aws eks update-kubeconfig 명령어를 사용하여 클러스터에 접속하기 위한 kubeconfig 파일을 설정합니다.
3. 클러스터 운영:

노드/Pod 상태 모니터링:
kubectl get nodes, kubectl describe node <노드 이름>, kubectl top node <노드 이름>
kubectl get pods, kubectl describe pod <Pod 이름>, kubectl logs <Pod 이름>, kubectl top pod <Pod 이름>
Prometheus & Grafana: 메트릭 수집 및 시각화 도구를 활용하여 클러스터 및 애플리케이션의 상태를 모니터링합니다.
CNI:
Calico, Weave, Flannel: 다양한 CNI 플러그인을 선택하여 Pod 간 네트워킹을 구성합니다. kubectl apply -f <cni-plugin.yaml>과 같이 CNI 플러그인 설정 파일을 적용합니다.
CSI:
클라우드 제공업체의 스토리지 플러그인 또는 NFS, Ceph 등의 스토리지 플러그인을 사용하여 Persistent Volume을 생성하고 관리합니다. StorageClass를 정의하여 스토리지 프로비저닝을 자동화합니다.
Ingress:
Ingress Controller (Nginx, Traefik, Istio): Ingress Controller를 설치하고 Ingress 리소스를 생성하여 외부 트래픽을 서비스로 라우팅합니다.
Helm Chart:
helm install, helm upgrade, helm rollback, helm uninstall 명령어를 사용하여 애플리케이션을 배포하고 관리합니다. Chart Repository를 활용하여 공개된 Chart를 사용하거나 직접 Chart를 개발할 수 있습니다.
RBAC:
Role, ClusterRole, RoleBinding, ClusterRoleBinding 객체를 사용하여 사용자 및 서비스 계정에 권한을 부여합니다. kubectl create role, kubectl create rolebinding 등의 명령어를 사용합니다.
인증:
다양한 인증 방법(OAuth, Token, X.509)을 지원합니다. 클러스터 설정 시 적절한 인증 방식을 구성해야 합니다.
네임스페이스 기반 격리:
kubectl create namespace, kubectl get namespaces, kubectl delete namespace 명령어를 사용하여 네임스페이스를 관리합니다. 리소스 할당량(ResourceQuota)을 설정하여 네임스페이스별 리소스 사용량을 제한할 수 있습니다.
CI/CD:
Jenkins, Argo CD, GitOps: Git 저장소를 중심으로 CI/CD 파이프라인을 구축하고, 애플리케이션의 배포 및 롤백을 자동화합니다. Jenkins는 파이프라인 실행을 담당하고, Argo CD는 GitOps 원칙에 따라 쿠버네티스 클러스터의 상태를 관리합니다.
클러스터 성능 이슈:
모니터링 및 로깅: Prometheus, Grafana, Elasticsearch, Kibana 등을 사용하여 성능 문제를 모니터링하고 분석합니다.
리소스 할당: Pod 및 노드의 리소스 사용량을 모니터링하고, 필요에 따라 리소스 요청 및 제한을 조정합니다.
수평적 확장: Deployment의 replica 개수를 늘려 애플리케이션의 용량을 확장합니다.
Terraform, Ansible:
Terraform: 쿠버네티스 클러스터 자체를 포함한 인프라를 코드로 정의하고 관리합니다. AWS, GCP, Azure 등 다양한 클라우드 제공업체를 지원합니다.
Ansible: 서버 구성 관리 및 애플리케이션 배포를 자동화합니다. 쿠버네티스 클러스터 내부의 애플리케이션 배포 및 설정 관리에 사용할 수 있습니다.
4. 구축 및 운영 예시:

온프레미스 (kubeadm): kubeadm init, kubeadm join 명령어를 사용하여 마스터 노드와 워커 노드를 설정하고, CNI 플러그인을 설치합니다. kubectl을 사용하여 Pod, Deployment, Service 등을 생성하고 관리합니다.
클라우드 (AWS EKS): aws eks create-cluster 명령어를 사용하여 클러스터를 생성하고, 노드 그룹을 추가합니다. kubectl 명령어를 사용하여 Pod, Deployment, Service 등을 생성하고 관리합니다. AWS 콘솔 또는 CLI를 사용하여 클러스터를 모니터링하고 관리합니다.
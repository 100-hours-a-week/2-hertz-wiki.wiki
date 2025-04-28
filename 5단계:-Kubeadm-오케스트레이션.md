# Kubeadm 오케스트레이션 도입 배경 및 설계 설명서

## 1. 도입 배경 및 필요성

현재 우리의 서비스는 기능 테스트가 잦고 특정 시점에 트래픽이 몰리는 구조로, **Docker + ASG** 기반 배포 방식은 **확장성과 안정성에 한계**가 있습니다.
특히 Blue-Green 배포는 설정이 무겁고 **운영 복잡성**이 커져 반복적인 테스트와 빠른 롤백에 불리합니다. 
또한 테스트를 위한 **유휴 자원**의 **비용**도 부담스러운 상황입니다.

Kubeadm 기반 오케스트레이션 도입은 Pod 단위 확장, Rolling Update, 네임스페이스 격리를 통해 효율적이고 안정적인 배포 환경을 제공합니다.
지금은 인프라 구조를 가볍고 유연하게 만들어, 개발과 운영의 민첩성을 높여야 할 시정입니다.


### 1.1 현재 서비스 인프라 현황

현재 당사의 서비스는 Docker 컨테이너 기반으로 운영되며, AWS Auto Scaling Group(ASG)과 로드 밸런서를 활용한 Blue-Green 배포 방식을 사용하고 있습니다. 서비스 구성 요소는 다음과 같습니다:

- **프론트엔드**: React 기반 SPA 애플리케이션
- **백엔드**: Spring Boot 기반 API 서버 + 웹 소켓 서버
- **AI 서비스**: FastAPI 기반 AI model 서버
- **DB**: Mysql , Redis (단일 인스턴스)
- **Kafka**: zookeeper , kafka broker * 3 (단일 인스턴스)
- **배포 방식**: Docker 컨테이너 + ASG + 로드 밸런서 기반 Blue-Green 배포

이 구성은 초기 서비스 운영에 적합했지만, 서비스 확장에 따라 아래와 같은 한계가 발생하고 있습니다:

### 1.2 기존 인프라의 주요 한계점

#### 1.2.1 테스트 서버 리소스 낭비 및 복잡도 증가

- 수동 절차 증가로 자동화 한계 (한 번에 여러 개의 인스턴스를 올렸다가 내려야 함)
- 유휴 상태에서도 발생하는 비용
- 환경 구성/유지의 복잡성
- 동시 테스트 불가 (PR을 분기별로 병렬 테스트 하기 어려움)

#### 1.2.2 Blue-Green 배포 설정의 복잡성 증가

- Docker + ASG에서는 이를 위해 **2개의 Auto Scaling Group, 2개의 Launch Template, 2개의 ELB Target Group**이 필요
- Blue-Green 구조는 Docker + ASG 환경에서는 **서비스가 아닌 인프라 단위**로 전환이 이뤄지기 때문에 **구성이 매우 무겁고 수동 요소가 많다.**

#### 1.2.3 확장성 제약

- ASG 기반 VM 단위 스케일링으로 리소스 낭비
- 서비스별 독립적 확장이 어려움
- 트래픽 변화에 따른 자원 할당의 유연성 부족

#### 1.2.4 서비스 안정성 한계

- 컨테이너 장애 시 자동 복구 체계 부족
- 단순 헬스체크만으로 상세 진단 어려움
- 부분 장애 시 전체 VM에 영향 가능성

### 1.3 Kubeadm 도입 필요성 및 기대 효과

#### 1.3.1 확장성 향상

- Pod 단위 스케일링으로 자원 효율성 증가
- 서비스별 독립 확장 가능
- 리소스 요청/제한 설정으로 세밀한 자원 제어 가능

#### 1.3.2  고가용성 및 안정성 강화

- 장애 발생 시 자동 복구 지원
- Rolling Update 통한 무중단 배포
- liveness/readiness probe로 정교한 상태 진단 가능

#### 1.3.5 개발/운영 생산성 향상

- 장애 발생 시 이벤트, 로그, 상태 추적이 용이하여 빠른 원인 분석 가능
- kubeadm 기반 운영 경험은 GKE, EKS 등에도 그대로 적용 가능
- 테스트 시 네임스페이스 분리와 자원 격리를 통해 안전한 병렬 테스트 가능

#### 1.3.4 기존 배포 전략(Blue-Green)에서 Rolling Update로의 전환 필요성

- Docker 환경에서는 Rolling Update를 구현하기 위해 인스턴스의 중지, 재시작, 트래픽 전환 등을 **직접 스크립트로 제어해야 하며**, 이 과정에서 구현 복잡도가 높아지고 **인적 실수의 가능성**이 커짐
- 반면, Kubernetes는 **Rolling Update 기능을 기본으로 내장**하고 있어, 배포 시 자동으로 **트래픽 분산**, **헬스체크 기반 전환**, **오류 발생 시 자동 롤백** 등이 가능함
- 오히려 Blue-Green 배포를 Kubernetes에서 구현하려면, **별도의 Deployment/Service 구성**, 라벨 관리, 리소스 이중화 등 **추가적인 설정과 리소스 비용이 발생**
- 따라서, Kubernetes 환경에서는 **기본 제공되는 Rolling Update 방식이 더 효율적이고 실용적이며**,
    
    유지보수 및 확장 측면에서도 유리함
    

## 2. 제약 사항 및 대응 방안

### 2.1 스토리지 볼륨 제한

- EKS와 달리 EBS CSI 드라이버를 수동으로 설치/구성 필요
- PersistentVolume 동적 프로비저닝을 위한 StorageClass 직접 설정
- 멀티 AZ 환경에서 볼륨 공유가 제한적 (EBS는 단일 AZ에서만 사용 가능)
    - 단일 AZ 환경에서 운영하기로 결정
- EBS는 단일 노드에서만 접근이 가능
    - nodeSelector를 통해서 DB 파드는 특정 노드에서만 운용되게 설정

### 2.2  구축  및 운영 복잡도

- 각종 부가 서비스 , kubeadm 구축등을 직접 설치/운영 필요
    - Ingress-NGINX, EBS CSI, Calico 등을 Helm Chart로 관리
- 새 워커 노드에 대한 join 수동 실행
    - kubeadm token create --print-join-command 명령을 스크립트화
    - EC2 UserData를 활용해 부팅 시 자동으로 join 실행되도록 설정

### 2.3 노드 자동 조정 없음

- 노드 그룹 수동 관리
- Cluster Autoscaler 수동 설정 필요
- 부하 대응 어려움 (트래픽 급증 시 즉각적인 노드 확장 어려움)
    - 이후 EKS 전환 고려

## 3. 결론 및 제안

Kubeadm 기반 Kubernetes 오케스트레이션 도입은 서비스 확장성과 안정성 요구를 충족하는 현실적 대안입니다. 운영 자동화, 세밀한 리소스 제어, 무중단 배포, 가용성 향상이라는 이점은 단기적 부담을 상쇄할 수 있는 중장기적 가치로 작용합니다.

따라서 본 계획에 따라 Kubernetes 클러스터 전환을 진행하고, 마이그레이션을 단계적으로 수행함으로써 리스크를 줄이고 클라우드 네이티브 환경으로의 전환을 성공적으로 달성할 것을 제안합니다.

---

# **오케스트레이션 설계 설명**

## 1. 아키텍처

![k8s - 아키텍처](https://github.com/user-attachments/assets/28ae1051-8801-416f-bc5c-978dd9c535d6)

<br>

## 2. 클러스터 토폴로지

### 2.1 기본 구성

- **Master Node**: 1대 (2 vCPU, 8GB RAM)
- **Worker Node**: 초기 3대 (4 vCPU, 8GB RAM, 필요 시 수평 확장)

| **노드 종류** | **수량** | **역할** | **산정 근거** |
| --- | --- | --- | --- |
| Master Node | 1대 | 제어 플레인 (API 서버, 스케줄러 등) | 초기에는 단일 마스터로 운영 비용 최소화. 운영 안정성 확보 후 고가용성 구조(3대) 전환 고려 |
| Worker Node | 3대 | 서비스 파드 실행 | nginx ingress contoller, ArgoCD를 운용하는 infra 노드와 백엔드, 프론트엔드, WebSocket 서버 등 서비스 관련 리소스를 운용하는 노드를 고려 |

### 2.2 서비스 구성

| **서비스명** | **Deployment 이름** | **초기 Replica 수** | **산정 근거** | **CPU 요청/제한** | **Memory 요청/제한** |
| --- | --- | --- | --- | --- | --- |
| 백엔드(Spring Boot) | backend-app | 2 | 평균 DAU 100명 기준, 안정적 API 응답 처리 | 요청: 500m / 제한: 1 | 요청: 512Mi / 제한: 1Gi |
| 프론트엔드(Next.js) | frontend-app | 1 | ALB를 통한 가용성 확보 및 사용자 증가 대비 | 요청: 300m / 제한: 500m | 요청: 200Mi / 제한: 500Mi |
| 웹소켓 서버([Socket.IO](http://socket.io/)) | websocket-app | 2 | Kafka Pub/Sub 기반 실시간 메시지 전달 분산 처리 | 요청: 300m / 제한: 500m | 요청: 256Mi / 제한: 512Mi |
| Kafka Zookeeper | zookeeper | 1 | 테스트 환경 기준, 단일 메타관리 노드 | 요청: 500m / 제한: 1 | 요청: 512Mi / 제한: 1Gi |
| Kafka Broker | kafka-broker | 3 | 파티션 분산 + 리더 전환 + 복제본 유지를 위한 최소 권장 수 | 요청: 1.0 / 제한: 2.0 | 요청: 2Gi / 제한: 2.5Gi |
| MySQL | mysql-db | 1 | 상태 유지 및 장애 시 재스케줄링을 위한 이중 구성 | 요청: 500m / 제한: 1 | 요청: 1Gi / 제한: 2Gi |
| Redis | redis-cache | 1 | 캐시/세션 전용, 복제 불필요한 단일 인스턴스 | 요청: 300m / 제한: 500m | 요청: 512Mi / 제한: 1Gi |

### 2.3 서비스 정보

| 구성 요소 | 컨테이너 이미지 | 포트 | 환경 변수 |
| --- | --- | --- | --- |
| 프론트엔드 (Next.js) | myregistry.io/frontend:latest | 3000 | NODE_ENV=productionPORT=3000 |
| 백엔드 (Spring Boot) |myregistry.io/backend:1.0.0 | 8080 | SPRING_PROFILES_ACTIVE=prodDB_HOST=mysql-service |
| WebSocket 서버 | myregistry.io/ws-server:latest | 5000 | REDIS_HOST=redis-serviceNODE_ENV=production |
| DB (MySQL) | myregistry.io/mysql:1.0.0 | 3306 | MYSQL_ROOT_PASSWORD=<Secret>MYSQL_DATABASE=app |
| Redis | redis:6.2 | 6379 | REDIS_APPENDONLY=yesREDIS_PASSWORD=<Secret> |
| Zookeeper | confluentinc/cp-zookeeper:7.5.0 | 2181 | ZOO_MY_ID=1ZOO_SERVERS=... |
| Kafka Broker 1 | confluentinc/cp-kafka:7.5.0 | 9092~3 | KAFKA_BROKER_ID=1KAFKA_ZOOKEEPER_CONNECT=zookeeper:2181 |

<br>

## 3. 운영

### 3.1 네임스페이스

- **운영 환경**과 **개발 환경, 서비스** 별로 분리
    - **{환경}-{서비스종류}** ex) prod-frontend
- 리소스 충돌 방지 및 독립된 배포 가능
- 모니터링 , 로깅, 오토스케일링 정책 분리

| **Namespace** | **용도** |
| --- | --- |
| prod-backend | 운영용 백엔드 서버 (Spring Boot API) |
| prod-frontend | 운영용 프론트엔드 서버 (Next.js) |
| prod-websocket | 운영용 웹소켓 서버 ([Socket.IO](http://socket.io/)) |
| prod-db | **MySQL + Redis** 클러스터 (DB/캐시 전용) |
| prod-kafka | Kafka 클러스터 (zookeeper + kafka broker) |
| dev | 개발/테스트용 통합 환경 |

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: prod-backend
---
apiVersion: v1
kind: Namespace
metadata:
  name: dev-backend
```

## 3.2 마이그레이션 전략

Kubernetes 전환에 따른 리스크를 최소화하기 위해, **점진적이고 단계적인 마이그레이션 전략**을 적용합니다.

마이그레이션 단계

1. **기본 인프라 구축**
    - kubeadm 기반 클러스터 설치
    - 마스터/워커 노드 구성, CNI(Network), StorageClass, Ingress 등 기본 환경 설정
2. **비핵심 서비스 이관**
    - ArgoCD, Ingress Controller 등 운영성 컴포넌트를 먼저 이전
    - 클러스터 안정성과 운영 체계를 선검증
3. **핵심 서비스 단계적 이전**
    - 데이터베이스 → 백엔드 → 프론트엔드 → 웹소켓 순으로 이관
    - 각 서비스는 Helm Chart로 템플릿화하여 Rolling Update 방식으로 안정 배포
4. **기존 환경 폐기 및 최적화**
    - 마이그레이션 완료 후 기존 VM 기반 인프라 순차 폐기
    - 클러스터 리소스 구조 최적화 및 비용 절감

## 3.3 CI/CD 배포

### 3.3.1. 배포 전략 – Rolling Update 기반 배포 :

**Rolling Update**방식을 사용해 기존 버전 Pod를 하나씩 교체하면서 새 버전을 배포합니다.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

### 3.3.2 롤백 전략 – GitOps 기반 자동 복구 (ArgoCD)

배포 중 새 버전 Pod가 **헬스체크 실패하거나**, **Deployment Progress Deadline**을 초과하면, ArgoCD가 클러스터 상태와 Git 상태를 비교하여 **자동 복구(Self-Heal)** 를 수행합니다. **수동 개입 없이** 마지막 정상 manifest 기준으로 복원됩니다.

### 3.3.3 CI/CD 흐름

```
[Developer PR 생성]
        ↓
[GitHub Actions CI 실행]
        ↓
Docker Build → Tagging → Push to ECR
        ↓
(Optional) Helm Chart 버전 업데이트
        ↓
[ArgoCD Sync 트리거]
        ↓
Helm Install/Upgrade
        ↓
Rolling Update로 점진적 Pod 교체
        ↓
(1) HealthCheck 통과 → 배포 완료
(2) HealthCheck 실패 → ArgoCD 자동 롤백 (Git 상태로 복구)
```

<br>

## 4. Kubeadm 운영 시나리오

**1. 초기 인프라 설정**

```diff
- Control Plane: 1대의 마스터 노드 (수동 관리)
- Worker Nodes: 3대 (EC2 인스턴스 수동 관리)
- ECR: 애플리케이션 이미지 저장소
```

**2. 초기 배포 과정**

```bash
# 워커 노드 수동 생성
- EC2 콘솔 또는 CLI를 통해 워커 노드 3대 직접 생성
- 각 워커 노드에서 kubeadm join 명령어 수동 실행
- 노드가 클러스터에 등록 완료

# 애플리케이션 배포
- 이미지: main-backend-app:v1 (ECR)
- Deployment: replica=5
- 5개의 Pod가 3개 워커 노드에 분산 배포
```

**3. 운영 중 트래픽 증가 시나리오**

```
상황: 튜닝 뉴스로 트래픽 급증

과정:
1. HPA(Horizontal Pod Autoscaler)가 CPU 사용률 증가 감지
2. Pod 수가 5 → 15로 증가 시도
3. 기존 워커 노드 리소스 한계 초과
4. Pending 상태인 Pod 발생 (스케줄링 불가 상태)
5. 운영자가 수동으로 워커 노드를 추가 생성
   - EC2 인스턴스 추가 생성
   - kubeadm join 명령어 수동 실행
   - 클러스터에 새 노드 등록
6. Pending Pod들이 새 워커 노드에 스케줄링
```

**4. 애플리케이션 업데이트 시나리오**

```bash
상황: main-backend-app v1.0 → v1.1 업데이트

과정:
1. 새 이미지 빌드 및 ECR 푸시
   docker build -t main-backend-app:v1.1 .
   docker push <ECR>/main-backend-app:v1.1

2. 롤링 업데이트 시작
   kubectl set image deployment/main-backend-app main-backend-app=<ECR>/main-backend-app:v1.1

3. 롤링 업데이트 진행
   - 새 Pod 생성 (v1.1)
   - 기존 Pod 종료 (v1.0)
   - readinessProbe 헬스체크 통과 후 다음 Pod 교체
4. 인프라 (노드 수) 변경은 없음
```

**5. 장애 복구 시나리오**

```
상황: 워커 노드 1대 하드웨어 장애

과정:
1. 운영자가 노드 장애 인지 (kubelet NotReady, EC2 인스턴스 상태 확인)
2. 장애 노드를 수동으로 삭제
   - kubectl delete node <노드명>
   - EC2 콘솔에서 인스턴스 종료
3. 운영자가 수동으로 새 워커 노드 생성
   - 새 인스턴스 생성 → kubeadm join 실행
4. 클러스터에 새 노드 등록
5. 장애 노드에 있던 Pod들은 다른 정상 노드로 자동 재스케줄링
```

**6. 야간 트래픽 감소 시나리오**

```bash
상황: 새벽 시간 트래픽 감소

과정:
1. HPA가 낮은 CPU 사용률 감지
2. Pod 수 감소 (15 → 5)
3. 기존 워커 노드 리소스 여유 발생
4. (자동으로 노드 수 축소되지 않음) 
5. 운영자가 필요 시 과잉 노드를 수동으로 정리
   - 특정 워커 노드 drain (kubectl drain <노드명> --ignore-daemonsets)
   - Pod를 다른 노드로 이동 후 노드 삭제
   - EC2 콘솔에서 인스턴스 종료
```
<br>

<details>
<summary> 클러스터 설정 명세 </summary>
<div markdown="1">



## 클러스터 설정 명세

## 1. kubeadm 구축

### 1.1 kubeadm 설치 및 설정

```bash
#스왑 비활성화 (필수)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

#Docker 설치
sudo apt-get update && sudo apt-get install -y docker.io
sudo systemctl enable docker && sudo systemctl start docker

#Kubernetes 패키지 설치
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s <https://packages.cloud.google.com/apt/doc/apt-key.gpg> | sudo apt-key add -

cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb <https://apt.kubernetes.io/> kubernetes-xenial main
EOF

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

```

### 1.2 마스터 노드 초기화

```bash
sudo kubeadm init \\
  --apiserver-advertise-address=192.168.1.10 \\
  --pod-network-cidr=192.168.0.0/16 \\
  --service-cidr=10.96.0.0/12 \\
  --control-plane-endpoint=k8s-master.local:6443 \\
  --upload-certs

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

```

### 1.3 워커 노드 조인

```bash
kubeadm join k8s-master.local:6443 \\
  --token <generated-token> \\
  --discovery-token-ca-cert-hash sha256:<generated-hash>

```

## 2. 네트워크 구성

- **CNI**: Calico (네트워크 정책, BGP 라우팅 지원)
- **Service CIDR**: 10.96.0.0/12
- **Pod CIDR**: 192.168.0.0/16
- **LoadBalancer**: 클라우드 LB 연동
- **Ingress : path 기반**

### 2.1 CNI 플러그인 설치(**Calico**)

```bash
kubectl apply -f <https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml>

```

### 2.2 로드 밸런서

```bash
[사용자 브라우저]
        │
        ▼
[ALB (HTTPS:443)]
        │
        ▼
[Ingress Controller (nginx)]
        │
 ┌───────────────┬───────────────┬
 │               │               │
 ▼               ▼               ▼
[frontend-svc] [backend-svc] [websocket-svc]
    │              │               │
 ▼              ▼               ▼
Pod A         Pod B          Pod C

```

### 2.3 Ingress

```yaml
[User (HTTPS)] ──▶ [ALB (443)] ──▶ [Ingress]
                                      ├── /    → frontend-service → Pod:3000
                                      ├── /api → backend-service → Pod:8080
                                      └── /ws  → websocket-service → Pod:5000

 #Ingress 예
 spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
          - path: /ws
            pathType: Prefix
            backend:
              service:
                name: websocket-service
                port:
                  number: 80

```

## 3 배포 구성 (rolling update)

### 3.1 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-app           # 이 Deployment의 이름
  namespace : prod-backend
spec:
  replicas: 3                # 초기 파드(Pod) 수, HPA와 함께 쓰면 동적으로 변경 가능
  strategy:
    type: RollingUpdate      # 롤링 업데이트 방식으로 무중단 배포
    rollingUpdate:
      maxSurge: 1            # 새로 생성 가능한 파드의 최대 수 (초과 허용량)
      maxUnavailable: 1      # 동시에 중단될 수 있는 기존 파드 수 (서비스 가용성 보장)
  selector:
    matchLabels:
      app: backend           # 이 Deployment가 관리할 파드를 선택하기 위한 레이블
  template:
    metadata:
      labels:
        app: backend         # Pod의 레이블 (selector와 일치해야 함)
    spec:
      containers:
        - name: backend
          image: myregistry.io/backend:1.0.0    # 컨테이너 이미지 (고정된 태그 사용 권장)
          ports:
            - containerPort: 8080               # 컨테이너 내부에서 열릴 포트 (Spring Boot 기본 포트)
          env:
            - name: SPRING_PROFILES_ACTIVE      # Spring의 프로파일 설정
              value: "prod"                     # 운영 환경에 맞는 프로파일 적용
            - name: DB_HOST                     # DB 주소를 환경 변수로 주입 (ConfigMap이나 Secret으로 대체 가능)
              value: "mysql-service"
          resources:
            requests:                           # 최소한으로 보장되는 리소스
              cpu: "500m"                       # 0.5 vCPU
              memory: "512Mi"                   # 512MB 메모리
            limits:                             # 최대 사용할 수 있는 리소스 상한
              cpu: "1"                          # 1 vCPU
              memory: "1Gi"                     # 1GB 메모리

```

### 3.2 Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - port: 80  # Ingress에서 사용하는 포트
      targetPort: 8080 # 컨테이너 내부 포트
  type: ClusterIP # ALB에서 target-type: ip 설정 시 이 타입 사용

```

### 3.3 HPA

```yaml
apiVersion: autoscaling/v2          # HPA의 최신 API 버전 (v2: 복수 조건 지원 가능)
kind: HorizontalPodAutoscaler       # 리소스 타입: HPA (수평 Pod 오토스케일링)
metadata:
  name: backend-hpa                 # HPA의 이름
spec:
  scaleTargetRef:                   # 어떤 리소스를 기준으로 스케일링할지 지정
    apiVersion: apps/v1             # 대상 리소스의 API 버전
    kind: Deployment                # 대상 리소스의 타입 (Deployment, StatefulSet 등)
    name: backend-app               # 대상 리소스의 이름 (여기선 backend-app Deployment)
  minReplicas: 2                    # 최소 유지할 파드 개수
  maxReplicas: 6                    # 최대 생성 가능한 파드 개수 (스케일 아웃 한계)
  metrics:
    - type: Resource                # 리소스 기반으로 스케일링할 것임 (CPU or Memory)
      resource:
        name: cpu                   # CPU 사용량 기준
        target:
          type: Utilization         # 사용률(%)을 기준으로 계산
          averageUtilization: 60   # 평균 CPU 사용률이 60%를 넘으면 스케일 아웃

```

</div>
</details>
# 📚 목차

- [📄 Kubeadm 오케스트레이션 도입 배경 및 설계 설명서](#-kubeadm-오케스트레이션-도입-배경-및-설계-설명서)
  - [1. 도입 배경 및 목적](#1-도입-배경-및-목적)
  - [2. 마이그레이션 시 제약 사항 및 대응 방안](#2-마이그레이션-시-제약-사항-및-대응-방안)
  - [3. 결론](#3-결론)

- [📄 오케스트레이션 설계 명세](#-오케스트레이션-설계-명세)
  - [1. 아키텍처](#1-아키텍처)
  - [2. 클러스터 토폴로지](#2-클러스터-토폴로지)
  - [3. 운영](#3-운영)
  - [4. Kubeadm 운영 시나리오](#4-kubeadm-운영-시나리오)

- [📄 클러스터 설정 명세](#-클러스터-설정-명세)
  - [1. kubeadm 구축](#1-kubeadm-구축)
  - [2. 네트워크 구성](#2-네트워크-구성)
  - [3. 배포 구성 (rolling update)](#3-배포-구성-rolling-update)

- [📄 AWS 최종 비용 산정](#-aws-최종-비용-산정)
  - [1. 비용 산정 기준](#1-비용-산정-기준)
  - [2. 세부 예상 비용](#2-세부-예상-비용)
  - [3. 리소스 설명](#3-리소스-설명)
  - [4. 총 월 예상 비용](#4-총-월-예상-비용)

- [📄 GCP 최종 비용 산정](#-gcp-최종-비용-산정)
  - [1. 비용 산정 기준](#1-비용-산정-기준-1)
  - [2. 세부 예상 비용](#2-세부-예상-비용-1)
  - [3. 리소스 설명](#3-리소스-설명-1)
  - [4. 총 월 예상 비용](#4-총-월-예상-비용-1)

---

# 📄 Kubeadm 오케스트레이션 도입 배경 및 설계 설명서

## 1. 도입 배경 및 목적

우리 서비스는 실시간 채팅, 뉴스 피드, 매칭 알림 등 **높은 실시간성과 빠른 장애 복구**가 요구되는 구조를 가지고 있습니다.

현재 Docker 기반 인프라를 운영하고 있으나, **확장성과 복구 속도**, **운영 자동화** 측면에서 한계를 느끼고 있습니다.
따라서 **Kubernetes 기반 오케스트레이션 환경**으로의 전환을 추진합니다.

### 1.1 현재 서비스 인프라 현황

현재 우리 서비스는 Docker 컨테이너 기반으로 운영되며, AWS Auto Scaling Group(ASG)과 로드 밸런서를 활용한 Blue-Green 배포 방식을 사용하고 있습니다. 서비스 구성 요소는 다음과 같습니다.

- **프론트엔드**: Next.js 기반 PWA 애플리케이션
- **백엔드**: Spring Boot 기반 API 서버 + 웹 소켓 서버
- **AI 서비스**: FastAPI 기반 AI model 서버
- **DB**: Mysql , Redis (단일 인스턴스)
- **메세지 브로커**: Kafka(zookeeper , kafka broker * 3) (단일 인스턴스)
- **배포 구조**: Docker 컨테이너 + ASG + 로드 밸런서 기반 Blue-Green 배포

이 구성은 초기 서비스 운영에 적합했지만, 지속적인 업데이트 및 서비스 확장에 따라 아래와 같은 한계가 발생하고 있습니다.

### 1.2 기존 인프라의 주요 한계점

#### 1.2.1 테스트 서버 리소스 낭비 및 복잡도 증가
   
- 기존 Docker 기반 배포에서는 테스트용 서버를 운영하기 위해 별도의 인스턴스를 중지·실행해야 됨
- 인스턴스 단위의 OS, Docker 설치 등 기본 리소스 낭비 발생
- PR 병렬 테스트 환경 구축이 어려움 (한 번에 하나만 테스트 가능)

#### 1.2.2 서비스 디스커버리 한계

- 외부 트래픽은 ALB로 라우팅되지만, 내부 서비스 간 통신(IP 주소 직접 지정)은 비효율적이고 위험
- 컨테이너 재기동, 인스턴스 교체 시 IP 변경으로 인한 연결 오류 발생

#### 1.2.3 서비스 안정성 한계
- 컨테이너 장애 발생 시, 현재 구조에서는 수동 재시작 또는 인스턴스 교체가 필요함
- 단순 헬스체크만으로는 애플리케이션 내부 오류(예: DB 연결 끊김, 메모리 누수 등) 를 감지하기 어려움
- 컨테이너 일부 장애가 발생해도, 인스턴스 단위 운영 구조 특성상 전체 VM 인스턴스에 영향을 미칠 위험 존재
- 빠른 복구 및 부분 장애 격리가 어려워, 서비스 전체 가용성에 부정적 영향을 줄 수 있음

### 1.3 Kubeadm 도입 필요성 및 기대 효과

#### 1.3.1 확장성 향상 및 리소스 최적화

- 서비스별 독립 확장 가능 (Horizontal Pod Autoscaling)
- 네임스페이스 단위 분리로 병렬 테스트 및 자원 격리 가능
- Pod 단위 자원 스케줄링으로 리소스 낭비 최소화
- 리소스 요청/제한(Resource Requests/Limits) 설정을 통한 자원 제어 가능

#### 1.3.2 고가용성 및 장애 복구 자동화

- 컨테이너 단위로 장애를 감지하고 자동 복구(Self-healing)
- Pod 장애 시 전체 인스턴스 교체 없이 빠른 복구 가능
- 운영자가 개입하지 않아도 자동으로 정상 상태 유지

#### 1.3.3 서비스 디스커버리 강화

- Kubernetes Service 및 CoreDNS를 통한 네이티브 서비스 디스커버리 제공
- 컨테이너나 인스턴스 변경에도 내부 통신 주소 불변

#### 1.3.4 기존 배포 전략(Blue-Green)에서 Rolling Update로의 전환 필요성

- Docker 환경에서는 Rolling Update를 구현하기 위해 인스턴스의 중지, 재시작, 트래픽 전환 등을 **직접 스크립트로 제어해야 하며**, 이 과정에서 구현 복잡도가 높아지고 **인적 실수의 가능성**이 커짐
- 반면, Kubernetes는 **Rolling Update 기능을 기본으로 내장**하고 있어, 배포 시 자동으로 **트래픽 분산**, **헬스체크 기반 전환**, **오류 발생 시 자동 롤백** 등이 가능함
- 오히려 Blue-Green 배포를 Kubernetes에서 구현하려면, **별도의 Deployment/Service 구성**, 라벨 관리, 리소스 이중화 등 **추가적인 설정과 리소스 비용이 발생**
- 따라서, Kubernetes 환경에서는 **기본 제공되는 Rolling Update 방식이 더 효율적이고 실용적이며**, 유지보수 및 확장 측면에서도 유리함
<br>

## 2. 마이그레이션 시 제약 사항 및 대응 방안

### 2.1 스토리지 볼륨 제한

- **EBS CSI 드라이버 설치 필요**
    - Amazon EBS CSI 드라이버를 통한 수동 설치 및 구성으로 해결
- **StorageClass 직접 설정**
    - PersistentVolume 동적 프로비저닝을 위해 StorageClass를 별도로 생성 및 관리
- **멀티 AZ 환경에서 볼륨 공유 제한**
    - EBS는 AZ(가용 영역) 간 공유가 불가능하기 때문에, 단일 AZ 환경을 기본 운영 환경으로 설정
- **EBS 볼륨의 단일 노드 접근 제한**
	- EBS는 하나의 노드만 읽기/쓰기(RW) 권한을 가질 수 있음. 따라서 다음과 같이 DB 파드를 구성
        - Primary Pod 1개 (**읽기/쓰기 가능**)
        - Read Replica Pod 여러 개 (**읽기 전용**)

### 2.2  구축  및 운영 복잡도

- 각종 부가 서비스 , kubeadm 구축등을 직접 설치/운영 필요
    - Ingress-NGINX, EBS CSI, Calico 등을 Helm Chart로 관리
- 새 워커 노드에 대한 join 수동 실행
    - kubeadm token create --print-join-command 명령을 스크립트화
    - EC2 UserData를 활용해 부팅 시 자동으로 join 실행되도록 설정

### 2.3 노드 자동 조정 없음

- **노드 그룹을 수동으로 관리**해야 함
    (워크로드 증가 시 직접 인스턴스를 추가하거나 조정해야 함)
- **부하 대응 한계 존재**
    - 트래픽이 급격히 증가하여 현재 노드 리소스를 초과하는 경우, 수동으로 노드를 추가해야 하므로 대응 속도가 느려질 수 있음
    - Kubernetes에서는 기본적으로 노드 자동 확장이 활성화되어 있지 않아 Cluster Autoscaler를 설치하고 설정해야 됨
    - 하지만 **현재 트래픽 수준**에서는 급격한 부하가 예상되지 않아, 초기에는 Cluster Autoscaler를 적용하지 않기로 결정**
- **향후 대응 방안**
    - 서비스 성장 및 트래픽 패턴 변화에 따라
        **EKS(EKS Managed Node Group + Cluster Autoscaler)**로 전환하여 노드 자동 확장 기능을 도입할 계획
<br>

## 3. 결론

현재 Docker 기반 인프라는 서비스 초기에는 충분히 유효했지만, **실시간성, 확장성, 안정성, 운영 자동화**를 모두 만족시키기에는 한계에 도달했습니다.

Kubernetes(Kubeadm)를 도입함으로써 다음과 같은 목적을 실현시킬 수 있으며, 이를 통해 **서비스 품질**과 **운영 효율성**을 동시에 끌어올릴 수 있습니다.

- 서비스 단위 확장성 강화
- 장애 발생 시 신속한 복구
- 운영 리소스 최적화

kubeadm 기반 구축은 초기 설치 및 운영 복잡도가 존재하지만, 단기적으로는 구축 난이도를 감수하고, 장기적으로는 **안정성**, **유연성**, **비용 최적화**라는 더 큰 이점을 확보할 수 있습니다.

따라서 우리는 **Kubernetes 오케스트레이션 환경으로의 전환을 단계적으로 추진하고**, **추후 필요 시 EKS로의 전환까지 고려하는 전략**을 통해, 우리 서비스의 성장을 뒷받침하는 견고한 인프라를 완성하고자 합니다.

<br>

---

# 📄 오케스트레이션 설계 명세

## 1. 아키텍처

![k8s - 아키텍처](https://github.com/user-attachments/assets/6f5b79ef-c21f-4e01-8960-1bc7f05ee38d)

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
- 로깅, 오토스케일링 정책 분리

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

```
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

# 애플리케이션 배포 (예)
- 이미지: main-backend-app:v1 (ECR)
- Deployment: replica=2
- 2개의 Pod가 3개 워커 노드에 분산 배포
```

**3. 운영 중 트래픽 증가 시나리오**

```
상황: 튜닝 뉴스로 트래픽 급증

과정:
[워커 노드 한계 미만의 트래픽]
1. HPA(Horizontal Pod Autoscaler)가 CPU 사용률 증가 감지
2. Pod 수가 3 → 6로 증가

[워커 노드 한계 이상의 트래픽]
1. HPA(Horizontal Pod Autoscaler)가 CPU 사용률 증가 감지
2. Pod 수가 3 → 6로 증가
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
1. 개발자가 브랜치에 코드 PR
   - 새 기능 추가 및 수정 완료
   - Pull Request 승인 및 dev/main 브랜치 병합

2. GitHub Actions CI 파이프라인 자동 실행
   - 새 애플리케이션 빌드
     docker build -t main-backend-app:v1.1 .
   - ECR에 Docker 이미지 푸시
     docker push <ECR>/main-backend-app:v1.1

3. GitHub Actions가 배포 매니페스트 자동 업데이트
   - Kubernetes Deployment yaml 파일 내 image 태그를 v1.1로 변경
   - 변경된 매니페스트를 GitHub에 Push

4. ArgoCD CD 파이프라인 자동 실행
   - Git 레포지토리 상태 감지
   - 변경된 Deployment yaml을 기준으로 롤링 업데이트 시작

5. 롤링 업데이트 진행
   - 새 Pod (v1.1) 생성
   - readinessProbe 통과 후 트래픽 전환
   - 기존 Pod (v1.0) 종료

6. 롤백 대응
   - readinessProbe 실패 시 ArgoCD 자동 롤백(설정된 경우)
   - 또는 GitHub에서 Revert → ArgoCD Sync로 복구

7. 인프라 (노드 수) 변경 없음
   - 노드 스케일링 없이 Pod 단위 업데이트만 진행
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



## 📄 클러스터 설정 명세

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
<br>

---

# 📄 AWS 최종 비용 산정

## 1. 비용 산정 기준
- **일일 활성 사용자 (DAU)**: 약 **150명**
- **프론트엔드(Next.js) 평균 트래픽**: **500MB~1GB/일**
- **웹소켓(Socket.IO) 활성 연결 수**: 평균 **100명 동시 접속**
- **API 호출량**: 약 **10,000~20,000회/일**
- **Kafka 트래픽**: 소형 메시지 기준, **10GB/월 미만**
- **DB 트래픽(MySQL/Redis)**: 소형 트래픽, 캐시 중심 구조

## 2. 세부 예상 비용

| 그룹               | 리전                  | 서비스                          | 설명                       | 구성 요약                                              | 월별 비용 (USD) |
| :----------------- | :-------------------- | :---------------------------- | :----------------------- | :--------------------------------------------------- | :------------ |
| EBS-DB             | 서울(ap-northeast-2)   | Amazon Elastic Block Store (EBS) | DB용 EBS 볼륨               | 100GB gp3, IOPS 3000, Throughput 125MBps, 일일 스냅샷 | 16.37         |
| ECR-docker         | 서울(ap-northeast-2)   | Amazon Elastic Container Registry | Docker 이미지 저장소        | 저장 5GB, Pull 5GB/월                                   | 1.13          |
| ALB-public         | 서울(ap-northeast-2)   | Application Load Balancer        | 프론트엔드 트래픽 수용       | ALB 수 (1)                                            | 19.35         |
| EC2-master-node    | 서울(ap-northeast-2)   | Amazon EC2                       | K8s 마스터 노드 서버         | t3.large (2vCPU/8GB), 40GB EBS                         | 83.07         |
| EC2-worker-node    | 서울(ap-northeast-2)   | Amazon EC2                       | K8s 워커 노드 운영 서버       | t3.xlarge (4vCPU/16GB) 3대, 100% 가동                   | 455.52        |
| WAF                | 서울(ap-northeast-2)   | AWS Web Application Firewall     | 웹 공격 방어                 | 웹 ACL 1개, 규칙 5개, 그룹 1개                           | 16.6          |
| NAT GW             | 서울(ap-northeast-2)   | NAT Gateway                      | 워커노드 외부 통신 경로       | NAT Gateway 수 (1)                                    | 43.1          |


## 3. 리소스 설명

- **EBS-DB**: MySQL, Redis 데이터 저장용 고성능 EBS 볼륨
- **ECR-docker**: Docker 이미지 저장 및 Pull 용량
- **ALB-public**: Next.js 프론트엔드 트래픽 수용용 ALB
- **EC2-master-node**: Kubernetes 컨트롤 플레인 서버 (t3.large)
- **EC2-worker-node**: Kubernetes 워커 노드 (t3.xlarge 3대)
- **WAF**: 웹 공격 방어용 AWS WAF 적용
- **NAT GW**: Private Subnet 워커노드의 외부 트래픽 경로


## 4. 총 월 예상 비용

> **총 월 예상 비용: 약 635.14 USD**

(※ EBS 스냅샷 저장 비용, EKS 관리 비용 제외. 온디맨드 100% 가동 기준)

[👉 AWS Pricing Calculator 링크 보기](https://calculator.aws/#/estimate?id=2162e7aa551c061fb2e08d07d07f63a4cf674d17)


✅ **참고**
- 해당 구성은 "최소 필요 리소스" 기준입니다.
- 트래픽 급증, 워크로드 확장 시 Worker Node 추가 및 비용 증가 가능성이 있습니다.
- 향후 필요 시 **Cluster Autoscaler** 또는 **Managed Node Group(EKS)**로 확장 전환 계획.

<br>

---
# 📄 GCP 최종 비용 산정

## 1. 비용 산정 기준

- GCP 리소스는 모두 **서울 리전(asia-northeast3)** 에 배치합니다.
- GCE 인스턴스는 월 730시간을 기준으로 고려했습니다.
- GPU 서버는 월 90시간만 사용하여, 비용 최적화를 고려했습니다.

## 2. 세부 예상 비용

| 그룹               | 리전                   | 서비스          | 설명                             | 구성 요약                                  | 월별 비용 (USD) |
| :----------------- | :--------------------- | :------------- | :----------------------------- | :-------------------------------------- | :------------ |
| GCE-ai-embeded     | 서울(asia-northeast3)    | Compute Engine | AI 임베딩 서버 (CPU Only)          | e2-standard-4, 4vCPU, 16GB RAM, 50GB 디스크 | 132.01        |
| GPU-ai (NVIDIA L4) | 서울(asia-northeast3)    | Cloud GPU      | AI Inference용 GPU 서버 (90시간 사용) | g2-standard-4, 4vCPU, 16GB RAM, L4 GPU 0.1개 | 81.69         |
| GCE-ai-moderation  | 서울(asia-northeast3)    | Compute Engine | Moderation 서버 (채팅 클린봇 서버)     | e2-standard-2, 2vCPU, 8GB RAM, 10GB 디스크   | 64.05         |

## 3. 리소스 설명

- **GCE-ai-embeded**: 사용자 추천, 검색 임베딩 서비스용 CPU 서버
- **GPU-ai (NVIDIA L4)**: 대형 LLM 기반 인퍼런스 처리용 GPU 서버 (90시간/월 가동)
- **GCE-ai-moderation**: 채팅 Moderation(클린봇) 처리용 경량 AI 서버

## 4. 총 월 예상 비용

> **총 월 예상 비용: 약 277.76 USD**

(※ GCP 온디맨드 기준, 별도 할인 프로그램 적용 없음)

[👉 GCP Calculator 링크 보기](https://cloud.google.com/products/calculator/estimate-preview/CiQ5MjViZjEyOC01NjdhLTQzYjUtOGQ2My0wNmM3OTNjNmNkMWUQAQ==?hl=ko)


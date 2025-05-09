# 📚 목차

- [📄 Managed Kubernetes 도입 배경 및 설계 설명서](#-managed-kubernetes-도입-배경-및-설계-설명서)
  - [1. 도입 배경 및 목적](#1-도입-배경-및-목적)
  - [2. EKS 선택 이유 및 결론](#2-eks-선택-이유-및-결론)
  - [3. 추가 고려 사항: 모니터링 체계 구축](#3-추가-고려-사항-모니터링-체계-구축)

- [📄 Kubernetes 리소스 명세서](#-kubernetes-리소스-명세서)
  - [1. Kubernetes 아키텍처 다이어그램](#1-kubernetes-아키텍처-다이어그램)
  - [2. 리소스 상세](#2-리소스-상세)
  - [3. 매니페스트](#3-매니페스트)

- [📄 로깅 및 모니터링 시스템 구성](#-로깅-및-모니터링-시스템-구성)
  - [1. 시스템 구성](#1-시스템-구성)
  - [2. Prometheus 구성](#2-prometheus-구성)
  - [3. Grafana 구성](#3-grafana-구성)
  - [4. 운영 전략](#4-운영-전략)

- [📄 AWS 최종 비용 산정 (서울 리전 - EKS 기반)](#-aws-최종-비용-산정-서울-리전---eks-기반)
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

# 📄 Managed Kubernetes 도입 배경 및 설계 설명서

## 1. 도입 배경 및 목적

### 1.1 우리 서비스 특성과 Managed Kubernetes 전환 필요성

현재 우리 서비스는 **뉴스 배포 시점에 트래픽이 급증**하고, 이후에는 **채팅 중심으로 안정화**되는 패턴을 보입니다.
이에 따라 **오토스케일링을 통한 탄력적인 자원 운영**이 필수적입니다. 
또한, kubeadm 기반 수동 구축 환경에서는 **주기적인 업그레이드, 패치, 인증서 갱신** 등을 직접 관리해야 하며, 이는 운영 리스크를 초래할 수 있습니다.

이러한 한계를 극복하기 위해, 우리는 **Managed Kubernetes(EKS)** 기반 환경으로의 전환을 추진합니다.


- **오토스케일링 부재**: 급격한 트래픽 증가 시 노드를 자동으로 확장하는 기능이 기본 제공되지 않습니다.
- **운영 자동화 부족**: 업그레이드, 패치, 인증서 갱신 등을 직접 관리해야 해 운영 리스크가 존재합니다.
- **모니터링/관측성 한계**: 클러스터 전반 모니터링, 알림 체계 구성에 추가적인 관리 비용이 발생합니다.

### 1.2 기존 kubeadm 운영 환경의 한계

#### 1.2.1 오토스케일링 부재

- kubeadm 환경에서는 트래픽 급증 시 노드를 자동으로 확장할 수 없음
- 수동으로 노드를 추가해야 하며, 확장 대응이 늦어질 수 있어 서비스 안정성에 영향을 미침
- 트래픽이 적은 시간대에도 고사양 인스턴스를 고정으로 운영
- 트래픽 변동이 잦은 우리 서비스 특성상, 탄력적 자원 운영이 필요하지만 어려움
#### 1.2.2 운영 자동화 부족

- 마스터 노드의 업그레이드, 패치, 인증서 갱신을 모두 수작업으로 처리해야 됨
- 보안 업데이트, 버전 업그레이드 등 지속적인 유지보수 작업 필요
- 운영자의 실수 가능성이 존재하며, 클러스터 안정성 확보를 위해 지속적인 관리 부담이 따름
- 노드 장애 시 수동 복구 절차 필요

### 1.3 Managed Kubernetes 도입 기대효과
#### 1.3.1 오토스케일링 자동화

- 트래픽 급증 시 **Cluster Autoscaler** 기능을 통해 워커 노드가 자동으로 확장/축소
- 뉴스 배포 시점, 채팅 급증 상황에서도 수동 개입 없이 탄력적인 대응이 가능
#### 1.3.2 클러스터 운영 자동화

- Kubernetes 버전 업그레이드, 패치, 인증서 갱신 등을 AWS가 관리
- 운영팀이 직접 수작업으로 관리할 필요가 없어 **운영 리스크**가 대폭 감소
#### 1.3.3 장애 복구 속도 향상

- 노드 장애 발생 시, **Auto Healing** 기능을 통해 자동으로 새 인스턴스가 생성 및 연결
- 인프라 수준에서의 복구 시간 단축
#### 1.3.4 비용 및 인프라 최적화

- 트래픽 패턴에 맞춘 유연한 워커노드 운영으로 장기적으로 비용 절감 기대
- 추후 사용량 기반 과금 및 노드 최적화(스팟 인스턴스, EC2 Savings Plan 등) 적용이 쉬워짐
#### 1.3.5 보안 강화 및 관리 용이성

- IAM, VPC, 보안 그룹 등 AWS 인프라 보안 체계와 Kubernetes 리소스 접근 제어가 통합 관리됩니다.
- 인증/인가 관리(예: IRSA, OIDC 통합)도 용이해져, 서비스 안정성이 향상됩니다.

### 1.4 배포 전략 비교

| **항목** | **kubeadm** | **EKS** |
| --- | --- | --- |
| 컨트롤 플레인 관리 | 직접 (수동) | AWS 관리 (자동) |
| Rolling Update | Deployment/StatefulSet rollingUpdate 수동 튜닝 | 동일, 하지만 안정성 강화됨 |
| 장애 대응 | 마스터/etcd 다운 직접 복구 | 컨트롤 플레인은 AWS가 복구 |
| Pod 헬스체크 기반 자동화 | 제한적 | ALB/TargetGroup 헬스체크와 통합 가능 |

## 2. EKS 선택 이유 및 결론

EKS는 AWS에서 제공하는 Managed Kubernetes 서비스로, 기존 **kubeadm** 환경에서 사용하던 **Helm**, **ArgoCD** 기반 CI/CD 체계를 그대로 활용할 수 있습니다.
    ➔ 추가 마이그레이션 비용 없이, 기존 표준 Kubernetes 생태계를 **자연스럽게 확장**할 수 있습니다.
    
특히 **Tuning 서비스**는 뉴스 알림 시점에 **Burst성 트래픽**이 몰리는 구조를 가지는데, EKS는 **노드 오토스케일링과 자원 자동 확장**을 기본 제공하여, 이러한 **급격한 부하 변화에 민첩하게 대응**할 수 있습니다.
    
결과적으로, EKS는 **운영 안정성**, **비용 최적화**, **확장성 확보**라는 세 가지 관점 모두에서 우리 서비스에 최적화된 선택입니다.
따라서 우리는 **Managed Kubernetes** 서비스인 **EKS** 환경으로의 전환을 추진합니다.
<br>

## 3. 추가 고려 사항: 모니터링 체계 구축

기존 환경에서는 체계적인 모니터링 시스템이 부재하여, 장애 발생 시 신속한 감지 및 원인 분석에 어려움이 있었습니다.

특히, 리소스 사용량 추이, 애플리케이션 상태, 노드 헬스 체크 등에 대한 가시성이 부족해, 문제를 사전에 인지하거나 빠르게 대응하는 데 한계가 있었습니다. 이에 따라, 클러스터 및 서비스 전반에 대한 **상시 관측(Observability)** 체계를 구축하고,

**장애 조기 감지**, **리소스 최적화**, **운영 안정성 강화**를 목표로 모니터링 시스템을 도입하고자 합니다.

<br>

---
# 📄 Kubernetes 리소스 명세서
## 1. Kubernetes 아키텍처 다이어그램

![카카오테크 - Tuning 아키텍처-EKS (1)](https://github.com/user-attachments/assets/03eb6b58-225e-4e1d-b504-0f2a0444a8c4)


## 2. 리소스 상세

### 2.1 네임스페이스 구조

| **Namespace**  | **용도**                                      |
| -------------- | ------------------------------------------- |
| prod-backend   | 운영용 백엔드 서버 (Spring Boot API)                |
| prod-frontend  | 운영용 프론트엔드 서버 (Next.js)                      |
| prod-websocket | 운영용 웹소켓 서버 (Socket.IO) |
| prod-db        | **MySQL + Redis** 클러스터 (DB/캐시 전용)           |
| prod-kafka     | Kafka 클러스터 (zookeeper + kafka broker)       |
| monitoring     | 모니터링 및 로깅 (Prometheus, Grafana, Loki 등)     |
| dev            | 개발/테스트용 통합 환경                               |

### 2.2 리소스 특징

| **서비스명**                               | **Deployment 이름** | **초기 Replica 수** | **사용 이미지**                                                              | **CPU 요청/제한**       | **Memory 요청/제한**      |
| -------------------------------------- | ----------------- | ---------------- | ----------------------------------------------------------------------- | ------------------- | --------------------- |
| 백엔드(Spring Boot)                       | backend-app       | 2                | myregistry.io/backend:1.0.0      | 요청: 500m / 제한: 1    | 요청: 512Mi / 제한: 1Gi   |
| 프론트엔드(Next.js)                         | frontend-app      | 1                | myregistry.io/frontend:latest   | 요청: 300m / 제한: 500m | 요청: 200Mi / 제한: 500Mi |
| 웹소켓 서버(Socket.IO) | websocket-app     | 2                | myregistry.io/ws-server:latest | 요청: 300m / 제한: 500m | 요청: 256Mi / 제한: 512Mi |
| Kafka Zookeeper                        | zookeeper         | 1                | bitnami/zookeeper:latest                                                | 요청: 500m / 제한: 1    | 요청: 512Mi / 제한: 1Gi   |
| Kafka Broker                           | kafka-broker      | 3                | bitnami/kafka:latest                                                    | 요청: 1.0 / 제한: 2.0   | 요청: 2Gi / 제한: 2.5Gi   |
| MySQL                                  | mysql-db          | 1                | mysql:8.0                                                               | 요청: 500m / 제한: 1    | 요청: 1Gi / 제한: 2Gi     |
| Redis                                  | redis-cache       | 1                | redis:7.0-alpine                                                        | 요청: 300m / 제한: 500m | 요청: 512Mi / 제한: 1Gi   |
| Prometheus                             | prometheus        | 1                | prom/prometheus:latest                                                  | 요청: 500m / 제한: 1    | 요청: 512Mi / 제한: 1Gi   |
| Grafana                                | grafana           | 1                | grafana/grafana:latest                                                  | 요청: 300m / 제한: 500m | 요청: 256Mi / 제한: 512Mi |

### 2.3 리소스별 요약

| **리소스** | **네임스페이스** | **배포 유형** | **특징** |
| --- | --- | --- | --- |
| Backend (Spring Boot) | prod-backend | Deployment + HPA | API 서버 |
| Frontend (Next.js) | prod-frontend | Deployment + HPA | Next.js SSR |
| WebSocket ([Socket.IO](http://socket.io/)) | prod-websocket | Deployment + HPA | 채팅 실시간 처리 |
| Database (MySQL) | prod-db | StatefulSet + PVC | RDS 역할, 스토리지 필요 |
| Cache (Redis) | prod-db | StatefulSet + PVC | Pub/Sub 및 세션 캐시용 |
| Kafka (Zookeeper + Brokers) | prod-kafka | StatefulSet + PVC | 채팅 메세지 큐 처리 |
| Monitoring (Prometheus, Grafana) | monitoring | Deployment | Metrics 수집, 대시보드 제공 |

### 2.4 클러스터 특이사항
| 리소스 | 특이사항 | 이유 |
| --- | --- | --- |
| **MySQL (DB)** | Primary/Replica 구분 (Label 기반),  StatefulSet + PersistentVolumeClaim(PVC) 구성 | 읽기/쓰기를 분리하여 부하 분산 및 장애 복구가 용이, 데이터 상태 유지 및 장애 시 안정적인 복구를 위한 스테이트풀 운영 |
| **Kafka (Broker)** | 서로 다른 노드로 분산 (Pod Anti-Affinity) | 브로커 모두 한 노드에 몰리면 장애 시 전체 파티션 영향 |
| **WebSocket 서버** | (선택사항) Sticky Session 고려 시 Node Affinity 적용 | 특정 사용자가 항상 같은 서버로 연결되길 원할 경우 |
| **Prometheus / Grafana** | 특별한 스케줄링 제약 없음, 다만 **Resource Requests/Limit** 명확히 설정 | 모니터링 시스템 과부하 예방 |
| **ArgoCD / Ingress Controller** | 특별한 제약 없이 일반 워커 노드 배포 가능 | 가벼운 컴포넌트, 일반 워크로드 |

## 3. 매니페스트
본 프로젝트는 Helm Chart와 ArgoCD를 기반으로 Kubernetes 리소스를 선언적으로 관리하고 있습니다. 
Helm Chart를 통해 각 서비스별 구성 요소(Deployment, StatefulSet, HPA, Service, Ingress 등)를 템플릿화하고, 
ArgoCD를 통해 Git 기반 자동 배포 및 롤백 환경을 구성하였습니다.

<details>
<summary> 매니페스트 </summary>
<div markdown="1">

### 2.1 Backend
**deployment**

```yaml
2apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-app             # Deployment 이름
  namespace: prod-backend       # 배포할 네임스페이스 (운영용 백엔드 구역)
spec:
  replicas: 2                   # 초기 Pod 복제본 수 (수평 확장 가능)
  selector:
    matchLabels:
      app: backend              # 이 Deployment가 관리할 Pod를 선택하는 Label
  template:
    metadata:
      labels:
        app: backend            # 생성되는 Pod에 부여할 Label (Service 매칭에 사용)
    spec:
      containers:
      - name: backend           # 컨테이너 이름
        image: myregistry.io/backend:1.0.0  # 사용할 컨테이너 이미지
        ports:
        - containerPort: 8080   # 컨테이너가 노출하는 포트 (Spring Boot 기본 포트)
        resources:
          requests:
            cpu: "500m"          # 최소 보장 CPU (0.5 vCPU)
            memory: "512Mi"      # 최소 보장 메모리 (512MiB)
          limits:
            cpu: "1"             # 최대 허용 CPU (1 vCPU)
            memory: "1Gi"        # 최대 허용 메모리 (1GiB)
        envFrom:
        - configMapRef:
            name: backend-kafka-socket-config   # ConfigMap 연결
        - secretRef:
            name: backend-kafka-secret          # Secret 연결
```

**HPA**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
  namespace: prod-backend
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: backend-app        # 스케일링할 대상 Deployment 이름
  minReplicas: 2
  maxReplicas: 6
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70   # CPU 평균 사용률 60% 넘으면 스케일 아웃
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70   # 메모리 평균 사용률 70% 넘으면 추가 스케일링
```

### **ConfigMap**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
  namespace: prod-backend
data:
  SPRING_PROFILES_ACTIVE: "prod"
  DB_HOST: "mysql-db"
  REDIS_HOST: "redis-cache"
  
  KAFKA_BOOTSTRAP_SERVERS: "kafka1:9092,kafka2:9093,kafka3:9094"
  KAFKA_TOPIC_CHAT_GROUP: "chat-group"
  KAFKA_TOPIC_CHAT_PRIVATE: "chat-private"
  KAFKA_CONSUMER_GROUP_ID: "chat-server-group"

  SOCKETIO_SERVER_URL: "http://socketio-server:5000"
  SOCKETIO_NAMESPACE: "/chat"
  SOCKETIO_RECONNECT_INTERVAL: "5000"
```

**Secret**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secret
  namespace: prod-backend
type: Opaque
data:
  DB_PASSWORD: c29tZXN1cGVyc2VjcmV0MTIz # base64 인코딩 값
  REDIS_PASSWORD: cmVkaXNzLXNlY3JldDEyMw==
  KAFKA_USERNAME: bXl1c2Vy  # base64 인코딩 값 (echo -n 'myuser' | base64)
  KAFKA_PASSWORD: bXlwYXNz  # base64 인코딩 값 (echo -n 'mypass' | base64)
```

> DB/Redis 패스워드를 Kubernetes Secret으로 관리. Deployment에서 환경변수로 참조해서 사용.

<br>

### 2.2 helm-chart

**Deployment**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "your-chart.fullname" . }}
  # 생성될 Deployment 이름 (ex. myapp-primary, myapp-replica)
  namespace: {{ .Values.namespace }}
  # 배포할 네임스페이스
spec:
  replicas: {{ .Values.replicaCount }}
  # 생성할 Pod 복제본 수 (초기 Pod 수)
  selector:
    matchLabels:
      app: {{ include "your-chart.name" . }}
      # 어떤 Label을 가진 Pod를 이 Deployment가 관리할지 지정
  template:
    metadata:
      labels:
        app: {{ include "your-chart.name" . }}
        # 생성될 Pod에 부여할 Label
    spec:
      nodeSelector:
        {{- toYaml .Values.nodeSelector | nindent 8 }}
        # 특정 노드에만 스케줄링하도록 제한 (예: workload=db)
      tolerations:
        {{- toYaml .Values.tolerations | nindent 8 }}
        # Taint를 무시하고 특정 노드에 배치 허용
      containers:
      - name: {{ .Chart.Name }}
        # 컨테이너 이름 (Helm Chart 이름 사용)
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        # 사용할 컨테이너 이미지 및 태그
        ports:
        - containerPort: {{ .Values.containerPort }}
          # 컨테이너가 노출하는 포트
        envFrom:
        - configMapRef:
            name: {{ include "your-chart.fullname" . }}-config
            # ConfigMap로부터 환경변수 주입
        - secretRef:
            name: {{ include "your-chart.fullname" . }}-secret
            # Secret로부터 민감한 정보 주입
        volumeMounts:
        - name: app-data
          mountPath: {{ .Values.volumeMountPath }}
          # 컨테이너 내 데이터 저장 경로
      volumes: #PVC
      - name: app-data
        persistentVolumeClaim:
          claimName: {{ include "your-chart.fullname" . }}-pvc
          # 연결할 PersistentVolumeClaim 이름

```

**service**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "your-chart.fullname" . }}
  # 생성될 Service 이름 (ex. myapp-primary, myapp-replica)
  namespace: {{ .Values.namespace }}
  # 배포할 네임스페이스
spec:
  selector:
    app: {{ include "your-chart.name" . }}
    # 이 Service가 연결할 Pod를 선택하는 Label (Deployment와 일치해야 함)
  ports:
    - port: {{ .Values.service.port }}
      # Service가 외부(Cluster 내 다른 Pod 또는 외부 사용자)로 노출할 포트
      targetPort: {{ .Values.containerPort }}
      # 실제 Pod 내부 컨테이너가 듣고 있는 포트
      protocol: TCP
      # 통신 프로토콜 (MySQL, HTTP API, WebSocket 등 대부분 TCP 사용)
  type: {{ .Values.service.type | default "ClusterIP" }}
  # 서비스 유형 (기본값: ClusterIP)
  # - ClusterIP: 클러스터 내부 IP에서만 접근 가능 (내부 통신용)
  # - NodePort: 클러스터 외부에서 노드IP:노드포트 조합으로 접근 가능 (테스트용/임시용)
  # - LoadBalancer: 클라우드 환경에서 퍼블릭 로드밸런서를 자동 생성해 외부에 노출
  #    예시) AWS 환경이면 ELB 생성됨, GCP 환경이면 External LB 생성
  #
  #    [LoadBalancer 사용 예시 - AWS]
  #    type: LoadBalancer
  #    annotations:
  #      service.beta.kubernetes.io/aws-load-balancer-type: "nlb"   # NLB 생성
  #      service.beta.kubernetes.io/aws-load-balancer-scheme: "internet-facing"  # 퍼블릭 접근 허용
  #      service.beta.kubernetes.io/aws-load-balancer-internal: "false"  # 내부용이면 "true"로 설정
  #
  #    [LoadBalancer 사용 예시 - GCP]
  #    type: LoadBalancer
  #    annotations:
  #      cloud.google.com/load-balancer-type: "External"  # 외부 트래픽 허용

```

**HPA**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "your-chart.fullname" . }}-hpa
  # 예시: myapp-primary-hpa, myapp-replica-hpa
  namespace: {{ .Values.namespace }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "your-chart.fullname" . }}
    # 스케일링 대상이 되는 Deployment 이름 (주로 mysql-primary 또는 mysql-replica)
  minReplicas: {{ .Values.hpa.minReplicas }}
  # 최소 Pod 수 (예: 1개)
  maxReplicas: {{ .Values.hpa.maxReplicas }}
  # 최대 Pod 수 (예: 6개)
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.hpa.targetCPUUtilizationPercentage }}
          # CPU 평균 사용률 기준 스케일링 (예: 평균 70% 넘으면 Pod 증가)
```

**ConfigMap**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "your-chart.fullname" . }}-config
  # 생성될 ConfigMap 이름 (ex. myapp-primary-config)
  namespace: {{ .Values.namespace }}
  # 배포할 네임스페이스
data:
  # 일반 환경변수 설정 영역
  # 예시:
  # SPRING_PROFILES_ACTIVE: "prod"
  # DB_HOST: "mysql-primary"
  PLACEHOLDER_KEY: PLACEHOLDER_VALUE
  # 실제 사용할 환경변수 key-value 쌍을 여기에 정의합니다.
  # 중요: ConfigMap에는 민감한 정보(비밀번호 등)를 넣지 않습니다.

```

**Ingress**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "your-chart.fullname" . }}-alb
  namespace: {{ .Values.namespace }}
  annotations:
    kubernetes.io/ingress.class: alb
    # ALB Ingress Controller를 사용하겠다는 명시
    alb.ingress.kubernetes.io/scheme: internet-facing
    # ALB를 퍼블릭(인터넷)용으로 만들지 내부용(VPC Only)으로 만들지 설정
    alb.ingress.kubernetes.io/target-type: ip
    # ALB가 연결할 대상: instance(EC2) or ip(Pod). 여기서는 ip(Pod) 직접 연결
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP": 80}]'
    # ALB가 수신할 포트 (여기서는 HTTP 80)
    {{- with .Values.ingress.annotations }}
    {{- toYaml . | nindent 4 }}
    {{- end }}
spec:
  rules:
    - host: {{ .Values.ingress.albHost }}
      # 접근할 도메인 설정 (ex: api.example.com)
      http:
        paths:
          - path: /api/*
            pathType: Prefix
            backend:
              service:
                name: {{ include "your-chart.fullname" . }}-backend
                port:
                  number: {{ .Values.service.backendPort }}
                  # 백엔드 API 서버가 듣고 있는 포트
          - path: /ws/*
            pathType: Prefix
            backend:
              service:
                name: {{ include "your-chart.fullname" . }}-websocket
                port:
                  number: {{ .Values.service.websocketPort }}
                  # WebSocket 서버가 듣고 있는 포트

```

**secret**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ include "your-chart.fullname" . }}-secret
  # 생성될 Secret 이름 (ex. myapp-primary-secret)
  namespace: {{ .Values.namespace }}
  # 배포할 네임스페이스
type: Opaque
# Opaque 타입: Key-Value 형태로 자유롭게 저장하는 일반 Secret 유형
data:
  # 민감한 환경변수 설정 영역
  # 값은 base64 인코딩 되어야 합니다 (예: echo -n 'password' | base64)
  # 예시:
  # DB_PASSWORD: c29tZXNlY3JldHBhc3N3b3Jk
  PLACEHOLDER_SECRET_KEY: PLACEHOLDER_SECRET_VALUE
  # 실제 사용할 민감한 정보(비밀번호, API 키 등)를 base64로 인코딩해서 저장합니다.

```

<br>



<h1>3. 클러스터 특이사항</h1>


리소스 | 특이사항 | 이유
-- | -- | --
MySQL (DB) | MySQL (DB) Primary 및 Replica 노드로 분리하여 배포, Taint/Toleration 적용 | 각 Pod는 EBS 기반 스토리지(VolumeClaim) 특성상 해당 노드에 고정 배치 필요 (Storage 이동 불가)
Kafka (Broker) | 서로 다른 노드로 분산 (Pod Anti-Affinity) | 브로커 모두 한 노드에 몰리면 장애 시 전체 파티션 영향
WebSocket 서버 | (선택사항) Sticky Session 고려 시 Node Affinity 적용 | 특정 사용자가 항상 같은 서버로 연결되길 원할 경우
Prometheus / Grafana | 특별한 스케줄링 제약 없음, 다만 Resource Requests/Limit 명확히 설정 | 모니터링 시스템 과부하 예방
ArgoCD / Ingress Controller | 특별한 제약 없이 일반 워커 노드 배포 가능 | 가벼운 컴포넌트, 일반 워크로드

### 3.1 mysql (helm-chart)

**PVC 설정**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-{{ .Values.role }}-pvc
  # 예시: mysql-primary-pvc 또는 mysql-replica-pvc
spec:
  accessModes:
    - ReadWriteOnce  # EBS 볼륨 특성상 하나의 노드에만 읽기/쓰기 가능 (RWO)
  resources:
    requests:
      storage: {{ .Values.storage.size }}
      # 예시: 20Gi (values.yaml에서 설정)
  storageClassName: {{ .Values.storage.storageClassName }}
  # 예시: gp2 또는 gp3 (AWS EBS 스토리지 클래스)
```

**NetworkPolicy**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-access-to-mysql-{{ .Values.role }} 
  # 예시: allow-access-to-mysql-primary, allow-access-to-mysql-replica
spec:
  podSelector:
    matchLabels:
      app: mysql
      role: {{ .Values.role }} 
      # primary일 경우: role=primary
      # replica일 경우: role=replica
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              access: {{ .Values.accessLabel }} 
              # primary 접근을 허용할 경우: access=mysql-primary
              # replica 접근을 허용할 경우: access=mysql-replica
      ports:
        - protocol: TCP
          port: 3306  # MySQL 기본 포트
```

**Taint/Toleration**

```yaml
spec:
  nodeSelector:
    workload: db
  tolerations:
    {{- toYaml .Values.tolerations | nindent 4 }}
    # 예시:
    # - key: "workload"
    #   operator: "Equal"
    #   value: "db"
    #   effect: "NoSchedule"
    #   (Primary/Replica 모두 동일 적용)
```

### 3.2 kafka

서로 다른 노드로 분산 (Pod Anti-Affinity)

```yaml
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app.kubernetes.io/name
              operator: In
              values:
                - kafka
        topologyKey: "kubernetes.io/hostname"
```

kafka broker PVC 운영

```yaml
volumeClaimTemplates:
  - metadata:
      name: data  # PVC 이름 (Pod 안에서 마운트될 볼륨 이름)
    spec:
      accessModes:
        - ReadWriteOnce   # 단일 노드 전용 액세스 (Kafka는 성능상 이 모드만 추천)
      storageClassName: gp2   # EBS 기반 스토리지 클래스 (gp3 사용 시 IOPS 조정 가능)
      resources:
        requests:
          storage: 100Gi  # 브로커당 요청할 스토리지 용량 (부하/메시지 크기 따라 조정)
```

</div>
</details>
<br>

---
# 📄 로깅 및 모니터링 시스템 구성

- 클러스터 및 애플리케이션의 상태를 **실시간으로 모니터링**
- 장애 발생 시 **신속한 탐지 및 분석**
- 서비스 운영 안정성 확보
- slow query 추적, 성능 개선

## 1. 시스템 구성

| 구성 요소                  | 설명                                        |
| ---------------------- | ----------------------------------------- |
| Prometheus             | 클러스터 및 서비스의 메트릭 데이터 수집                    |
| Grafana                | Prometheus에 수집된 메트릭을 대시보드로 시각화            |
| Logging Stack          | 애플리케이션 및 시스템 로그 수집 (추후 Loki, EFK 등 고려 가능) |
| Sentry (선택적)           | 애플리케이션의 에러, 예외, 퍼포먼스 이슈를 실시간으로 추적         |
| AlertManager + Discord | Prometheus Alert를 수신하고 알림을 전송             |

## 2. Prometheus 구성

- 클러스터 노드, Pod, Deployment, 네트워크, 스토리지 등 다양한 **Metrics 수집**
- Exporter (Prometheus Node Exporter, Kube State Metrics 등)를 통해 데이터 수집

## 3. Grafana 구성

- Prometheus에서 수집한 메트릭을 **대시보드로 시각화**
- 알람(Alerts)을 생성하여 운영자에게 문제를 알림

## 4. 운영 전략

| 항목                 | 전략                                                                     |
| ------------------ | ---------------------------------------------------------------------- |
| 메트릭 수집 주기 최적화      | 스크래핑 주기 및 메트릭 보존 기간 조정으로 스토리지 사용량 최적화                                  |
| Alerting Rule 구성   | CPU 사용률 초과, 메모리 사용률 초과, 노드 다운 등 주요 이벤트에 대해 알람 설정                       |
| 대시보드 표준화           | Node, Pod, Application 별로 주요 대시보드를 사전 구성하여 모니터링 일관성 확보                 |
| 로그 데이터 보존          | 초기에는 로그 7일 보존 정책을 적용하고, 트래픽 및 규제 요건에 따라 확장 계획 수립                       |
| Slow Query 추적 및 대응 | DB Slow Query 로깅 활성화 후 Loki(또는 PMM)로 수집 및 분석, 느린 쿼리 발생 시 알람 및 개선 조치 수행 |
```bash
Kubernetes Cluster
    ↓
[ Prometheus ] — 수집된 메트릭 기반 Alert 생성
    ↓
[ Alertmanager ] — 알림 룰 평가
    ↓
[ Discord Webhook ] — 운영팀 실시간 알람 전송

```

✅ Prometheus는 메트릭을 수집하고,
✅ Alertmanager가 임계치를 초과한 경고를 감지한 뒤,
✅ Discord Webhook을 통해 운영팀에게 바로 알림을 전달합니다.
<br>

---
# 📄 AWS 최종 비용 산정 (서울 리전 - EKS 기반)

## 1. 비용 산정 기준
- **일일 활성 사용자 (DAU)**: 약 **150명**
- **프론트엔드(Next.js) 평균 트래픽**: **500MB~1GB/일**
- **웹소켓(Socket.IO) 활성 연결 수**: 평균 **100명 동시 접속**
- **API 호출량**: 약 **10,000~20,000회/일**
- **Kafka 트래픽**: 소형 메시지 기준, **10GB/월 미만**
- **DB 트래픽(MySQL/Redis)**: 소형 트래픽, 캐시 중심 구조

---

## 2. 세부 예상 비용

| 그룹             | 리전                  | 서비스                          | 설명                        | 구성 요약                                              | 월별 비용 (USD) |
| :--------------- | :-------------------- | :---------------------------- | :----------------------- | :--------------------------------------------------- | :------------ |
| EBS-DB           | 서울(ap-northeast-2)   | Amazon Elastic Block Store (EBS) | DB용 EBS 볼륨               | 100GB gp3, IOPS 3000, Throughput 125MBps, 일일 스냅샷 | 16.37         |
| ECR-docker       | 서울(ap-northeast-2)   | Amazon Elastic Container Registry | Docker 이미지 저장소        | 저장 5GB, Pull 5GB/월, 전송 트래픽 0.63GB             | 1.13          |
| ALB-public       | 서울(ap-northeast-2)   | Application Load Balancer        | 프론트엔드 트래픽 수용       | ALB 수 (1)                                            | 19.35         |
| EC2-worker-node  | 서울(ap-northeast-2)   | Amazon EC2                      | K8s 워커 노드 운영 서버        | t3.xlarge (4vCPU/16GB) 3대, 100% 가동                   | 455.52        |
| WAF              | 서울(ap-northeast-2)   | AWS Web Application Firewall    | 웹 공격 방어                 | 웹 ACL 1개, 규칙 5개, 그룹 1개                           | 16.6          |
| NAT GW           | 서울(ap-northeast-2)   | NAT Gateway                     | 워커노드 외부 통신 경로        | NAT Gateway 수 (1)                                    | 43.1          |
| EKS              | 서울(ap-northeast-2)   | Amazon EKS                      | Kubernetes 관리형 클러스터 운영 | EKS 클러스터 1개 + Managed Node Group 1개               | 73            |

---

## 3. 리소스 설명

- **EBS-DB**: MySQL, Redis 데이터 저장용 고성능 EBS 볼륨
- **ECR-docker**: Docker 이미지 저장 및 Pull 트래픽 (5GB 기준)
- **ALB-public**: Next.js 프론트엔드용 외부 ALB
- **EC2-worker-node**: Kubernetes 워커 노드 (t3.xlarge 3대)
- **WAF**: Application Load Balancer 앞단에 배치된 웹 공격 방어 시스템
- **NAT Gateway**: Private Subnet 워커노드의 Outbound 트래픽 처리
- **EKS**: Kubernetes 관리형 컨트롤 플레인 및 노드 그룹 관리

---

## 4. 총 월 예상 비용

> **총 월 예상 비용: 약 625.07 USD**

(※ EBS 스냅샷, EKS 클러스터 관리비용, EC2 3대 온디맨드 기준 모두 포함)

[👉 AWS Pricing Calculator 링크 보기](https://calculator.aws/#/estimate?id=abbda162abf4c126f0264c21ada363a3f12725fe)

✅ **참고**
- 현재 비용은 "최소 구성" 기준입니다.
- Pod 수 증가 및 Worker Node 추가 시 추가 비용이 발생할 수 있습니다.
- 리전은 "서울(ap-northeast-2)" 기준입니다.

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


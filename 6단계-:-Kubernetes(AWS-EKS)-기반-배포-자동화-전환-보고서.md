<html>
<body>
<!--StartFragment--><h1>Kubernetes(AWS EKS) 기반 배포 자동화 전환 보고서</h1>
<h2>1. <strong>Managed Kubernetes</strong> 도입 필요성 결정</h2>
<h3>1.1 Kubeadm에서 <strong>Managed Kubernetes</strong> 로의 전환 필요성</h3>
<p>현재 서비스는 Kubeadm으로 구축된 Kubernetes 환경에서 운영되고 있으나, 다음과 같은 한계점이 확인됨.</p>
<p><strong>관리 부담 증가</strong></p>
<ul>
<li>Kubeadm 클러스터는 마스터 노드, etcd, 컨트롤 플레인 컴포넌트를 직접 관리해야 함</li>
<li>보안 업데이트, 버전 업그레이드 등 지속적인 유지보수 작업 필요</li>
<li>노드 장애 시 수동 복구 절차 필요</li>
</ul>
<p><strong>확장성 제약</strong></p>
<ul>
<li>클러스터 확장 시 수동으로 kubeadm join 명령 실행 필요</li>
<li>노드 그룹 관리 자동화 부재로 트래픽 급증 시 신속한 대응 어려움</li>
<li>Cluster Autoscaler 수동 설정 및 관리의 운영 부담</li>
</ul>
<p><strong>리소스 비용 최적화 한계</strong></p>
<ul>
<li>트래픽이 적은 시간대에도 고사양 인스턴스 상시 운영</li>
<li>과잉 리소스 비용 발생, 탄력적 스케일링 미흡</li>
<li>Pod/노드 단위 자원 조정이 어려워 비용 절감 한계</li>
</ul>
<h3><strong>1.2 우리 서비스 특성과 Managed Kubernetes 전환 필요성</strong></h3>
<p>현재 <strong>Tuning</strong> 서비스는 <strong>뉴스 배포 시점에 트래픽이 급증</strong>하고 이후에는 <strong>채팅 위주로 안정화</strong>되는 패턴을 보입니다.</p>
<p>따라서 <strong>오토스케일링을 통한 탄력적 자원 운영</strong>이 필수적입니다.</p>
<p><strong>Managed Kubernetes(EKS)</strong> 전환은 단순한 관리 편의성을 넘어서, <strong>서비스 성장과 비용 최적화를 동시에 달성</strong>하기 위한 전략적 선택입니다.</p>
<h3><strong>1.3 Managed Kubernetes 도입 기대효과</strong></h3>
<ul>
<li><strong>관리 자동화</strong>
<ul>
<li>컨트롤 플레인, etcd 백업/복구를 AWS가 자동 관리</li>
<li>보안 패치 및 버전 업그레이드 자동 적용</li>
</ul>
</li>
<li><strong>확장성 향상</strong>
<ul>
<li>AWS Auto Scaling과 통합된 노드 자동 확장/축소</li>
<li>Managed Node Groups를 통한 노드 수명주기 관리 자동화</li>
<li>필요 시 Fargate 기반 서버리스 컨테이너 활용 가능</li>
</ul>
</li>
<li><strong>리소스 최적화 및 비용 절감</strong>
<ul>
<li>Pod 단위 스케일 아웃/인으로 과잉 리소스 최소화</li>
<li>트래픽 패턴에 맞춘 비용 효율적 인프라 운영</li>
</ul>
</li>
</ul>
<h3><strong>2.EKS 선택 이유</strong></h3>
<ul>
<li>
<p>기존 <strong>kubeadm</strong> 환경에서 사용하던 <strong>Helm</strong>, <strong>ArgoCD</strong> 기반 CI/CD 체계와, <strong>Prometheus</strong>, <strong>Grafana</strong> 모니터링 인프라를 <strong>EKS에서도 그대로 활용</strong>할 수 있습니다.</p>
<p>➔ 추가 마이그레이션 비용 없이, 기존 표준 Kubernetes 생태계를 <strong>자연스럽게 확장</strong>할 수 있습니다.</p>
</li>
<li>
<p>특히 <strong>Tuning 서비스</strong>는 뉴스 알림 시점에 <strong>Burst성 트래픽</strong>이 몰리는 구조를 가집니다.</p>
<p>➔ <strong>EKS는 노드 오토스케일링과 자원 자동 확장</strong>을 기본 제공하여, 이러한 <strong>급격한 부하 변화에 민첩하게 대응</strong>할 수 있습니다.</p>
</li>
<li>
<p>결과적으로, EKS는 <strong>운영 안정성</strong>, <strong>비용 최적화</strong>, <strong>확장성 확보</strong>라는 세 가지 관점 모두에서 우리 서비스에 최적화된 선택입니다.</p>
</li>
</ul>
<h1><strong>Kubernetes 리소스 명세서</strong></h1>
<ul>
<li><strong>Kubernetes 리소스 명세서:</strong> 서비스 배포에 사용되는 주요 Kubernetes 리소스들의 설정 값을 표 또는 목록으로 제시합니다. (예: 각 Deployment의 이름, Replica 개수, 컨테이너 자원 할당(CPU/메모리), 사용 이미지, 적용된 HPA(Horizontal Pod Autoscaler) 설정, ConfigMap/Secret 항목 등) 또한 클러스터 구성에 특이사항이 있다면 (예: Node 간 스케줄링 제한, Taint/Toleration, 네트워크 정책) 함께 기술합니다. 가능하다면 부분적인 <strong>YAML 매니페스트 예시</strong>를 포함하여, 실제 구현에 가깝게 표현합니다.</li>
</ul>
<h1>1. 리소스 상세</h1>
<h2><strong>1.1 네임스페이스 구조</strong></h2>

Namespace | 용도
-- | --
prod-backend | 운영용 백엔드 서버 (Spring Boot API)
prod-frontend | 운영용 프론트엔드 서버 (Next.js)
prod-websocket | 운영용 웹소켓 서버 (Socket.IO)
prod-db | MySQL + Redis 클러스터 (DB/캐시 전용)
prod-kafka | Kafka 클러스터 (zookeeper + kafka broker)
monitoring | 모니터링 및 로깅 (Prometheus, Grafana, Loki 등)
dev | 개발/테스트용 통합 환경


<h3>3.1 mysql (helm-chart)</h3>
<p><strong>PVC 설정</strong></p>
<pre><code class="language-yaml">apiVersion: v1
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
</code></pre>
<p><strong>NetworkPolicy</strong></p>
<pre><code class="language-yaml">apiVersion: networking.k8s.io/v1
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
</code></pre>
<p><strong>Taint/Toleration</strong></p>
<pre><code class="language-yaml">spec:
  nodeSelector:
    workload: db
  tolerations:
    {{- toYaml .Values.tolerations | nindent 4 }}
    # 예시:
    # - key: &quot;workload&quot;
    #   operator: &quot;Equal&quot;
    #   value: &quot;db&quot;
    #   effect: &quot;NoSchedule&quot;
    #   (Primary/Replica 모두 동일 적용)
</code></pre>
<h3>3.2 kafka</h3>
<p>서로 다른 노드로 분산 (Pod Anti-Affinity)</p>
<pre><code class="language-yaml">affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app.kubernetes.io/name
              operator: In
              values:
                - kafka
        topologyKey: &quot;kubernetes.io/hostname&quot;
</code></pre>
<p>kafka broker PVC 운영</p>
<pre><code class="language-yaml">volumeClaimTemplates:
  - metadata:
      name: data  # PVC 이름 (Pod 안에서 마운트될 볼륨 이름)
    spec:
      accessModes:
        - ReadWriteOnce   # 단일 노드 전용 액세스 (Kafka는 성능상 이 모드만 추천)
      storageClassName: gp2   # EBS 기반 스토리지 클래스 (gp3 사용 시 IOPS 조정 가능)
      resources:
        requests:
          storage: 100Gi  # 브로커당 요청할 스토리지 용량 (부하/메시지 크기 따라 조정)
</code></pre>
<!-- notionvc: 2c2a2a88-484a-4154-8e44-953a62d40177 --><!--EndFragment-->
</body>
</html># Kubernetes(AWS EKS) 기반 배포 자동화 전환 보고서

## 1. **Managed Kubernetes** 도입 필요성 결정

### 1.1 Kubeadm에서 **Managed Kubernetes** 로의 전환 필요성

현재 서비스는 Kubeadm으로 구축된 Kubernetes 환경에서 운영되고 있으나, 다음과 같은 한계점이 확인됨.

**관리 부담 증가**

- Kubeadm 클러스터는 마스터 노드, etcd, 컨트롤 플레인 컴포넌트를 직접 관리해야 함
- 보안 업데이트, 버전 업그레이드 등 지속적인 유지보수 작업 필요
- 노드 장애 시 수동 복구 절차 필요

**확장성 제약**

- 클러스터 확장 시 수동으로 kubeadm join 명령 실행 필요
- 노드 그룹 관리 자동화 부재로 트래픽 급증 시 신속한 대응 어려움
- Cluster Autoscaler 수동 설정 및 관리의 운영 부담

**리소스 비용 최적화 한계**

- 트래픽이 적은 시간대에도 고사양 인스턴스 상시 운영
- 과잉 리소스 비용 발생, 탄력적 스케일링 미흡
- Pod/노드 단위 자원 조정이 어려워 비용 절감 한계

### **1.2 우리 서비스 특성과 Managed Kubernetes 전환 필요성**

현재 **Tuning** 서비스는 **뉴스 배포 시점에 트래픽이 급증**하고 이후에는 **채팅 위주로 안정화**되는 패턴을 보입니다.

따라서 **오토스케일링을 통한 탄력적 자원 운영**이 필수적입니다.

**Managed Kubernetes(EKS)** 전환은 단순한 관리 편의성을 넘어서, **서비스 성장과 비용 최적화를 동시에 달성**하기 위한 전략적 선택입니다.

### **1.3 Managed Kubernetes 도입 기대효과**

- **관리 자동화**
    - 컨트롤 플레인, etcd 백업/복구를 AWS가 자동 관리
    - 보안 패치 및 버전 업그레이드 자동 적용
- **확장성 향상**
    - AWS Auto Scaling과 통합된 노드 자동 확장/축소
    - Managed Node Groups를 통한 노드 수명주기 관리 자동화
    - 필요 시 Fargate 기반 서버리스 컨테이너 활용 가능
- **리소스 최적화 및 비용 절감**
    - Pod 단위 스케일 아웃/인으로 과잉 리소스 최소화
    - 트래픽 패턴에 맞춘 비용 효율적 인프라 운영

### **2.EKS 선택 이유**

- 기존 **kubeadm** 환경에서 사용하던 **Helm**, **ArgoCD** 기반 CI/CD 체계와, **Prometheus**, **Grafana** 모니터링 인프라를 **EKS에서도 그대로 활용**할 수 있습니다.
    
    ➔ 추가 마이그레이션 비용 없이, 기존 표준 Kubernetes 생태계를 **자연스럽게 확장**할 수 있습니다.
    
- 특히 **Tuning 서비스**는 뉴스 알림 시점에 **Burst성 트래픽**이 몰리는 구조를 가집니다.
    
    ➔ **EKS는 노드 오토스케일링과 자원 자동 확장**을 기본 제공하여, 이러한 **급격한 부하 변화에 민첩하게 대응**할 수 있습니다.
    
- 결과적으로, EKS는 **운영 안정성**, **비용 최적화**, **확장성 확보**라는 세 가지 관점 모두에서 우리 서비스에 최적화된 선택입니다.

# **Kubernetes 리소스 명세서**

- **Kubernetes 리소스 명세서:** 서비스 배포에 사용되는 주요 Kubernetes 리소스들의 설정 값을 표 또는 목록으로 제시합니다. (예: 각 Deployment의 이름, Replica 개수, 컨테이너 자원 할당(CPU/메모리), 사용 이미지, 적용된 HPA(Horizontal Pod Autoscaler) 설정, ConfigMap/Secret 항목 등) 또한 클러스터 구성에 특이사항이 있다면 (예: Node 간 스케줄링 제한, Taint/Toleration, 네트워크 정책) 함께 기술합니다. 가능하다면 부분적인 **YAML 매니페스트 예시**를 포함하여, 실제 구현에 가깝게 표현합니다.

# 1. 리소스 상세

## **1.1 네임스페이스 구조**

| **Namespace** | **용도** |
| --- | --- |
| prod-backend | 운영용 백엔드 서버 (Spring Boot API) |
| prod-frontend | 운영용 프론트엔드 서버 (Next.js) |
| prod-websocket | 운영용 웹소켓 서버 ([Socket.IO](http://socket.io/)) |
| prod-db | **MySQL + Redis** 클러스터 (DB/캐시 전용) |
| prod-kafka | Kafka 클러스터 (zookeeper + kafka broker) |
| monitoring | 모니터링 및 로깅 (Prometheus, Grafana, Loki 등) |
| dev | 개발/테스트용 통합 환경 |

### 1.2 리소스 특징

| **서비스명** | **Deployment 이름** | **초기 Replica 수** | **사용 이미지** | **CPU 요청/제한** | **Memory 요청/제한** |
| --- | --- | --- | --- | --- | --- |
| 백엔드(Spring Boot) | backend-app | 2 | [myregistry.io/backend:1.0.0](http://myregistry.io/backend:1.0.0) | 요청: 500m / 제한: 1 | 요청: 512Mi / 제한: 1Gi |
| 프론트엔드(Next.js) | frontend-app | 1 | [myregistry.io/frontend:latest](http://myregistry.io/frontend:latest) | 요청: 300m / 제한: 500m | 요청: 200Mi / 제한: 500Mi |
| 웹소켓 서버([Socket.IO](http://socket.io/)) | websocket-app | 2 | [myregistry.io/ws-server:latest](http://myregistry.io/ws-server:latest) | 요청: 300m / 제한: 500m | 요청: 256Mi / 제한: 512Mi |
| Kafka Zookeeper | zookeeper | 1 | bitnami/zookeeper:latest | 요청: 500m / 제한: 1 | 요청: 512Mi / 제한: 1Gi |
| Kafka Broker | kafka-broker | 3 | bitnami/kafka:latest | 요청: 1.0 / 제한: 2.0 | 요청: 2Gi / 제한: 2.5Gi |
| MySQL | mysql-db | 1 | mysql:8.0 | 요청: 500m / 제한: 1 | 요청: 1Gi / 제한: 2Gi |
| Redis | redis-cache | 1 | redis:7.0-alpine | 요청: 300m / 제한: 500m | 요청: 512Mi / 제한: 1Gi |
| Prometheus | prometheus | 1 | prom/prometheus:latest | 요청: 500m / 제한: 1 | 요청: 512Mi / 제한: 1Gi |
| Grafana | grafana | 1 | grafana/grafana:latest | 요청: 300m / 제한: 500m | 요청: 256Mi / 제한: 512Mi |

### **1.3 리소스별 요약**

| **리소스** | **네임스페이스** | **배포 유형** | **특징** |
| --- | --- | --- | --- |
| Backend (Spring Boot) | prod-backend | Deployment + HPA | API 서버 |
| Frontend (Next.js) | prod-frontend | Deployment + HPA | Next.js SSR |
| WebSocket ([Socket.IO](http://socket.io/)) | prod-websocket | Deployment + HPA | 채팅 실시간 처리 |
| Database (MySQL) | prod-db | StatefulSet + PVC | RDS 역할, 스토리지 필요 |
| Cache (Redis) | prod-db | StatefulSet + PVC | Pub/Sub 및 세션 캐시용 |
| Kafka (Zookeeper + Brokers) | prod-kafka | StatefulSet + PVC | 채팅 메세지 큐 처리 |
| Monitoring (Prometheus, Grafana) | monitoring | Deployment | Metrics 수집, 대시보드 제공 |

# 2. 매니페스트

### 2.1 Deployment - backend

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

### **2.1 ConfigMap**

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
> 

### 2.2 helm-chart

Deployment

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

service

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
      # Service가 외부(Cluster 내 다른 Pod)로 노출할 포트
      targetPort: {{ .Values.containerPort }}
      # 실제 Pod 내부에서 열려있는 컨테이너 포트
      protocol: TCP
      # 통신 프로토콜 (MySQL, API 서버 등 대부분 TCP 사용)
  type: {{ .Values.service.type | default "ClusterIP" }}
  # 서비스 유형 (기본값: ClusterIP)
  # - ClusterIP: 클러스터 내부에서만 접근 가능
  # - NodePort: 외부에서 노드 IP + 포트로 접근 가능
  # - LoadBalancer: 클라우드 환경에서 외부 LoadBalancer 생성

```

HPA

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

ConfigMap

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

secret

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

# 3. 클러스터 특이사항

| **MySQL (DB)** | **MySQL (DB)** Primary 및 Replica 노드로 분리하여 배포, Taint/Toleration 적용 | 각 Pod는 EBS 기반 스토리지(VolumeClaim) 특성상 해당 노드에 고정 배치 필요 (Storage 이동 불가) |
| --- | --- | --- |
| **Kafka (Broker)** | 서로 다른 노드로 분산 (Pod Anti-Affinity) | 브로커 모두 한 노드에 몰리면 장애 시 전체 파티션 영향 |
| **WebSocket 서버** | (선택사항) Sticky Session 고려 시 Node Affinity 적용 | 특정 사용자가 항상 같은 서버로 연결되길 원할 경우 |
| **Prometheus / Grafana** | 특별한 스케줄링 제약 없음, 다만 **Resource Requests/Limit** 명확히 설정 | 모니터링 시스템 과부하 예방 |
| **ArgoCD / Ingress Controller** | 특별한 제약 없이 일반 워커 노드 배포 가능 | 가벼운 컴포넌트, 일반 워크로드 |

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
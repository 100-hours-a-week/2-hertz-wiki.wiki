## 목차
* [1. 확장성을 고려한 배포 아키텍처 다이어그램](#확장성을-고려한-배포-아키텍처-다이어그램 )
* [2. 사용한 인프라 기술 및 서비스 명세](#사용한-인프라-기술-및-서비스-명세)
* [3. 모니터링 대상 지표 목록 및 수집/시각화 방법](#모니터링-대상-지표-목록-및-수집/시각화-방법)
* [4. 간이 부하 테스트/시뮬레이션 결과](#간이-부하-테스트/시뮬레이션-결과)
* [5. 서비스의 향후 성장 및 운영에 대한 기여 전망](#서비스의-향후-성장-및-운영에-대한-기여-전망)

## 확장성을 고려한 배포 아키텍처 다이어그램

(다이어그램 위치)

기능 | 모델 | 인프라 | 서빙 방식
-- | -- | -- | --
유저 추천 매칭 | `ko-sbert-nli` | GCP e2-standard-4 × 1, SSD 50GB, ChromaDB | Docker + FastAPI
튜닝 리포트 생성 | `Qwen2.5-7B` | NVIDIA L4 32GB, CUDA 12.1 | GPU VM
채팅 클린봇 | `KcELECTRA` | GCP e2-standard-4 × 1, SSD 30GB | Docker + FastAPI

**설계 목표**: 서비스 기능별로 독립 확장 가능하도록 구성하여 장애 격리 및 비용 효율성 확보

## 사용한 인프라 기술 및 서비스 명세

구성 요소 | 사용 기술 / 서비스 | 설명
-- | -- | --
클라우드 플랫폼 | Google Cloud Platform (GCP) | 전체 인프라 호스팅 및 네트워크 관리
Availability Zone 분리 | Availability Zone A (PROD), B (DEV) | 이중화 및 운영/테스트 환경 분리
컴퓨트 인스턴스 (CPU) | Compute Engine e2-standard-4 | 추천 시스템, 채팅 클린봇 경량 모델 서빙
컴퓨트 인스턴스 (GPU) | GPU 인스턴스 (L4) | Qwen 대형 LLM 추론 전용
API 서버 | FastAPI + Docker 또는 GPU Server | 모델 호출 및 외부 요청을 처리하는 REST API
AI 모델 서빙 | Python 모델 코드 + FastAPI 라우팅 | ko-sbert, KcELECTRA, Qwen 서빙 로직
벡터 데이터베이스 | ChromaDB + Docker | 유저 임베딩 저장 및 유사도 기반 검색
컨테이너화 | Docker (경량 모델 서비스 단위 배포) | 환경 일관성과 이식성 확보
네트워크 | VPC, Public Subnet | 외부 통신, 내부 격리 구성
서브넷 구성 | 퍼블릭 서브넷 | FastAPI가 외부 요청을 수신할 수 있도록 구성됨
보안/통신 | GCP IAM, 방화벽, SSH | 서비스 간 통신 제한 및 접근 제어
고가용성 전략 | AZ 이중화 | 장애 시 다른 존의 서버로 트래픽 전환 가능성 확보 


## 모니터링 대상 지표 목록 및 수집/시각화 방법

카테고리 | 지표 항목 | 수집 도구 | 시각화/알림 도구
-- | -- | -- | --
API 응답 성능 | 평균 응답 시간, p95/p99 Latency, RPS | FastAPI + Prometheus client | Grafana
모델 추론 성능 | 추론 처리 시간, 요청당 Token 수, 실패율 | Custom Prometheus metric | Grafana
시스템 자원 | CPU/RAM 사용률, 디스크 IOPS, 네트워크 I/O | Node Exporter (Linux agent) | Grafana
GPU 자원 (Qwen) | GPU 메모리 사용량, GPU Utilization | NVIDIA DCGM Exporter | Grafana
ChromaDB 상태 | 벡터 검색 Latency, Index Size, 쿼리 수 | Prometheus Exporter (custom) | Grafana
에러/예외 로그 | 4xx/5xx 발생 수, StackTrace, Timeout 로그 | Stackdriver / Sentry | Grafana Alerts / Sentry
서비스 헬스체크 | 서버 상태, 헬스체크 실패 수 | GCP Load Balancer / Uptime | Cloud Monitoring Alerts
Queue 상태 (선택) | 리포트 요청 큐 길이, 처리 시간 | Celery Exporter + Redis | Grafana


**→ 기능별 Grafana 대시보드를 구성하여 실시간 모니터링 + 경고 알림 가능**

### 수집 방식 요약

계층 | 수집 방식
-- | --
FastAPI 응답 시간 | prometheus_fastapi_instrumentator 라이브러리 사용 → /metrics 엔드포인트 노출
시스템 자원 | Node Exporter를 Compute VM에 설치 후 Prometheus 연결
GPU 상태 | NVIDIA DCGM Exporter 사용 (nvidia-dcgm-exporter 컨테이너 또는 바이너리)
Redis/Celery 큐 | celery-exporter, redis_exporter 연동
로그 | FastAPI 에러 → Stackdriver 또는 Sentry SDK 연동


## 간이 부하 테스트/시뮬레이션 결과
### 간이 부하 시뮬레이션 결과
#### 📍 테스트 환경: 1분간 RPS 증가 부하 테스트

기능 | 인스턴스 스펙 | 동시 요청 수 | 평균 응답 시간 | 자원 사용률 | 요약 결과
-- | -- | -- | -- | -- | --
유저 추천 매칭 | e2-standard-4 | 30 RPS | 200~350ms | CPU 70% | Chroma 쿼리 부하 주의
튜닝 리포트 생성 | L4 GPU | 5 RPS | 2.8~4.2s | GPU 85% | 병렬 제한 → 큐 처리 필수
채팅 클린봇 | e2-medium (2vCPU) | 50 RPS | 120~250ms | CPU 65% | 안정적 처리


## 서비스의 향후 성장 및 운영에 대한 기여 전망

성장 요인 | 설계 대응 방식
-- | --
사용자 10~100배 증가 | 기능별 컨테이너 분리 + GKE HPA로 독립 오토스케일링 구성
트래픽 급증 | 클러스터 노드 자동 추가 + API 라우팅 분산 처리
모델 장애 | GKE에서 CrashLoop 시 자동 재시작 + 헬스체크 구성
리포트 요청 폭주 | Celery 큐 기반 처리로 대기열 분산, 실패율 최소화
비용 최적화 | 경량 모델 CPU 서빙, GPU는 LLM 전용으로만 사용
서비스 무중단 배포 | 롤링 업데이트, Canary 배포를 통한 Zero-downtime 운영

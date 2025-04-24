## 목차
* [1. 확장성을 고려한 배포 아키텍처 다이어그램](#확장성을-고려한-배포-아키텍처-다이어그램 )
* [2. 사용한 인프라 기술 및 서비스 명세](#사용한-인프라-기술-및-서비스-명세)
* [3. 모니터링 대상 지표 목록 및 수집/시각화 방법](#모니터링-대상-지표-목록-및-수집시각화-방법)
* [4. 간이 부하 테스트/시뮬레이션 결과](#간이-부하-테스트시뮬레이션-결과)
* [5. 서비스의 향후 성장 및 운영에 대한 기여 전망](#서비스의-향후-성장-및-운영에-대한-기여-전망)

## 확장성을 고려한 배포 아키텍처 다이어그램

![hertz-아키텍쳐 다이어그램](https://github.com/user-attachments/assets/1254055d-598a-4d4a-bd2b-a08a1f440309)

기능 | 모델 | 인프라 | 서빙 방식
-- | -- | -- | --
유저 추천 매칭 | `ko-sbert-nli` | GCP e2-standard-4 × 1, SSD 50GB, ChromaDB | Docker + FastAPI
튜닝 리포트 생성 | `Qwen2.5-7B` | NVIDIA L4 32GB, CUDA 12.1 | GPU VM
채팅 클린봇 | `KcELECTRA-small-v2022` | GCP e2-standard-4 × 1, SSD 30GB | Docker + FastAPI

**설계 목표**: 서비스 기능별로 독립 확장 가능하도록 구성하여 장애 격리 및 비용 효율성 확보

## 사용한 인프라 기술 및 서비스 명세

구성 요소 | 사용 기술 / 서비스 | 설명
-- | -- | --
클라우드 플랫폼 | Google Cloud Platform (GCP) | 전체 인프라 호스팅 및 네트워크 관리
API 서버 | FastAPI + Docker 또는 GPU Server | 모델 호출 및 외부 요청을 처리하는 REST API
AI 모델 서빙 | Python 모델 코드 + FastAPI 라우팅 | ko-sbert, KcELECTRA, Qwen 서빙 로직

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

<br>



## 간이 부하 테스트/시뮬레이션 결과


## 서비스의 향후 성장 및 운영에 대한 기여 전망


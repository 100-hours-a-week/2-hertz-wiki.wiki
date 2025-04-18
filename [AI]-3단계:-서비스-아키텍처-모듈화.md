## 목차
* [1. 모듈화 적용 후 서비스 아키텍처 다이어그램](#모듈화-적용-후-서비스-아키텍처-다이어그램)
* [2. 각 모듈 책임 및 기능](#각-모듈-책임-및-기능)
* [3. 모듈 간 인터페이스 설계](#모듈-간-인터페이스-설계)
* [4. 모듈화 기대효과 및 장점](#모듈화-기대효과-및-장점)
* [5. 모듈화된 설계의 서비스 시나리오 부합 근거](#모듈화된-설계의-서비스-시나리오-부합-근거)

<br><br>


## 서비스 아키텍처

```
tuning/
├── main.py
├── api/
│   └── v1/
│       ├── endpoints/
│       │   ├── user_router.py         # 사용자 관련 엔드포인트
│       │   ├── embedding_router.py    # 임베딩 관련 엔드포인트
│       │   ├── matching_router.py     # 매칭 관련 엔드포인트
│       │   ├── news_router.py         # 뉴스 생성 관련 엔드포인트
│       │   └── cleanbot_router.py     # 대화 모니터링 관련 엔드포인트
│       └── controllers/
│           ├── user_controller.py
│           ├── embedding_controller.py
│           ├── matching_controller.py
│           ├── news_controller.py
│           └── cleanbot_controller.py
│
├── services/
│   ├── user_service.py               # 사용자 관리 서비스
│   ├── embedding_service.py          # 임베딩 벡터 생성 서비스
│   ├── matching_service.py           # 매칭 알고리즘 서비스
│   ├── news_service.py               # 뉴스 콘텐츠 생성 서비스
│   └── cleanbot_service.py           # 대화 모니터링 서비스
│
├── orchestrators/
│   ├── matching_orchestrator.py      # 매칭 프로세스 총괄
│   └── news_orchestrator.py          # 뉴스 생성 프로세스 총괄
│
├── model_servers/
│   ├── sbert_model.py                # Sentence-BERT 모델 서버
│   ├── news_generator_model.py       # 뉴스 생성 AI 모델 서버
│   └── cleanbot_model.py             # 클린봇 AI 모델 서버
│
├── core/
│   ├── prompt_templates/
│   │   ├── news_prompt.py            # 뉴스 생성 프롬프트 템플릿
│   │   └── cleanbot_prompt.py        # 클린봇 프롬프트 템플릿
│   ├── database.py                   # 데이터베이스 설정
│   ├── privacy_manager.py            # 개인정보 보호 관리
│   └── cache.py                      # 캐싱 메커니즘
│
├── schemas/
│   ├── user_schema.py                # 사용자 데이터 스키마
│   ├── embedding_schema.py           # 임베딩 관련 스키마
│   ├── matching_schema.py            # 매칭 관련 스키마
│   ├── news_schema.py                # 뉴스 콘텐츠 스키마
│   └── cleanbot_schema.py            # 클린봇 관련 스키마
│
└── utils/
    ├── logger.py                     # 로깅 유틸리티
    ├── error_handler.py              # 에러 핸들링
    └── privacy_validator.py          # 개인정보 검증 유틸리티
```

<br>



## 각 모듈 책임 및 기능

모듈 경로 | 역할 | 상세 기능 | 분리 근거
-- | -- | -- | --
api/v1/endpoints/ | 사용자와의 인터페이스 제공 | • HTTP 요청 처리<br>• 입력 검증<br>• 응답 형식화<br>• 라우팅 로직 | • 클라이언트와 서비스 로직의 명확한 분리<br>• API 버전 관리 용이<br>• 프레젠테이션 레이어와 비즈니스 로직 분리
api/v1/controllers/ | 엔드포인트와 서비스 연결 | • 요청 유효성 검증<br>• 서비스 레이어 호출 조정<br>• 응답 상태 코드 관리<br>• 에러 처리 | • 엔드포인트와 비즈니스 로직 간 중간 레이어<br>• 관심사 분리를 통한 코드 재사용성 향상<br>• 테스트 용이성 증대
services/ | 핵심 비즈니스 로직 처리 | • 데이터 처리 및 변환<br>• 비즈니스 규칙 적용<br>• 오케스트레이터 및 모델 서버 호출<br>• 도메인별 서비스 기능 제공 | • 비즈니스 로직을 모델 추론과 분리<br>• 서비스별 단일 책임 원칙 적용<br>• 재사용 가능한 비즈니스 로직 캡슐화
orchestrators/ | 복잡한 프로세스 조정 | • 여러 서비스 조합 및 조정<br>• 워크플로우 관리<br>• 분산 트랜잭션 처리<br>• 실행 순서 제어 | • 복잡한 다중 서비스 워크플로우 중앙화<br>• 서비스 간 의존성 관리<br>• 프로세스 전체 흐름에 대한 가시성 확보
model_servers/ | AI 모델 운영 및 추론 처리 | • 모델 로딩 및 초기화<br>• 추론 실행<br>• 모델 최적화<br>• 모델별 특화 기능 제공 | • AI 모델 관련 기능 완전 분리<br>• 모델 교체 및 업데이트 용이성<br>• 모델별 독립적 확장성 확보<br>• 추론 서비스 격리를 통한 안정성 향상
core/ | 시스템 핵심 인프라 기능 | • 데이터베이스 연결 관리<br>• 캐싱 메커니즘<br>• 프롬프트 템플릿 관리<br>• 개인정보 보호 처리 | • 인프라 공통 기능 중앙화<br>• 시스템 전반에 걸친 일관성 유지<br>• 프롬프트와 모델 로직 분리로 유지보수성 향상
schemas/ | 데이터 구조 정의 | • 데이터 모델 정의<br>• 유효성 검증 규칙<br>• 직렬화/역직렬화 규칙<br>• API 문서 생성 지원 | • 일관된 데이터 구조 정의<br>• 타입 안정성 보장<br>• 도메인별 스키마 분리로 관리 용이성
utils/ | 공통 유틸리티 기능 | • 로깅 시스템<br>• 에러 처리<br>• 개인정보 검증<br>• 범용 헬퍼 함수 | • 중복 코드 제거<br>• 공통 기능 일관성 확보<br>• 재사용 가능한 유틸리티 집중화



<br>



## 모듈 간 인터페이스 설계




<br>



## 모듈화 기대효과 및 장점




<br>



## 모듈화된 설계의 서비스 시나리오 부합 근거





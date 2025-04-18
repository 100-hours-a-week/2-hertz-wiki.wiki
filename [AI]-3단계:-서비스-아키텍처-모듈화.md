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
-- | -- | -- | ---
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


인터페이스 경로 | 통신 방식 / 데이터 포맷 | 주요 API | 상세 설명
-- | -- | -- | --
endpoints<br>↓<br>controllers | 함수 호출<br>Request/Response 객체 | • UserController.create_user()<br>• EmbeddingController.generate_embedding()<br>• MatchingController.find_matches()<br>• NewsController.generate_news()<br>• CleanbotController.moderate_conversation() | • 사용자 생성 및 프로필 관리<br>• 텍스트에서 임베딩 벡터 생성<br>• 사용자 간 유사도 기반 매칭 처리<br>• 맞춤형 뉴스 콘텐츠 생성<br>• 부적절한 대화 필터링 및 모니터링
controllers<br>↓<br>services | 함수 호출<br>DTO(Data Transfer Objects) | • UserService.create_user(user_data)<br>• EmbeddingService.create_embedding(text)<br>• MatchingService.match_users(user_id, criteria)<br>• NewsService.generate_content(topics)<br>• CleanbotService.analyze_conversation(messages) | • 사용자 정보 검증 및 DB 저장<br>• 텍스트 전처리 후 임베딩 모델 호출<br>• 유사도 계산 및 매칭 알고리즘 실행<br>• 주제 분석 후 뉴스 생성 로직 조정<br>• 대화 내용 분석 및 유해성 판단
services<br>↓<br>orchestrators | 함수 호출<br>도메인 객체 | • MatchingOrchestrator.execute_matching(user_profiles)<br>• NewsOrchestrator.create_personalized_news(user_id, preferences) | • 임베딩 생성, 유사도 계산, 결과 필터링 등 매칭 전체 프로세스 조율<br>• 사용자 관심사 분석, 뉴스 주제 선정, 콘텐츠 생성까지 전체 뉴스 생성 흐름 관리
services/orchestrators<br>↓<br>model_servers | REST API / gRPC<br>JSON / Protocol Buffers | • SbertModel.encode(texts)<br>• NewsGeneratorModel.generate(prompt, parameters)<br>• CleanbotModel.analyze(text) | • 텍스트를 벡터로 변환하는 SBERT 모델 호출<br>• 프롬프트 기반 뉴스 콘텐츠 생성 요청<br>• 대화 내용의 유해성 분석 및 분류
model_servers<br>↓<br>core/prompt_templates | 함수 호출<br>문자열 템플릿 | • NewsPrompt.format(variables)<br>• CleanbotPrompt.format(variables) | • 사용자 관심사, 성향 등 변수를 적용한 뉴스 생성 프롬프트 구성<br>• 유해 대화 분석을 위한 컨텍스트와 지시사항 포함 프롬프트 생성
모든 모듈<br>↓<br>core/database | 함수 호출 / ORM<br>SQL / ORM 객체 | • Database.connect()<br>• Database.execute_query(query)<br>• Database.transaction(operations) | • DB 연결 풀 관리 및 초기화<br>• SQL 쿼리 실행 및 결과셋 변환<br>• 다중 작업의 원자적 실행 보장
모든 모듈<br>↓<br>core/cache | 함수 호출<br>키-값 쌍 | • Cache.get(key)<br>• Cache.set(key, value, ttl)<br>• Cache.invalidate(key) | • 캐시에서 데이터 조회<br>• 지정된 만료 시간으로 데이터 저장<br>• 특정 키 또는 패턴 기반 캐시 무효화
모든 모듈<br>↓<br>utils/logger | 함수 호출<br>로그 객체 | • Logger.info(message)<br>• Logger.error(message, exception)<br>• Logger.debug(message, context) | • 일반 정보 로깅<br>• 예외 스택 트레이스 포함 에러 로깅<br>• 디버깅용 상세 컨텍스트 로깅
모든 모듈<br>↓<br>utils/error_handler | 예외 처리<br>예외 객체 | • ErrorHandler.handle(exception)<br>• ErrorHandler.format_error(error_code, message) | • 예외 포착 및 적절한 응답 변환<br>• 에러 코드와 메시지로 표준화된 오류 응답 생성
model_servers<br>↓<br>core/privacy_manager | 함수 호출<br>텍스트 / 객체 | • PrivacyManager.sanitize(content)<br>• PrivacyManager.validate(data) | • 개인식별정보(PII) 감지 및 제거<br>• 데이터의 개인정보 포함 여부 검증




<br>



## 모듈화 기대효과 및 장점


### 1. 유지보수성과 가독성 향상

- 각 디렉토리는 **단일 책임 원칙(Single Responsibility Principle)** 에 입각한 구조로 설계되어 있기 때문에 특정 기능의 위치를 빠르게 식별 가능 및 유지보수 용이

### 2. 기능 확장 시 구조 안정성 확보

- 신규 기능 추가 시 기존 구조를 해치지 않고 스키마에 추가하는 방식을 사용함으로써 기능 확장이 구조 복잡도 또는 타 모듈에 영향을 미치지 않음

### 3. 테스트 및 디버깅 효율성 증가

- 서비스 단위로 분리된 로직은 Mock 객체 또는 단위 테스트로 독립 검증이 가능
- 유닛 테스트가 컨트롤러와 엔드포인트 로직에 의존하지 않기 때문에 비즈니스 로직만 빠르게 반복 테스트 가능

### 4. API 버전 관리의 유연성

- `api/v1/`, `api/v2/`와 같은 버전별 디렉토리 구성을 통해 기존 API를 유지한 채 새로운 API 버전을 병렬로 운영 가능
- 서비스 중단 없이 기능을 점진적으로 교체 또는 개선 가능

### 5. 대규모 협업 및 역할 분담 최적화

- 구조가 역할별 분리(`router`, `controller`, `service`)로 구성되어 있어 개발 인력이 각 모듈을 독립적으로 충돌 없이 작업이 가능
- 프로젝트 확장에 용이

### 6. 모델 서빙 및 MLOps 친화적 설계

- `model_servers/` 하위 디렉토리에 AI 모델들을 API 형태로 분리 관리함으로써 모델 로딩, 추론, 버전 관리 및 교체가 독립적으로 가능
- 추론 API와 웹 서버 로직의 결합을 방지
- 모델 단독 배포 및 스케일링이 가능한 구조 제공

### 7. 재사용성과 중복 방지

- `utils/`, `core/` 디렉토리에 공통 기능을 집약시켜  중복 로직 없이 여러 서비스에서 재사용 가능한 구조를 유지

<br>



## 모듈화된 설계의 서비스 시나리오 부합 근거





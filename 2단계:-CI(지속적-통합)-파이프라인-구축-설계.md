<h1>CI 설계 문서</h1>
<h2>1. 도입 배경</h2>
<p>현재 프로젝트는 <strong>프론트엔드(Next.js)</strong>, <strong>백엔드(Spring Boot)</strong>, <strong>AI 서버(FastAPI)</strong>로 구성되어 있습니다. 각 파트는 <strong>개별적으로 개발·운영되며</strong>, 팀원이 나뉘어 동시에 작업 중입니다.</p>
<p>이러한 구조에서 다음과 같은 문제가 반복적으로 발생하고 있습니다:</p>
<ul>
<li>코드 통합 시 <strong>의존성 충돌</strong></li>
<li><strong>빌드 실패</strong> 또는 테스트 누락</li>
<li>개발 환경 차이로 인한 실행 오류</li>
</ul>
<p>특히 수동으로 진행되던 CI는 다음과 같은 한계를 가집니다.</p>
<ul>
<li><strong>반복 작업으로 인한 피로도 증가</strong></li>
<li>오류를 <strong>늦게 발견하거나 누락할 가능성</strong> 존재</li>
</ul>
<p>이를 해결하고자 <strong>자동화된 CI 파이프라인</strong>을 도입하여 코드 품질을 사전에 검증하고, 모든 개발 구성원에게 <strong>일관된 통합 환경</strong>을 제공하려 합니다.</p>
<hr>
<h2>2. CI 도구 선택</h2>
<h3>선택 도구: <strong>GitHub Actions</strong></h3>
<p><strong>선택 배경:</strong></p>
<ul>
<li>GitHub 저장소를 사용하고 있어, <strong>내장 CI 도구인 GitHub Actions를 바로 활용</strong> 가능</li>
<li>별도의 CI 서버 설치 없이 <strong>.github/workflows/에 설정 파일 추가만으로 사용 가능</strong></li>
<li>다양한 <strong>이벤트 기반 자동 실행 지원</strong> (push, pull_request 등)</li>
<li><strong>GitHub Secrets</strong>를 통해 SSH 키, 서버 정보 등 <strong>민감 정보도 안전하게 관리</strong> 가능</li>
<li>향후 Docker, AWS 배포 등으로의 <strong>확장성</strong>도 뛰어남</li>
</ul>
<hr>
<h2>3. CI 도입 효과</h2>
<p>CI 환경 도입을 통해 기대되는 효과는 다음과 같습니다:</p>
<h3>3.1 백엔드(Spring Boot)</h3>
<ul>
<li>Gradle 기반 빌드 및 테스트 자동화</li>
<li>Checkstyle로 코드 스타일 통일</li>
<li>기능 이상 조기 발견 가능</li>
</ul>
<h3>3.2 프론트엔드(Next.js)</h3>
<ul>
<li>ESLint, Prettier로 코드 포맷 자동화</li>
<li>유닛 테스트 자동 실행을 통한 빠른 피드백</li>
<li>Pull Request 시점에서 문제 확인 가능</li>
</ul>
<h3>3.3 AI 서버(FastAPI)</h3>
<ul>
<li>pytest를 통한 테스트 자동화</li>
<li>flake8로 코드 품질 유지</li>
<li>테스트 누락 방지 및 코드 안정성 확보</li>
</ul>
<h3>3.4 공통 효과</h3>
<ul>
<li>개발 생산성 향상</li>
<li>테스트 누락 방지</li>
<li>코드 품질 유지</li>
<li>일관된 워크플로 구성으로 협업 안정성 증가</li>
</ul>
<hr>
<h2><strong>4. CI 파이프라인 설계</strong></h2>
<h3>4.1 CI 트리거 조건:</h3>

조건 | 설명
-- | --
main 브랜치 Push 또는 PR | 전체 파이프라인 실행
PR 발생 시 | 정적 분석, 빌드, 테스트까지만 수행, CD는 미포함
GitHub Actions 러너 | ubuntu-latest 환경 사용


<h3>4.2 브랜치별 목적 요약</h3>

브랜치 | 목적 | 특징 요약
-- | -- | --
develop | 기능 통합 및 시나리오 검증 | 통합 테스트 포함, 전체 서비스 흐름 검증
main | 최종 품질 인증 및 배포 전 빌드/아티팩트 확보 | 가장 강도 높은 검증, 최종 산출물 생성



<h3>4.3 파이프라인 구성</h3>
<p><strong>4.3.1 프론트엔드 (Next.js)</strong></p>

단계 | develop 브랜치 | main 브랜치 | 사용 기술
-- | -- | -- | --
| 1. 코드 체크아웃 | O | O | actions/checkout|
|2. 의존성 설치 | O | O | npm, yarn|
|3. 빌드 | O | O | npm run build (Next.js)|
|4. 코드 린트/포맷 | ESLint / Prettier | ESLint / Prettier | eslint, prettier|
|5. 유닛 테스트 | O | O | Jest, React Testing Library|
|6. 통합 테스트 | O | O | Cypress, Playwright 등|
|7. 아티팩트 저장 | X | O (.next, 정적 파일 등) | GitHub artifact, S3 등|
|8. 배포 (CD) | X | (향후 추가 예정) | 실행: pm2 start npm -- start|

<p><strong>4.3.2 백엔드 (Spring Boot)</strong></p>

단계 | develop 브랜치 | main 브랜치 | 사용 기술
-- | -- | -- | --
|1. 코드 체크아웃 | O | O | actions/checkout|
|2. 의존성 설치 | O | O | Gradle, Java 17|
|3. 빌드 | O | O | ./gradlew build|
|4. 코드 린트/포맷 | Checkstyle | Checkstyle | checkstyle, linter|
|5. 유닛 테스트 | O | O | JUnit, Gradle test|
|6. 통합 테스트 | O | O | SpringBootTest, Testcontainers|
|7. 아티팩트 저장 | X | O (.jar) | GitHub artifact, Nexus 등|
|8. 배포 (CD) | X | (향후 추가 예정) | 실행: java -jar, systemd or pm2 등|


<p><strong>4.3.3 AI 서버 (FastAPI)</strong></p>

단계 | develop 브랜치 | main 브랜치 | 사용 기술
-- | -- | -- | --
|1. 코드 체크아웃 | O | O | actions/checkout|
|2. 의존성 설치 | O | O | pip, requirements.txt|
|3. 빌드 | O | O | (optional: Python 패키징)|
|4. 코드 린트/포맷 | flake8 | flake8 | flake8|
|5. 유닛 테스트 | O | O | pytest|
|6. 통합 테스트 | O | O | pytest + mock or 실서비스 연동|
|7. 아티팩트 저장 | X | O (모델 파일, 설정 등) | GitHub artifact 또는 S3|
|8. 배포 (CD) | X | (향후 추가 예정) | 실행: uvicorn, pm2 등|


<!-- notionvc: 401c5d95-ef3f-4168-a136-d07bdf516e99 -->

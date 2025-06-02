### 🧾 개선사항 정리 및 V2 리팩토링 계획
---

### 📑 TODO
### 1. 타입 시스템을 고려하지 않은 기존 코드를 타입 안정성을 갖춰 리팩토링
- [ ] #21
- API 응답 타입을 명시적으로 지정하여 code 필드에 대해 안전한 분기 처리 가능하게 수정
- 불필요한 as string, any, unknown 제거
- enum 매핑 객체들 (Gender, AgeGroup 등)에 keyof typeof 및 as const 적용
- 새로운 응답 코드 또는 enum 키 추가 시 자동 추론 및 컴파일러 에러로 사전 검출 가능하도록 리팩토링
 <br>
<ul>
<li><strong>성능 측정 지표:</strong></li>
</ul>

지표 | 이유 설명
-- | --
Time to Interactive (TTI) | 서버 컴포넌트 및 안전한 타입 구조는 클라이언트 JS 초기 처리량을 줄여줄 수 있어 TTI 개선에 기여할 수 있음
Total Blocking Time (TBT) | 클라이언트에서 타입 안정성이 떨어지는 코드 (any, fallback, 불필요한 렌더링 등)를 줄이면 렌더링 병목이 줄어들 수 있음
Javascript execution time (Performance 탭) | 서버 컴포넌트로 변환하거나 enum fallback 제거 시, 클라이언트 번들 크기가 작아질 수 있음


<ul>
<li><code>/login</code> → <code>/tuning</code> 또는 <code>/onboarding</code> 라우팅 흐름을 따라가며 TTI, TBT, JS execution time 비교</li>
<li>response.code를 분기하는 페이지 또는 로그인 직후 페이지를 타겟으로 측정</li>
</ul>
<!-- notionvc: f9367021-6b28-4007-b673-4e33a533c2e3 -->

<br>

---

<br>

### 2. iOS 키보드 확대 방지 및 viewport 설정 개선
- [ ] #22 
- layout.tsx에서만 viewport 메타 태그 정의 및 다른 곳에서 중복 삽입되지 않도록 정리
- 모든 input, textarea 컴포넌트에 font-size: 16px 이상 or touch-action: manipulation 속성 적용
- Safari 및 iOS 디바이스 기준 테스트를 통해 확대 이슈 재현 여부 확인
 <br>
<ul>
<li>성능 측정 지표:</li>
</ul>

지표 | 이유 설명
-- | --
Cumulative Layout Shift (CLS) | iOS에서 키보드가 올라오며 확대되면 레이아웃이 갑작스럽게 변함 → CLS가 증가할 수 있음. viewport 설정 및 font-size 조정으로 안정적인 레이아웃 유지 가능
First Input Delay (FID) or Interaction to Next Paint (INP) | 확대 현상이 발생하면 사용자 입력이 예상과 다르게 처리되어 인터랙션 지연처럼 느껴질 수 있음. 키보드 인터랙션 안정성은 이 지표에 간접 영향
Total Blocking Time (TBT) | UI 확대로 인해 메인스레드가 과도하게 리렌더링될 경우 blocking time 증가 → 확대 방지는 이러한 불필요한 reflow를 줄여 TBT 감소에 기여할 수 있음


<!-- notionvc: 6039bcf5-2447-48f9-85b9-1d6f5a0b6c8d -->

<br>

---

<br>


### 3. 공통 에러 유틸 함수 개선 및 logger.ts 도입
- [ ] #23 
- 개별 페이지 및 컴포넌트 내 중복된 catch 블록 정리, 공통 유틸 함수 기반 처리로 통일
- logger.ts를 활용한 디버깅 로그 개선 → console.log, console.error 제거
- Toast 메시지는 사용자 UX 중심으로 최소화하고, 내부 디버깅은 logError()로 위임
 <br>
<li><strong>성능 측정 지표:</strong></li> 에러 핸들링 구조 개선이 직접적으로 반영되는 성능 지표가 없어 측정 어려울 것으로 예상 <br><br>
    
→ 에러는 정상 흐름이 아니기 때문에 Lighthouse의 주요 측정 루트에서 거의 발생하지 않고 콘솔 로그나 토스트 출력은 일반적으로 메인스레드에 큰 부하를 주지 않음

<br>

---

<br>


### 4. SSR 기반 유저 상태 라우팅 분기 처리
- [ ] #24 
- 기존 클라이언트 사이드 라우팅(router.replace(), useEffect) 제거
- 서버 기반 유저 상태 판별 로직을 middleware.ts 또는 layout.tsx에 통합
- 프론트는 단순 렌더링 책임만 가지도록 개선하여 화면 깜빡임 방지
- 인증 흐름 관련 유저 상태는 SSR 시점에서 fetch 또는 쿠키 기반으로 처리
 <br>
<ul>
<li><strong>성능 측정 지표:</strong></li>
</ul>

지표 | 이유 설명
-- | --
Time to First Byte (TTFB) | 클라이언트에서 유저 상태를 fetch하지 않고 서버에서 분기 처리하면, 응답 시작까지의 시간(TTFB)이 더 빠르게 도달할 수 있음
First Contentful Paint (FCP) | 서버에서 즉시 올바른 페이지로 분기되면, 잘못된 화면 → 재전환 흐름 없이 즉시 유효한 화면을 보여줄 수 있어 FCP 개선
Cumulative Layout Shift (CLS) | 로그인 직후 잘못된 페이지가 잠깐 보였다가 리다이렉트되는 구조는 CLS 상승 요인이 되므로, SSR 분기로 방지 가능
JavaScript execution time | 클라이언트에서 유저 상태를 판별하고 라우팅을 처리하던 JS 코드가 제거되므로, 클라이언트 JS 실행량이 감소할 수 있음
Redirect chains (Lighthouse 내부 항목) | 서버 측 분기로 올바른 목적지에 즉시 도달하면 클라이언트 리다이렉트 횟수를 줄여 redirect chain 최적화 가능


<ul>
<li><code>/login</code> → <code>/onboarding</code> or <code>/login</code> → <code>/tuning</code> 흐름에서 성능 비교 예정</li>
<li><strong>TTFB, CLS, redirect</strong>, <strong>FCP</strong>에서는 큰 차이가 있을 것으로 예상</li>
</ul>
<!-- notionvc: dc51cc01-86a8-4960-b6b5-89e5903742d6 -->

<br>

---

<br>


### 5. App Router 구조 개선 및 SSR/RSC 적용 리팩토링
- [ ] #25
- 모든 페이지에서 use client 선언 여부 재점검 → 서버 컴포넌트로 전환 가능한 부분 분리
- getTuningUser() 등 fetch 함수는 서버 컴포넌트 또는 layout.tsx, page.tsx 상단에서 SSR로 처리
- 메타데이터가 필요한 페이지는 generateMetadata()로 SEO 대응
- 컴포넌트 내부 fetch 및 useEffect 중심 로직 제거 → 페이지 로딩 성능 개선
- TanStack Query 사용 시에도 prefetch나 dehydrated state 고려
 <br>
<ul>
<li><strong>성능 측정 지표:</strong></li>
</ul>

지표 | 이유 설명
-- | --
Time to Interactive (TTI) | 클라이언트에서 실행되는 JS가 줄어들고, 서버에서 미리 처리된 HTML을 내려주기 때문에 전체 상호작용 가능 시점이 빨라질 수 있음
First Contentful Paint (FCP) | 서버에서 렌더링된 콘텐츠가 곧바로 전달되므로, 클라이언트 JS 실행/데이터 fetch로 인한 지연 없이 초기 렌더링 가능
Total Blocking Time (TBT) | 클라이언트 컴포넌트가 줄어들고 useEffect가 제거되면 JS parsing/실행/렌더링 블로킹 시간이 감소
JavaScript execution time | 클라이언트에서 fetch하거나 불필요하게 hydrate되던 컴포넌트 제거로 JS 실행량 감소
Largest Contentful Paint (LCP) | 메인 콘텐츠를 서버에서 렌더링해서 내려줄 수 있기 때문에 LCP 시점이 빨라질 수 있음
Unused JavaScript | 서버에서 처리되는 로직이 많아지면 번들 크기가 줄어들어 이 지표가 개선될 수 있음


<ul>
<li><strong>서버 컴포넌트로 전환할 페이지 중 리팩토링 전후 동일한 페이지 경로 기준</strong>으로 성능 비교 예정</li>
<li>DevTools Performance 탭에서 JS execution breakdown, blocking time, layout shift도 함께 분석 예정</li>
</ul>
<!-- notionvc: de825c79-cba0-4202-8b6e-6649444f8656 -->

---

### 📝 QA 기반 수정된 항목
[**QA 개선사항 확인하기**](https://bow-paneer-a5c.notion.site/QA-1f4085e8cfb580528be9f048f2eacfa2)
[**노션에서 확인하기**](https://bow-paneer-a5c.notion.site/FE-4-200085e8cfb580c4a266d324f60ba522)

<h2>📚 폴더 구조</h2>
<pre><code class="language-markdown">├── public                           # 정적 파일 (이미지, 아이콘, 서비스 워커 등)
│   ├── icons                        # 아이콘 이미지
│   ├── images                       # 기타 이미지
│   └── service-worker.js           # PWA용 서비스 워커
├── src                              # 앱의 핵심 코드
│   ├── app                          # 페이지 및 라우팅
│   ├── components                   # UI 컴포넌트
│   ├── constants                    # 상수, enum
│   ├── fonts                        # 웹폰트 파일
│   ├── hooks                        # 커스텀 훅
│   ├── lib                          # API, 유틸 함수
│   ├── services                     # 서비스 로직
│   ├── stores                       # 상태 관리 (Zustand)
│   ├── styles                       # 전역 스타일
│   ├── types                        # 타입 정의
│   └── utils                        # 공통 함수
├── tailwind.config.ts              # Tailwind 설정
├── tsconfig.json                   # TypeScript 설정
└── tsconfig.tsbuildinfo            # TypeScript 빌드 캐시 (자동 생성)
</code></pre>
<ul>
<li>UI, 상태, 로직, 타입 등 도메인별로 명확히 분리하여 유지보수성과 확장성을 고려해 관심사를 분리함</li>
<li><code>app/</code> 디렉토리를 중심으로 파일 기반 라우팅을 적극 활용해 <strong>Next.js App Router 최적화</strong></li>
<li>재사용 가능한 코드(컴포넌트, 훅, 유틸)등 공통적으로 사용되면 별도의 파일로 관리하여 중복 최소화</li>
<li>모든 API 응답 및 프론트-백 간 인터페이스는 <code>types/</code>를 통해 명시해 <strong>Type Safety</strong>를 챙김</li>
</ul>
<hr>
<h2><strong>📱 반응형 디자인 지원 전략</strong></h2>
<ul>
<li>
<p><strong>모바일 퍼스트 접근</strong></p>
<ul>
<li>웹 기반 사이트이지만 전체 사용자 경험의 중심이 모바일 환경이므로, <strong>Tailwind CSS</strong>의 기본 breakpoints(sm, md, lg, xl, 2xl)를 활용하여 <strong>모바일 우선 설계</strong>를 기본으로 한다.</li>
<li>웹 화면에서는 430px을 기본으로 한 반응형 모바일 레이아웃을 우선 구성하고, 이후 모바일 기기부터 데스크탑까지 점진적으로 확장하는 방식으로 구현한다.</li>
</ul>
</li>
<li>
<p><strong>UX 중심 레이아웃 구성</strong></p>
<ul>
<li>핵심 콘텐츠(프로필 카드, 채팅창 등)는 <strong>flex</strong>와 <strong>grid</strong>를 적절히 조합하여 <strong>중앙 정렬</strong>, <strong>비율 기반 정렬</strong>, <strong>스크롤 가능 영역 분리</strong>를 통해 유연하게 구성한다.</li>
<li>키보드가 올라올 때에도 버튼이나 입력창이 가려지지 않도록 <code>safe-area-inset</code>과 <code>scrollIntoView()</code>등을 고려한 설계를 적용한다.</li>
</ul>
</li>
<li>
<p><strong>iOS 및 브라우저 호환 대응</strong></p>
<ul>
<li>iOS의 입력 시 확대되는 현상을 방지하기 위해 <code>&lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no&quot;&gt;</code> 설정한다.</li>
<li>Safari, Chrome 등 다양한 모바일 브라우저에서도 일관된 스타일을 제공하기 위해 <strong>노치 영역 고려 (env(safe-area-inset-*))</strong>, 버튼 크기 확대, 폰트 크기 최소화 기준 등을 명확히 설정한다.</li>
</ul>
</li>
<li>
<p><strong>모바일 터치 인터랙션 최적화</strong></p>
<ul>
<li>버튼 및 클릭 가능한 영역은 최소 48px 이상으로 구성하여 <strong>터치 정확도</strong>를 높이고, hover 대신 active, focus-visible 스타일 중심으로 피드백을 제공한다.</li>
<li>빠르게 반응하는 <strong>로딩 스피너</strong>, <strong>토스트 피드백</strong>, <strong>로딩 스켈레톤</strong> 등을 통해 저사양 기기에서도 원활한 UX를 제공한다.</li>
</ul>
</li>
</ul>
<hr>
<h2><strong>🧹 Lint 및 Formatting</strong></h2>
<blockquote>
<p><strong>코드 스타일의 일관성은 협업의 기본이자 유지보수성과 가독성의 핵심이기 때문에,</strong> ESLint, Prettier, lint-staged, husky를 조합하여 코드 품질과 일관성을 자동으로 보장하도록 제한을 적용한다.</p>
</blockquote>
<h3><strong>1) Prettier: 코드 포맷팅 자동화</strong></h3>
<p>코드를 저장할 때 자동 포맷팅되며, <code>tailwind-merge</code>, <code>prettier-plugin-tailwindcss</code>를 함께 사용하여 <strong>Tailwind 클래스 자동 정렬</strong>까지 처리한다.</p>
<pre><code class="language-jsx">// .prettierrc
{
  &quot;semi&quot;: true,                         // 세미콜론 사용
  &quot;singleQuote&quot;: true,                 // 작은따옴표 사용
  &quot;printWidth&quot;: 100,                   // 한 줄 최대 길이
  &quot;tabWidth&quot;: 2,                       // 들여쓰기 간격
  &quot;trailingComma&quot;: &quot;all&quot;,             // 마지막 쉼표 유지
  &quot;plugins&quot;: [&quot;prettier-plugin-tailwindcss&quot;]
}
</code></pre>
<p><strong>Tailwind 정렬 전 → 후</strong></p>
<pre><code class="language-jsx">// before
&lt;div className=&quot;bg-white px-4 text-center py-2 rounded-md shadow-md text-sm&quot; /&gt;

// after
&lt;div className=&quot;rounded-md bg-white px-4 py-2 text-center text-sm shadow-md&quot; /&gt;
</code></pre>
<h3><strong>2) ESLint: 코드 품질 검사 및 버그 예방</strong></h3>
<ul>
<li>Next.js의 권장 설정(<code>next/core-web-vitals</code>, <code>next/typescript</code>)에 <code>@typescript-eslint</code>, <code>prettier</code> 플러그인을 조합하여 사용한다</li>
<li><strong>불필요한 콘솔 로그</strong>, <strong>사용되지 않는 변수</strong> 등을 사전에 감지하여 실수를 줄인다.</li>
<li><code>eslint.config.mjs</code>는 <strong>Next.js v15+ 환경에 맞춘 Flat Config 방식</strong>으로 작성되어 있으며, TypeScript와 Prettier, React 관련 권장 규칙이 포함되어 있다.</li>
</ul>
<pre><code class="language-jsx">// eslint.config.mjs
const eslintConfig = [
  ...compat.extends(
    'next/core-web-vitals',
    'next/typescript',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ),
  {
    rules: {
      'react/react-in-jsx-scope': 'off',                        
      '@typescript-eslint/no-unused-vars': 'warn',     // 미사용 변수 경고
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      'no-console': 'warn',    // console은 개발 중 허용
    },
  },
];
</code></pre>
<h3><strong>3) 자동화: 커밋 전 코드 검사 &amp; 포맷</strong></h3>
<ul>
<li><code>husky</code>와 <code>lint-staged</code>를 사용하여 커밋 전 아래 작업들이 자동 실행된다.</li>
<li>v1부터 배포되는 프로젝트 특성상 머지 후 CI/CD에서 배포를 실패하여 롤백을 하는 경우가 발생한 적이 있었는데, 실수로 스타일을 맞추지 않거나 ESLint 오류가 난 코드를 커밋하지 않도록 <strong>사전에 방지한다.</strong></li>
</ul>
<pre><code class="language-jsx">// lint-staged 설정 예시 (package.json 내부에 추가)
&quot;lint-staged&quot;: {
  &quot;**/*.{ts,tsx}&quot;: [
    &quot;eslint --fix&quot;,
    &quot;prettier --write&quot;
  ]
},
&quot;husky&quot;: {
  &quot;hooks&quot;: {
    &quot;pre-commit&quot;: &quot;lint-staged&quot;
  }
}
</code></pre>
<p>&lt;aside&gt;
📖</p>
<h3>기대 효과</h3>
<ul>
<li><code>Prettier</code> 설정뿐만 아니라 <code>eslint.config.mjs</code>를 직접 구성해보며 <strong>Next.js 최신 버전의 Flat Config 방식을 학습</strong>하고 적용하는 경험한다.</li>
<li>Husky와 lint-staged의 CI-like 자동화를 도입하면서, <strong>코드 리뷰 품질 향상 → 로직 중심 리뷰</strong>로 연결되도록 흐름을 개선한다.
&lt;/aside&gt;</li>
</ul>
<hr>
<h2><strong>📐 코드 컨벤션 (Code Conventions)</strong></h2>
<blockquote>
<p>우리 프로젝트는 <strong>가독성과 일관성을 최우선</strong>으로 두며, 아래의 컨벤션을 바탕으로 코드를 작성한다.
모든 개발자가 코드를 쉽게 이해하고 유지보수할 수 있도록, <strong>명확한 구조와 표현</strong>을 지향한다.</p>
</blockquote>

구분 | 규칙 | 예시
-- | -- | --
컴포넌트 | PascalCase | UserCard.tsx, LoginForm.tsx
훅 | camelCase (use*) | useScroll.ts, useModal.ts
파일 | kebab-case | index.tsx, post-item.tsx
디렉토리 | kebab-case | user-profile/, channel-room/


<p><strong>Chrome 기반 브라우저에 최적화</strong>되어 있으며, 핵심 기능은 WebKit 기반 브라우저(Safari)에서도 동일하게 동작하도록 검증한다.</p>
<hr>
<h3><strong>📱 실제 테스트 환경</strong></h3>
<ul>
<li>크로스 브라우징 테스트는 주기적으로 다음 환경에서 수행한다.
<ul>
<li><strong>macOS + Chrome / Safari 최신</strong></li>
<li><strong>Windows + Chrome / Edge</strong></li>
<li><strong>iPhone 13 (iOS 15) + Safari</strong></li>
<li><strong>Galaxy S21 (Android 13) + Chrome</strong></li>
</ul>
</li>
</ul>
<hr>
<h2><strong>🔧 Polyfill 전략</strong></h2>
<p><a href="https://toss.tech/article/smart-polyfills">https://toss.tech/article/smart-polyfills</a></p>
<blockquote>
<p>우리 프로젝트는 <strong>모바일 우선</strong>, <strong>최신 브라우저 중심(Chrome, Safari, Edge Chromium 등)</strong> 환경을 기본으로 하며, <strong>성능 최적화를 위해 필요한 Polyfill만 조건부로 적용한다.</strong></p>
</blockquote>
<h3><strong>1) 기본 전략: 최신 브라우저 + SWC 의존</strong></h3>
<ul>
<li>Next.js 15.3 + SWC 컴파일러를 활용하여 ??, ?., class fields 등 최신 JS 문법을 자동으로 트랜스파일</li>
<li>Babel을 따로 사용하지 않으며, core-js도 기본적으로 import하지 않음</li>
</ul>
<h3><strong>2) 필요할 경우 수동 Polyfill 적용</strong></h3>
<ul>
<li>구형 Safari나 Android WebView에서 오류가 발생할 경우, 직접 필요한 모듈만 import하여 대응한다.</li>
<li>최신 문법은 Next.js와 SWC가 자동으로 처리하며, 필요한 경우 직접 core-js, whatwg-fetch 등의 모듈을 import하여 대응한다.</li>
</ul>
<pre><code class="language-jsx">// ex) Array.prototype.at 구버전 대응
if (!Array.prototype.at) {
  Array.prototype.at = function (index) {
    return index &lt; 0 ? this[this.length + index] : this[index];
  };
}
</code></pre>
<hr>
<h3><strong>🚀 조건부 로딩 전략</strong></h3>
<p>구형 브라우저에서만 필요한 코드일 경우, <code>dynamic import()</code> 또는 <code>next/dynamic</code>을 통해 <strong>선택적으로 로드한다.</strong></p>
<pre><code class="language-jsx">// SSR 비활성화가 필요한 클라이언트 전용 컴포넌트 예시
const NoSSRComponent = dynamic(() =&gt; import('./MyComponent'), { ssr: false });
</code></pre>
<hr>
<h2><strong>🔎 SEO 전략</strong></h2>
<blockquote>
<p>우리 프로젝트는 검색 노출과 소셜 공유 시 콘텐츠가 잘 표현될 수 있도록, <strong>SSR 기반 페이지 구성과 메타태그 관리</strong>를 중심으로 SEO를 최적화한다.</p>
</blockquote>
<h3><strong>1) 메타 태그 관리</strong></h3>
<ul>
<li><code>next/head</code> 또는 App Router의 <code>generateMetadata()</code> 함수로 페이지별 <code>&lt;title&gt;</code> 및 <code>&lt;meta name=&quot;description&quot;&gt;</code> 설정</li>
</ul>
<pre><code class="language-jsx">export const metadata = {
  title: '우리 서비스 - 소개',
  description: '관심사 기반 소셜 매칭 서비스, TUNING을 소개합니다.',
  openGraph: {
    title: '우리 서비스 - 소개',
    description: '당신에게 꼭 맞는 연결을 찾아보세요.',
    images: ['/og-image.png'],
  },
  twitter: {
    card: 'summary_large_image',
    title: '우리 서비스 - 소개',
    description: '관심사 기반 소셜 매칭 서비스',
    images: ['/twitter-image.png'],
  },
};
</code></pre>
<h3><strong>2) PWA &amp; 접근성 대응</strong></h3>
<ul>
<li><code>/public/manifest.json</code> 설정으로 PWA 메타태그 (theme-color, icons, start_url 등) 제공</li>
<li>다양한 디바이스에서 시각적으로 구분 가능한 <code>favicon</code> 설정</li>
</ul>
<h3><strong>3) SSR 기반 콘텐츠 노출</strong></h3>
<ul>
<li>Next.js App Router의 <strong>서버 컴포넌트 기반 SSR</strong>을 활용해 크롤링 가능한 페이지 우선 구성</li>
<li>실제 콘텐츠가 있는 경로(/, /about, /signup, /profile)는 <strong>SPA가 SSR로 제공</strong>하여 검색 엔진에 노출</li>
</ul>
<hr>
<h2><strong>🧪 테스트 전략</strong></h2>
<blockquote>
<p>튜닝 서비스의 <strong>신뢰성 높은 사용자 경험 제공</strong>을 위해, 핵심 기능 중심의 테스트부터 점진적으로 커버리지를 확장한다. 단위 테스트부터 E2E 테스트까지 <strong>실행 환경에 맞는 도구를 선택해 구성</strong>하며, 사용자 관점의 에러 핸들링도 함께 대응힌다.</p>
</blockquote>
<h3><strong>1) 단위 테스트 (Unit Testing)</strong></h3>
<ul>
<li>도구: <a href="https://jestjs.io/">Jest</a> + <a href="https://testing-library.com/docs/react-testing-library/intro/">React Testing Library</a></li>
<li>목적: <strong>컴포넌트 UI 동작</strong>, <strong>상태 변화</strong>, <strong>핸들러 호출 여부</strong> 확인</li>
<li>접근 방식:
<ul>
<li>사용자 시나리오 기반 (screen.getByText, fireEvent.click)</li>
<li>Mock 함수 활용 (jest.fn(), vi.fn() 등)</li>
<li>Zustand Store mocking 시 zustand/middleware 대체 or resetAllWhenTestsDone() 적용</li>
</ul>
</li>
</ul>
<pre><code class="language-jsx">// ex) Button 컴포넌트 테스트
import { render, screen, fireEvent } from '@testing-library/react';
import Button from '@/components/common/Button';

test('버튼 클릭 시 콜백 함수가 호출된다', () =&gt; {
  const onClick = jest.fn();
  render(&lt;Button onClick={onClick}&gt;클릭&lt;/Button&gt;);
  fireEvent.click(screen.getByText('클릭'));
  expect(onClick).toHaveBeenCalled();
});
</code></pre>
<h3><strong>2) E2E 테스트 (End-to-End Testing)</strong></h3>
<ul>
<li>도구: <a href="https://playwright.dev/">Playwright</a> 또는 <a href="https://www.cypress.io/">Cypress</a></li>
<li>목적: <strong>회원가입 / 로그인 / 매칭 / 채팅 흐름</strong> 등 실제 사용자 흐름 전체 확인</li>
<li>계획:
<ul>
<li>MVP 이후 <strong>Playwright 도입 예정</strong></li>
<li>GitHub Actions 기반 자동 테스트도 구성 고려</li>
</ul>
</li>
</ul>
<pre><code class="language-jsx">// ex) Playwright를 활용한 로그인 테스트
test('로그인 성공 후 메인 화면으로 이동한다', async ({ page }) =&gt; {
  await page.goto('/login');
  await page.fill('#email', 'test@test.com');
  await page.fill('#password', 'password');
  await page.click('button[type=&quot;submit&quot;]');
  await expect(page).toHaveURL('/home');
});
</code></pre>
<h3><strong>3) 테스트 커버리지 정책</strong></h3>
<ul>
<li>우선순위: <strong>온보딩 흐름</strong>, <strong>프로필 수정</strong>, <strong>매칭/시그널 로직</strong> 중심</li>
<li>테스트 우선 대상:
<ul>
<li>사용자 입력/폼 검증</li>
<li>조건부 렌더링 로직</li>
<li>관심사 선택 및 상태 저장 로직</li>
</ul>
</li>
<li>추후 CI 도입 시, --coverage 옵션으로 테스트 누락 체크</li>
</ul>
<h3><strong>4) 에러 대응: Error Boundary 적용</strong></h3>
<ul>
<li>예상치 못한 컴포넌트 오류 시에도 앱 전체가 죽지 않도록 ErrorBoundary 컴포넌트를 적용</li>
<li>fallback UI를 통해 사용자에게 피드백 제공</li>
</ul>
<pre><code class="language-jsx">class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return &lt;p&gt;문제가 발생했습니다. 다시 시도해주세요.&lt;/p&gt;;
    }
    return this.props.children;
  }
}
</code></pre>
<!-- notionvc: 0c75fceb-87bb-4977-9b74-0648a4a44159 -->## 📚 폴더 구조

```markdown
├── public                           # 정적 파일 (이미지, 아이콘, 서비스 워커 등)
│   ├── icons                        # 아이콘 이미지
│   ├── images                       # 기타 이미지
│   └── service-worker.js           # PWA용 서비스 워커
├── src                              # 앱의 핵심 코드
│   ├── app                          # 페이지 및 라우팅
│   ├── components                   # UI 컴포넌트
│   ├── constants                    # 상수, enum
│   ├── fonts                        # 웹폰트 파일
│   ├── hooks                        # 커스텀 훅
│   ├── lib                          # API, 유틸 함수
│   ├── services                     # 서비스 로직
│   ├── stores                       # 상태 관리 (Zustand)
│   ├── styles                       # 전역 스타일
│   ├── types                        # 타입 정의
│   └── utils                        # 공통 함수
├── tailwind.config.ts              # Tailwind 설정
├── tsconfig.json                   # TypeScript 설정
└── tsconfig.tsbuildinfo            # TypeScript 빌드 캐시 (자동 생성)
```

- UI, 상태, 로직, 타입 등 도메인별로 명확히 분리하여 유지보수성과 확장성을 고려해 관심사를 분리함
- `app/` 디렉토리를 중심으로 파일 기반 라우팅을 적극 활용해 **Next.js App Router 최적화**
- 재사용 가능한 코드(컴포넌트, 훅, 유틸)등 공통적으로 사용되면 별도의 파일로 관리하여 중복 최소화
- 모든 API 응답 및 프론트-백 간 인터페이스는 `types/`를 통해 명시해 **Type Safety**를 챙김

---

## **📱 반응형 디자인 지원 전략**

- **모바일 퍼스트 접근**
    - 웹 기반 사이트이지만 전체 사용자 경험의 중심이 모바일 환경이므로, **Tailwind CSS**의 기본 breakpoints(sm, md, lg, xl, 2xl)를 활용하여 **모바일 우선 설계**를 기본으로 한다.
    - 웹 화면에서는 430px을 기본으로 한 반응형 모바일 레이아웃을 우선 구성하고, 이후 모바일 기기부터 데스크탑까지 점진적으로 확장하는 방식으로 구현한다.
    
- **UX 중심 레이아웃 구성**
    - 핵심 콘텐츠(프로필 카드, 채팅창 등)는 **flex**와 **grid**를 적절히 조합하여 **중앙 정렬**, **비율 기반 정렬**, **스크롤 가능 영역 분리**를 통해 유연하게 구성한다.
    - 키보드가 올라올 때에도 버튼이나 입력창이 가려지지 않도록 `safe-area-inset`과 `scrollIntoView()`등을 고려한 설계를 적용한다.
    
- **iOS 및 브라우저 호환 대응**
    - iOS의 입력 시 확대되는 현상을 방지하기 위해 `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">` 설정한다.
    - Safari, Chrome 등 다양한 모바일 브라우저에서도 일관된 스타일을 제공하기 위해 **노치 영역 고려 (env(safe-area-inset-*))**, 버튼 크기 확대, 폰트 크기 최소화 기준 등을 명확히 설정한다.
    
- **모바일 터치 인터랙션 최적화**
    - 버튼 및 클릭 가능한 영역은 최소 48px 이상으로 구성하여 **터치 정확도**를 높이고, hover 대신 active, focus-visible 스타일 중심으로 피드백을 제공한다.
    - 빠르게 반응하는 **로딩 스피너**, **토스트 피드백**, **로딩 스켈레톤** 등을 통해 저사양 기기에서도 원활한 UX를 제공한다.

---

## **🧹 Lint 및 Formatting**

> **코드 스타일의 일관성은 협업의 기본이자 유지보수성과 가독성의 핵심이기 때문에,** ESLint, Prettier, lint-staged, husky를 조합하여 코드 품질과 일관성을 자동으로 보장하도록 제한을 적용한다.
> 

### **1) Prettier: 코드 포맷팅 자동화**

코드를 저장할 때 자동 포맷팅되며, `tailwind-merge`, `prettier-plugin-tailwindcss`를 함께 사용하여 **Tailwind 클래스 자동 정렬**까지 처리한다.

```jsx
// .prettierrc
{
  "semi": true,                         // 세미콜론 사용
  "singleQuote": true,                 // 작은따옴표 사용
  "printWidth": 100,                   // 한 줄 최대 길이
  "tabWidth": 2,                       // 들여쓰기 간격
  "trailingComma": "all",             // 마지막 쉼표 유지
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

**Tailwind 정렬 전 → 후**

```jsx
// before
<div className="bg-white px-4 text-center py-2 rounded-md shadow-md text-sm" />

// after
<div className="rounded-md bg-white px-4 py-2 text-center text-sm shadow-md" />
```

### **2) ESLint: 코드 품질 검사 및 버그 예방**

- Next.js의 권장 설정(`next/core-web-vitals`, `next/typescript`)에 `@typescript-eslint`, `prettier` 플러그인을 조합하여 사용한다.
- **불필요한 콘솔 로그**, **사용되지 않는 변수** 등을 사전에 감지하여 실수를 줄인다.
- `eslint.config.mjs`는 **Next.js v15+ 환경에 맞춘 Flat Config 방식**으로 작성되어 있으며, TypeScript와 Prettier, React 관련 권장 규칙이 포함되어 있다.

```jsx
// eslint.config.mjs
const eslintConfig = [
  ...compat.extends(
    'next/core-web-vitals',
    'next/typescript',
    'plugin:@typescript-eslint/recommended',
    'prettier',
  ),
  {
    rules: {
      'react/react-in-jsx-scope': 'off',                        
      '@typescript-eslint/no-unused-vars': 'warn',     // 미사용 변수 경고
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      'no-console': 'warn',    // console은 개발 중 허용
    },
  },
];
```

### **3) 자동화: 커밋 전 코드 검사 & 포맷**

- `husky`와 `lint-staged`를 사용하여 커밋 전 아래 작업들이 자동 실행된다.
- v1부터 배포되는 프로젝트 특성상 머지 후 CI/CD에서 배포를 실패하여 롤백을 하는 경우가 발생한 적이 있었는데, 실수로 스타일을 맞추지 않거나 ESLint 오류가 난 코드를 커밋하지 않도록 **사전에 방지한다.**

```jsx
// lint-staged 설정 예시 (package.json 내부에 추가)
"lint-staged": {
  "**/*.{ts,tsx}": [
    "eslint --fix",
    "prettier --write"
  ]
},
"husky": {
  "hooks": {
    "pre-commit": "lint-staged"
  }
}
```

<aside>


### 📖 기대 효과

- `Prettier` 설정뿐만 아니라 `eslint.config.mjs`를 직접 구성해보며 **Next.js 최신 버전의 Flat Config 방식을 학습**하고 적용하는 경험을 한다.
- Husky와 lint-staged의 CI-like 자동화를 도입하면서, **코드 리뷰 품질 향상 → 로직 중심 리뷰**로 연결되도록 흐름을 개선한다.
</aside>

---

## **📐 코드 컨벤션 (Code Conventions)**

> 우리 프로젝트는 **가독성과 일관성을 최우선**으로 두며, 아래의 컨벤션을 바탕으로 코드를 작성한다.
모든 개발자가 코드를 쉽게 이해하고 유지보수할 수 있도록, **명확한 구조와 표현**을 지향한다.
> 

| **구분** | **규칙** | **예시** |
| --- | --- | --- |
| 컴포넌트 | PascalCase | UserCard.tsx, LoginForm.tsx |
| 훅 | camelCase (use*) | useScroll.ts, useModal.ts |
| 파일 | kebab-case | index.tsx, post-item.tsx |
| 디렉토리 | kebab-case | user-profile/, channel-room/ |

> 💡 **페이지 컴포넌트는 `page.tsx`, `layout.tsx`로 명명하며 `/app/` 구조를 따른다.**
> 

### **1) 컴포넌트 구성 순서**

**import → constant → props → state → useEffect → event → render** 순서로 작성한다.

예시 코드)

```jsx
import { useEffect, useState } from 'react';
import { useModal } from '@/hooks/useModal';

interface Props {
userId: string;
}

export default function UserCard({ userId }: Props) {
const [user, setUser] = useState<User | null>(null);
const { openModal } = useModal();

useEffect(() => {
// 사용자 정보 가져오기
}, [userId]);

const handleClick = () => openModal();

return <div onClick={handleClick}>사용자 카드</div>;
}
```

### 2) **JSX 스타일**

- self-closing 가능한 태그는 `/>`로 닫는다.
- className은 tailwind 기준 **논리적 순서**로 배치 (→ Prettier plugin 사용)
- JSX 내 속성은 줄 바꿈 시 정렬

```jsx
// ✅ Good
<Button
  type="submit"
  className="w-full rounded-md bg-primary px-4 py-2 text-white"
/>

// ❌ Bad
<Button className="text-white px-4 bg-primary py-2 w-full rounded-md" type="submit"></Button>
```

### 3) **타입스크립트 타입 정의**

- 타입은 interface 우선, 유니언이 필요한 경우 type
- 전역 타입은 /types 디렉토리에 정의하고 import

```jsx
// type: 유니언이나 타입 유추에 유리
export type Gender = 'MALE' | 'FEMALE';

// interface: 객체 구조 정의
export interface User {
  id: string;
  nickname: string;
  email: string;
}
```

### 3) **타입스크립트 타입 정의**

- 타입은 interface 우선, 유니언이 필요한 경우 type
- 전역 타입은 /types 디렉토리에 정의하고 import

```jsx
// ✅ type: 유니언이나 타입 유추에 유리
export type Gender = 'MALE' | 'FEMALE';

// ✅ interface: 객체 구조 정의
export interface User {
  id: string;
  nickname: string;
  email: string;
}
```

---

## **🌍 지원 브라우저 범위**

> 우리 프로젝트는 **모바일 사용자 중심의 서비스**로서, 다양한 브라우저 환경에서도 안정적으로 작동할 수 있도록 아래와 같은 범위를 지원한다.
> 

| **플랫폼** | **브라우저** | **최소 지원 버전** |
| --- | --- | --- |
| Windows/macOS | Chrome | 최신 2버전 |
| Windows/macOS | Edge (Chromium 기반) | 최신 2버전 |
| macOS | Safari | v14 이상 |
| Android | Chrome (WebView 포함) | Android 9 이상 |
| iOS | Safari (기본 브라우저) | iOS 14 이상 |

**Chrome 기반 브라우저에 최적화**되어 있으며, 핵심 기능은 WebKit 기반 브라우저(Safari)에서도 동일하게 동작하도록 검증한다.

---

### **📱 실제 테스트 환경**

- 크로스 브라우징 테스트는 주기적으로 다음 환경에서 수행한다.
    - **macOS + Chrome / Safari 최신**
    - **Windows + Chrome / Edge**
    - **iPhone 13 (iOS 15) + Safari**
    - **Galaxy S21 (Android 13) + Chrome**

---

## **🔧 Polyfill 전략**

https://toss.tech/article/smart-polyfills

> 우리 프로젝트는 **모바일 우선**, **최신 브라우저 중심(Chrome, Safari, Edge Chromium 등)** 환경을 기본으로 하며, **성능 최적화를 위해 필요한 Polyfill만 조건부로 적용한다.**
> 

### **1) 기본 전략: 최신 브라우저 + SWC 의존**

- Next.js 15.3 + SWC 컴파일러를 활용하여 ??, ?., class fields 등 최신 JS 문법을 자동으로 트랜스파일
- Babel을 따로 사용하지 않으며, core-js도 기본적으로 import하지 않음

### **2) 필요할 경우 수동 Polyfill 적용**

- 구형 Safari나 Android WebView에서 오류가 발생할 경우, 직접 필요한 모듈만 import하여 대응한다.
- 최신 문법은 Next.js와 SWC가 자동으로 처리하며, 필요한 경우 직접 core-js, whatwg-fetch 등의 모듈을 import하여 대응한다.

```jsx
// 예: Array.prototype.at 구버전 대응
if (!Array.prototype.at) {
  Array.prototype.at = function (index) {
    return index < 0 ? this[this.length + index] : this[index];
  };
}
```

---

### **🚀 조건부 로딩 전략**

구형 브라우저에서만 필요한 코드일 경우, `dynamic import()` 또는 `next/dynamic`을 통해 **선택적으로 로드한다.**

```jsx
// SSR 비활성화가 필요한 클라이언트 전용 컴포넌트 예시
const NoSSRComponent = dynamic(() => import('./MyComponent'), { ssr: false });
```

---

## **🔎 SEO 전략**

> 우리 프로젝트는 검색 노출과 소셜 공유 시 콘텐츠가 잘 표현될 수 있도록, **SSR 기반 페이지 구성과 메타태그 관리**를 중심으로 SEO를 최적화한다.
> 

### **1) 메타 태그 관리**

- `next/head` 또는 App Router의 `generateMetadata()` 함수로 페이지별 `<title>` 및 `<meta name="description">` 설정

```jsx
export const metadata = {
  title: '우리 서비스 - 소개',
  description: '관심사 기반 소셜 매칭 서비스, TUNING을 소개합니다.',
  openGraph: {
    title: '우리 서비스 - 소개',
    description: '당신에게 꼭 맞는 연결을 찾아보세요.',
    images: ['/og-image.png'],
  },
  twitter: {
    card: 'summary_large_image',
    title: '우리 서비스 - 소개',
    description: '관심사 기반 소셜 매칭 서비스',
    images: ['/twitter-image.png'],
  },
};
```

### **2) PWA & 접근성 대응**

- `/public/manifest.json` 설정으로 PWA 메타태그 (theme-color, icons, start_url 등) 제공
- 다양한 디바이스에서 시각적으로 구분 가능한 `favicon` 설정

### **3) SSR 기반 콘텐츠 노출**

- Next.js App Router의 **서버 컴포넌트 기반 SSR**을 활용해 크롤링 가능한 페이지 우선 구성
- 실제 콘텐츠가 있는 경로(/, /about, /signup, /profile)는 **SPA가 SSR로 제공**하여 검색 엔진에 노출

---

## **🧪 테스트 전략**

> 튜닝 서비스의 **신뢰성 높은 사용자 경험 제공**을 위해, 핵심 기능 중심의 테스트부터 점진적으로 커버리지를 확장한다. 단위 테스트부터 E2E 테스트까지 **실행 환경에 맞는 도구를 선택해 구성**하며, 사용자 관점의 에러 핸들링도 함께 대응힌다.
> 

### **1) 단위 테스트 (Unit Testing)**

- 도구: [[Jest](https://jestjs.io/)](https://jestjs.io/) + [[React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)](https://testing-library.com/docs/react-testing-library/intro/)
- 목적: **컴포넌트 UI 동작**, **상태 변화**, **핸들러 호출 여부** 확인
- 접근 방식:
    - 사용자 시나리오 기반 (screen.getByText, fireEvent.click)
    - Mock 함수 활용 (jest.fn(), vi.fn() 등)
    - Zustand Store mocking 시 zustand/middleware 대체 or resetAllWhenTestsDone() 적용

```jsx
// ex) Button 컴포넌트 테스트
import { render, screen, fireEvent } from '@testing-library/react';
import Button from '@/components/common/Button';

test('버튼 클릭 시 콜백 함수가 호출된다', () => {
  const onClick = jest.fn();
  render(<Button onClick={onClick}>클릭</Button>);
  fireEvent.click(screen.getByText('클릭'));
  expect(onClick).toHaveBeenCalled();
});
```

### **2) E2E 테스트 (End-to-End Testing)**

- 도구: [[Playwright](https://playwright.dev/)](https://playwright.dev/) 또는 [[Cypress](https://www.cypress.io/)](https://www.cypress.io/)
- 목적: **회원가입 / 로그인 / 매칭 / 채팅 흐름** 등 실제 사용자 흐름 전체 확인
- 계획:
    - MVP 이후 **Playwright 도입 예정**
    - GitHub Actions 기반 자동 테스트도 구성 고려

```jsx
// ex) Playwright를 활용한 로그인 테스트
test('로그인 성공 후 메인 화면으로 이동한다', async ({ page }) => {
  await page.goto('/login');
  await page.fill('#email', 'test@test.com');
  await page.fill('#password', 'password');
  await page.click('button[type="submit"]');
  await expect(page).toHaveURL('/home');
});
```

### **3) 테스트 커버리지 정책**

- 우선순위: **온보딩 흐름**, **프로필 수정**, **매칭/시그널 로직** 중심
- 테스트 우선 대상:
    - 사용자 입력/폼 검증
    - 조건부 렌더링 로직
    - 관심사 선택 및 상태 저장 로직
- 추후 CI 도입 시, --coverage 옵션으로 테스트 누락 체크

### **4) 에러 대응: Error Boundary 적용**

- 예상치 못한 컴포넌트 오류 시에도 앱 전체가 죽지 않도록 ErrorBoundary 컴포넌트를 적용
- fallback UI를 통해 사용자에게 피드백 제공

```jsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <p>문제가 발생했습니다. 다시 시도해주세요.</p>;
    }
    return this.props.children;
  }
}
```
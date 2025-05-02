<h1><strong>1. 배경</strong></h1>
<h3>1-1. 프로젝트 목표</h3>
<blockquote>
<p>조직 인증 기반으로 사용자가 신뢰할 수 있는 구조를 만들고, 개인화된 매칭 프로세스와 익명성을 조화롭게 풀어내 연결의 새로운 경험을 제공한다.</p>
</blockquote>
<ol>
<li>핵심 결과 1️⃣ : 조직 인증 도입으로 서비스 가입자 중 조직 인증 완료 비율 90% 달성</li>
<li>핵심 결과 2️⃣ : 익명 기반 프로필 설계로 매칭 요청 수 비익명 대비 평균 1.4배 증가
<a href="https://blog.slido.com/anonymous-questions-q-and-a/">(참고 자료) 익명 Q&amp;A 진행 시 최대 50% 이상 질문 증가</a></li>
<li>핵심 결과 3️⃣ : 관심사 데이터 수집 및 활용으로 온보딩 관심사 입력률 80% 이상 유지, 정확도 향상</li>
</ol>
<h3>1-2. 문제 정의</h3>
<ul>
<li>조직 이메일 인증은 신뢰를 확보하지만 조직 외 사용자의 참여 장벽을 높여 신규 유입 속도가 저하되고 네트워크 효과가 약화되는 딜레마가 존재</li>
<li>최소 정보 기반 익명 매칭은 부담을 줄이지만 관심사·성향 데이터 부족으로 추천 정확도가 낮아져 사용자가 매칭 부정확성에 불만을 제기</li>
</ul>
<hr>
<h1><strong>2. 설계 및 기술 자료</strong></h1>
<h2>2-1. ERD 설계서</h2>
<p><a href="https://www.erdcloud.com/d/FHYJSh9Ack7XRzqFi">ERD</a></p>

테이블명 | 설명
-- | --
user | 사용자가 입력한 기본적인 정보에 대해 저장
user_oauth | OAuth 로그인을 통해 OAuth 내 고유 아이디 및 사용자의 입력정보를 저장
interests_category | 취향 카테고리의 상위 항목
interests_category_item | 취향 카테고리의 하위 항목
user_interests | 사용자가 선택한 취향 카테고리의 하위 항목


<ul>
<li>DDL 스크립트
<ul>
<li>
<p>user</p>
<pre><code class="language-sql">CREATE TABLE user (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    age_range VARCHAR(10) NOT NULL,
    gender VARCHAR(10) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    profile_image_url VARCHAR(512) NOT NULL DEFAULT '/default_profileImg.jpg',
    nickname VARCHAR(10) NOT NULL UNIQUE,
    one_line_introduction VARCHAR(100),
    status_code VARCHAR(25) NOT NULL DEFAULT 'NORMAL',
    is_friend_allowed BOOLEAN NOT NULL DEFAULT TRUE,
    is_couple_allowed BOOLEAN NOT NULL DEFAULT TRUE,
    is_meal_friend_allowed BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    modified_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);
</code></pre>
</li>
<li>
<p>user_oauth</p>
<pre><code class="language-sql">CREATE TABLE user_oauth (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    provider_id BIGINT NOT NULL,
    provider VARCHAR(10) NOT NULL,
    refresh_token VARCHAR(255) NOT NULL,
    refresh_token_expires_at DATETIME,
    CONSTRAINT fk_user_oauth_user FOREIGN KEY (user_id) REFERENCES user(id) ON DELETE CASCADE
);
</code></pre>
</li>
<li>
<p>interests_category</p>
<pre><code class="language-sql">CREATE TABLE interests_category (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(10) NOT NULL,
    type VARCHAR(10) NOT NULL
);
</code></pre>
</li>
<li>
<p>interests_category_item</p>
<pre><code class="language-sql">CREATE TABLE interests_category_item (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    category_id BIGINT NOT NULL,
    name VARCHAR(15) NOT NULL,
    CONSTRAINT fk_category_id FOREIGN KEY (category_id) REFERENCES interests_category(id)
);
</code></pre>
</li>
<li>
<p>user_interests</p>
<pre><code class="language-sql">CREATE TABLE user_interests (
    id BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    category_item_id BIGINT NOT NULL COMMENT,
    user_id BIGINT NOT NULL,
    CONSTRAINT fk_category_item_id FOREIGN KEY (category_item_id) REFERENCES interests_category_item(id),
    CONSTRAINT fk_user_id FOREIGN KEY (user_id) REFERENCES user(id)
);
</code></pre>
</li>
</ul>
</li>
</ul>


<h2>2-2. API 명세서</h2>


</li>
</ul>


</li>
</ul>
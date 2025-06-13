## 목차

* [1. 현재 서비스 구조 요약](#현재-서비스-구조-요약)
* [2. LangChain 도입 배경 및 필요성](#LangChain-도입-배경-및-필요성)
* [3. LangChain 멀티스텝 AI 구현 설계](#LangChain-멀티스텝-AI-구현-설계)
* [4. 실제 구현 코드 및 설명](#실제-구현-코드-및-설명)
* [5. 도입 효과 및 서비스 기능과의 연관성](#도입-효과-및-서비스-기능과의-연관성)
* [6. 결론](#결론)

<br><br>

## 현재 서비스 구조 요약
### 1. 기존 튜닝 리포트 생성 프로세스
> 기존 단일 단계 처리 방식

```
[매칭된 2명의 유저 정보(키워드, 관심사 등) 전달]
        ↓
[LLM 호출: 뉴스 생성 프롬프트 적용]
        ↓ 
[출력 반환: 뉴스 콘텐츠 마크다운 형식 반환]
```

### 2. 기존 방식의 한계점

항목 | 기존 방식의 문제점
-- | --
정보의 최신성 | 모델 학습 데이터 이후의 트렌드나 시의성 있는 정보 부족
콘텐츠 깊이 | 단순한 프로필 매칭 정보만으로는 흥미로운 스토리텔링 한계
검증된 정보 | MBTI 궁합, 관심사 트렌드 등에 대한 검증된 최신 정보 부족
개인화 수준 | 실시간 맥락 정보(날씨, 계절 이벤트 등) 반영 불가

<br>

## LangChain 도입 배경 및 필요성

### 1. LangChain 도입 필요성

- **실시간 정보 통합**: 매칭된 사용자들의 관심사에 대한 최신 트렌드 정보 수집
- **검증된 정보 활용**: MBTI 궁합 분석, 관심사별 최신 동향 등 외부 신뢰할만한 정보 소스 활용
- **맥락적 스토리텔링**: 현재 날씨, 계절, 시의성 있는 이벤트를 반영한 개인화된 콘텐츠 생성
- **품질 향상**: 단계별 검증 및 개선을 통한 콘텐츠 완성도 증대

### 2. 서비스 요구사항과의 부합성

- **"자연스럽고 부담 없는 소통"**: 시의성 있고 흥미로운 화제 제공
- **"재미와 설렘 제공"**: 최신 트렌드와 검증된 정보로 완성도 높은 스토리텔링
- **"사회적 이벤트로 콘텐츠화"**: 실시간 맥락 정보를 활용한 이벤트성 콘텐츠

<br>

## LangChain 멀티스텝 AI 구현 설계

### 1. 멀티스텝 AI 추론 흐름도

```mermaid
graph TD
    A[사용자 매칭 정보 입력] --> B[1단계: 검색 에이전트]
    B --> C[MCP 도구 활용 정보 수집]
    C --> D[- MBTI 궁합 검색<br>- 관심사 트렌드 조회<br>- 실시간 날씨 정보]
    D --> E[수집된 정보 요약 및 정리]
    E --> F[2단계: 콘텐츠 생성 모델]
    F --> G[정리된 검색 결과 + 사용자 프로필]
    G --> H[최종 튜닝 리포트 생성]
```

### 2. 체인 구성 상세 설계

#### 🔍 1단계: 검색 전용 에이전트
- **역할**: MCP 도구를 활용한 외부 정보 수집
- **사용 도구**: 
  - Tavily Search MCP: MBTI 궁합 분석, 관심사 트렌드
  - Weather API: 실시간 날씨 정보
  - 추후 추가 도입 가능
- **출력**: 구조화된 검색 결과 요약

#### 📝 2단계: 콘텐츠 생성 전용 모델
- **역할**: 검색 결과와 사용자 프로필을 종합하여 최종 튜닝 리포트 생성
- **입력**: 1단계 검색 결과 + 사용자 프로필 데이터
- **출력**: JSON 형식의 완성된 튜닝 리포트

### 3. 사용된 외부 도구 및 리소스

도구명 | 활용 목적
--- | ---
Tavily Search MCP | MBTI 궁합 분석, 관심사 최신 트렌드 검색
Weather API | 실시간 날씨 정보 수집
(추가 예정) | -

<br>

## 실제 구현 코드 및 설명

### 1. 멀티스텝 에이전트 구현

```python
async def research_agent(request: TuningReport) -> str:
   """
   1단계: 검색 전용 에이전트 - MCP 도구를 활용한 외부 정보 수집
   """
   
   # MCP 클라이언트 초기화 및 도구 로드
   server_config = create_server_config()
   client = MultiServerMCPClient(server_config)
   tools = await client.get_tools()
   
   # 사용자 프로필 전처리 (ENUM → 한국어 변환)
   userA = convert_user_profile_to_korean(request.userA)
   userB = convert_user_profile_to_korean(request.userB)
   
   # 관심사 추출 및 공통점 분석
   interests_a = extract_all_interests(userA)
   interests_b = extract_all_interests(userB)
   common_interests = find_exact_matches(interests_a, interests_b)
   
   if tools_available:
       # LangChain 검색 에이전트 생성 (MCP 도구 포함)
       search_agent = create_react_agent(llm_model, tools)
       
       # 검색 전용 프롬프트 구성
       search_prompt = build_search_prompt(
           mbti_pair=(userA.MBTI, userB.MBTI),
           common_interests=common_interests,
           location="서울"
       )
       
       # 외부 정보 검색 실행
       search_results = await search_agent.invoke(search_prompt)
       
       # 검색 결과를 콘텐츠 생성용으로 정제
       processed_results = extract_key_insights(search_results)
       
   else:
       # MCP 도구 없을 시 기본 메시지
       processed_results = "외부 검색 도구를 사용할 수 없음"
   
   return processed_results
```

```python
async def generate_tuning_report(request: TuningReport) -> TuningReportResponse:
   """
   메인 멀티스텝 AI 처리 함수
   1단계: 검색 에이전트 → 2단계: 콘텐츠 생성 에이전트
   """
   
   try:
       # 1단계: 외부 정보 검색 (research_agent 호출)
       search_results = await research_agent(request)
       
       # 2단계: 검색 결과를 포함한 강화된 시스템 프롬프트 구성
       enhanced_system_prompt = build_enhanced_system_prompt(
           search_results=search_results,
           style_requirements=get_news_style_requirements(),
           output_format=get_json_output_format(),
           content_structure=get_5_step_structure()
       )
       
       # 사용자 프로필 전처리 및 프롬프트 생성
       userA, userB = preprocess_user_profiles(request)
       user_prompt = build_user_prompt(request.category, request.chatCount, userA, userB)
       
       # LLM 메시지 구성
       messages = create_chat_messages(enhanced_system_prompt, user_prompt)
       
       # 콘텐츠 생성 모델 호출
       model = get_content_generation_model()
       model_response = await model.invoke(messages)
       
       # 응답 파싱 및 검증
       parsed_content = safe_json_parse(model_response.content)
       title = extract_title(parsed_content)
       content = extract_content(parsed_content)
       
       # 최종 응답 생성
       return create_success_response(title, content)
       
   except Exception as e:
       logger.exception("멀티스텝 AI 처리 실패")
       raise e
```

<br>

## 도입 효과 및 서비스 기능과의 연관성

### 1. 콘텐츠 품질 향상

> **Before (단일 단계)**
```json
{
  "title": "💘 ISTJ와 ENFP의 만남!",
  "content": "계획적인 ISTJ와 자유로운 ENFP가 만났습니다. 둘 다 요리를 좋아한다고 하네요..."
}
```

> **After (멀티스텝 + MCP)**
```json
{
  "title": "🔥 [단독] ISTJ♥ENFP 황금궁합 입증! 오늘 서울 봄날씨 15도, 한강 데이트 완벽!",
  "content": "📰 [속보] 심리학 전문가들이 'ISTJ-ENFP'를 2024년 최고 궁합으로 선정! \n\n🧠 MBTI 분석: 계획성의 ISTJ가 창의성의 ENFP를 만나면 '완벽한 균형'을 이룬다는 연구 결과가 발표됐습니다.\n\n🎯 트렌드 발견: 요즘 MZ세대 사이에서 '홈베이킹'이 큰 인기! 두 분 모두 베이킹을 좋아한다니, 혹시 오늘같이 따뜻한 날씨(15도)에 한강에서 피크닉 베이킹은 어떨까요?\n\n📱 대화 분석: 42번의 대화 중 70%가 저녁 시간대... Stay Tuned!"
}
```

### 2. 개인화 및 시의성 확보

측정 항목 | 단일 단계 | 멀티스텝 + MCP
--- | --- | ---
실시간 정보 반영 | 사전 학습된 정보만 가능 | 당일 정보도 활용 가능
콘텐츠 구체성 | 낮음 | 높음
사용자 관심도 | 보통 | 높음
재방문 유도 효과 | 낮음 | 높음

<br>

## 결론
TUNING 서비스에 LangChain 기반 멀티스텝 AI를 도입함으로써, 단순한 프로필 매칭을 넘어 시의성 있고 흥미진진한 스토리텔링이 가능한 고품질 콘텐츠 생성 시스템을 구축 가능합니다. 이는 서비스의 핵심 가치인 "재미와 설렘 제공"을 기술적으로 실현하는 중요한 기반이 되며, 향후 더욱 다양하고 정교한 AI 기능 확장의 토대가 될 것입니다.

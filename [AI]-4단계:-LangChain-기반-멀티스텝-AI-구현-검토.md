## 목차
* [1. LangChain 설계 AI 추론 흐름도](#LangChain-설계-AI-추론-흐름도)
* [2. 사용 도구 및 외부 리소스](#사용-도구-및-외부-리소스)
* [3. 실제 구현 코드/의사 코드](#실제-구현-코드/의사-코드)
* [4. 멀티스텝 체인 도입 장점 및 연관성](#멀티스텝-체인-도입-장점-및-연관성)
* [5. 단일 모델 케이스의 서비스 요구 충족 근거 및 확장 방향성](#단일-모델-케이스의-서비스-요구-충족-근거-및-확장-방향성)

<br><br>

## 1. LangChain 설계 AI 추론 흐름도

### 1.1 매칭 뉴스 콘텐츠 생성 (LangChain 멀티스텝)

```
[유저 A/B 프로필 정보 수집] → [데이터 전처리 및 매칭 특성 분석] 
           ↓
[PromptTemplate: 구조화된 뉴스 작성 지침] → [LLMChain: Qwen2.5 모델 추론] 
           ↓
[출력 파싱] → [형식 검증] → [오류 교정] → [스타일 일관성 검사] 
           ↓
[최종 매칭 뉴스 반환]
```

- 데이터 전처리: 프로필에서 뉴스 생성에 필요한 핵심 정보 추출 및 정제
- 프롬프트 템플릿: 스타일, 톤, 구조 명시
- LLMChain: Qwen2.5 모델 기반 뉴스 콘텐츠 생성
- 출력 파싱: 제목/본문 구분 및 형식 검증
- 포맷팅: 최종 뉴스/리포트 형태로 가공

### 단계별 상세 작동 방식

#### 1.프로필 핵심 정보 수집
- 매칭된 유저 A와 B의 ID,를 제외한  MBTI, 관심사, 성향 등 리포트 생성에 필요한 정보 수신
- 정보는 정형화된 JSON 구조로 수신
- 최대 정보량 제한을 통해 모델 입력 크기 최적화

#### 2.데이터 전처리 및 매칭 특성 분석
- 수집된 데이터를 활용할 수 있도록 데이터 전처리
- 두 유저 간 공통점과 차이점 사전 분석
- MBTI 궁합 규칙 기반 관계 특성 도출
- 유저 간 잠재적 시너지 포인트 식별

#### 3.PromptTemplate: 구조화된 뉴스 작성 지침
- 뉴스 스타일, 톤, 제목/본문 구조 명확히 정의
- 단락별 세부 지침 및 금지사항 명시
- 전체 출력 형식 및 길이 제한 설정

#### 4.LLMChain: Qwen2.5 모델 추론
- 프롬프트와 수집한 정보를 모델에 입력하여 뉴스 생성
- 온도(temperature) 및 top-p 파라미터 조정으로 창의성/일관성 균형
- 스트리밍 생성 방식으로 중간 결과 모니터링

#### 5.출력 파싱
- 모델 출력에서 제목과 본문 부분 정확히 추출
- 내용 구조를 마크다운 형식으로 정형화
- 형식 이탈 시 재추출 로직 시행 또는 프롬프트 템플릿 수정

#### 6.출력 형식 검증
- 제목 길이 제한 준수 여부 확인 (30자 이내)
- 본문 길이 적절성 검증 (200-300자)
- 필수 구성요소 (만남 소개, 공통점/차이점 등) 포함 여부 확인

#### 7.오류 교정
- 제목/본문 길이 초과 시 자동 트리밍
- 구성요소 누락 시 부분 재생성 요청
- 형식 오류 시 파싱 규칙 완화 적용

#### 8.스타일 일관성 검사
- 전체 콘텐츠의 톤과 스타일 일관성 검증
- 부적절한 표현이나 과장된 내용 필터링
- 최종 품질 점수 산출


#### 9.최종 매칭 뉴스 반환
- 검증 및 교정이 완료된 뉴스 콘텐츠 반환
- 메타데이터 (생성 시간, 품질 점수 등) 포함
- 캐싱을 위한 고유 식별자 부여 (옵션)


### 1.2 유저 추천 시스템 (비체인 구조)
```[유저 프로필] → [자연어 텍스트화] → [Sentence-BERT 임베딩] → [ChromaDB 유사도 검색] → [Top-K 유저 반환]```
- 임베딩 모델을 활용한 텍스트를 벡터화 및 ChromaDB를 통한 유사도 검색 방식
- 복잡한 체인 없이도 빠른 응답 시간과 정확도 제공

### 1.3 채팅 클린봇 (비체인 구조)
```[입력 문장] → [토큰화] → [KcELECTRA 분류기] → [Safe/Toxic 판단] → [결과 처리]```
- 단일 판별 작업이므로 체인 구조 없이 직접 분류 모델을 호출하는 방식 채택
- 분류 결과에 따른 유해성 여부 값 도출

## 사용 도구 및 외부 리소스

매칭 뉴스 생성 기능 체인 내에서는 아래와 같은 도구와 리소스를 실질적으로 활용할 수 있다.

#### 1. **PromptTemplate**
도구 / 기능 | 역할
-- | --
LangChain `PromptTemplate` | 뉴스 형식, 문체, 마크다운 출력 구조 명시
톤별 템플릿 스위칭 | 감성/로맨틱/유쾌한 스타일에 따라 프롬프트 자동 전환

- **역할**: 이전에 생성된 매칭 뉴스 콘텐츠 또는 유저 간 상호작용 히스토리를 벡터화하여 저장
- **활용 방식**: 특정 유저 ID 또는 기간별(월간/연간) 조건으로 관련 뉴스들 검색 후, LLM에 문맥으로 삽입하여 감성적 Recap 생성

#### 2. **출력 구조화**

도구 / 기능 | 역할
-- | --
`OutputParser`, `StructuredOutputParser` | 	제목/본문 분리, JSON-like 포맷 반환 
Linter for Markdown (Markdownlint) | 문법적 스타일 점검
#### 3. **재질문/오류 처리**
도구 / 기능 | 역할
-- | --
`ReAsk`, `ValidationChain` | 출력에 문제 있을 때 자동 재요청 (예: 구조 누락)

#### 4. **외부 리소스 (내부 논의중)**
- **날씨/달력 API**: 
    - "봄날의 산책", "크리스마스 매칭"처럼 시기/상황 기반 감성 설정에 활용



## 실제 구현 코드/의사 코드


### Qwen 모델 및 파이프라인 설정
```python

def setup_model_pipeline():
    # Qwen 모델 및 생성 파이프라인 초기화
    model_name = "Qwen/Qwen2.5-7B-Instruct-1M"
    
    # 토크나이저 초기화
    tokenizer = AutoTokenizer.from_pretrained(model_name)
    
    # 모델 초기화 (4비트 양자화 적용)
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        device_map="auto",
        load_in_4bit=True,
        low_cpu_mem_usage=True
    )
    
    # 생성 파이프라인 구성
    text_generation_pipeline = pipeline(
        "text-generation",
        model=model,
        tokenizer=tokenizer,
        max_new_tokens=512,
        do_sample=True,
        temperature=0.7,
        top_p=0.9,
        repetition_penalty=1.1
    )
    
    # LangChain용 HuggingFace 파이프라인 래퍼
    llm = HuggingFacePipeline(pipeline=text_generation_pipeline)
    
    return llm

```

### 메인 뉴스 생성 함수
```python


def generate_matching_news(user_a: Dict, user_b: Dict) -> Dict:
    """두 유저 프로필을 받아 매칭 뉴스 생성"""
    # 모델 및 파이프라인 설정
    llm = setup_model_pipeline()
    
    # 프로필 전처리
    processed_profiles = process_user_profiles(user_a, user_b)
    
    # 프롬프트 템플릿 생성
    prompt_template = create_news_prompt_template()
    
    # LLMChain 구성
    news_chain = LLMChain(
        llm=llm,
        prompt=prompt_template,
        verbose=True
    )
    
    # 체인 실행을 위한 입력 준비
    chain_input = {
        "user_a_name": processed_profiles["user_a"]["name"],
        "user_a_mbti": processed_profiles["user_a"]["mbti"],
        "user_a_interests": ", ".join(processed_profiles["user_a"]["interests"]),
        
        "user_b_name": processed_profiles["user_b"]["name"],
        "user_b_mbti": processed_profiles["user_b"]["mbti"],
        "user_b_interests": ", ".join(processed_profiles["user_b"]["interests"]),

        # 공통 관심사 및 MBTI, 상호보완 성향에 따른 매칭 포인트 
        "matching_points": "\n".join(processed_profiles["matching_points"])
    }
    
    # 체인 실행
    try:
        raw_result = news_chain.run(chain_input)
        
        # 결과 파싱
        parsed_content = parser.parse(raw_result)
        
        # 결과를 딕셔너리로 변환
        news_dict = parsed_content.dict()
        
        # 콘텐츠 검증
        validated_news = validate_news_content(news_dict)
        
        # 품질 점수가 너무 낮으면 재시도
        if validated_news["_metadata"]["quality_score"] < 7.0:
            print("품질 점수 미달, 재생성 시도...")
            # 실제 구현에서는 여기서 재시도 로직 구현
        
        # 최종 포맷팅
        final_news = format_final_news(validated_news)
        
        return final_news
        
    except Exception as e:
        print(f"뉴스 생성 중 오류 발생: {str(e)}")
        # 오류 발생 시 기본 뉴스 반환
        return {
            "title": "새로운 인연의 시작",
            "body": "두 사람의 프로필을 바탕으로 한 매칭 뉴스를 생성하는 중 오류가 발생했습니다.",
            "metadata": {
                "error": str(e),
                "status": "error"
            }
        }
```
## 멀티스텝 체인 도입 장점 및 연관성

### 멀티스텝 체인 도입 장점 
장점 | 내용
-- | --
일관된 출력 구조 보장 | PromptTemplate 사용으로 항상 제목 - 본문 구조 유지 → UX 일관성 확보
문체 및 톤 제어 | 프롬프트 조정만으로 뉴스 속보, 유쾌, 로맨틱 등 다양한 스타일 적용 가능
프롬프트 관리 용이성 | 뉴스 생성 규칙 및 스타일을 템플릿화하여 중앙에서 관리 → 유지보수 효율 증가
서비스 확장성 | 동일 체인 구조 재사용 → 프롬프트만 수정하여 시/소설/일기 등 형식 다양화 가능


### 서비스 기능 연관성

서비스 기능 | 내용
-- | --
감성적 연결 강화 | 감성 중심 콘텐츠 생성으로 사용자 간 정서적 공감 유도
사용자 경험 향상 | 매칭 이벤트를 스토리텔링 형식으로 표현하여 사용자 만족도 및 몰입도 증대
서비스 차별화 요소 | 자동화된 고품질 콘텐츠 제공으로 경쟁 서비스 대비 독창성 및 차별성 확보


## 단일 모델 케이스의 서비스 요구 충족 근거 및 확장 방향성

### [유저 추천 시스템]
#### 현재 구조의 충분성 근거

- **성능 효율성**: 벡터 검색 기반 추천은 계산 효율이 높고 응답 시간이 빠름

- **정확도**: 의미론적 유사성 기반 검색은 실제 사용자 간의 관심사 일치도를 효과적으로 포착

- **구현 단순성**: 복잡한 체인 구조 없이도 정확한 추천이 가능하여 시스템 복잡도와 유지보수 비용 최소화

 #### 확장 방향성
 
- **조건부 분기 추천**: 다양한 매칭 기준(MBTI 궁합, 취미 일치도 등)이 필요할 경우 LangChain의 MultiPromptChain을 도입하여 조건별 분기 처리가 가능하다.

- **추천 이유 생성**: 매칭 근거 설명이 필요할 경우 PromptTemplate과 LLMChain을 추가하여 자연어 설명을 생성할 수 있다.

- **하이브리드 접근법**: 벡터 검색 결과를 LLM에 입력하여 재랭킹하거나 추가 필터링하는 방식으로 확장 가능하다.


### [채팅 클린봇]
#### 현재 구조의 충분성 근거

 - **처리 속도**: 분류 작업은 생성 작업보다 빠르므로 실시간 채팅 환경에 적합

 - **정확성**: KcELECTRA 모델은 한국어 텍스트 분류에 최적화되어 있어 이미 높은 정확도 제공

 - **리소스 효율성**: 단일 분류 모델은 체인 구조보다 컴퓨팅 리소스 사용이 적음

 #### 확장 방향성
 
 - **다단계 필터링**: 향후 다양한 유해 콘텐츠 유형(성적, 폭력적, 혐오 등)에 대한 세분화된 분류가 필요할 경우 SimpleSequentialChain을 도입하여 다단계 필터링이 가능하다.

 - **대체 텍스트 생성**: 유해 텍스트 감지 후 적절한 대체 문장을 생성해야 할 경우 LLMChain을 추가하여 자연스러운 대체 텍스트를 제공할 수 있다.

 - **대화 맥락 고려**: 메시지 단위 분석을 넘어 대화 맥락을 고려한 판단이 필요할 경우 ConversationChain으로 확장 가능하다.
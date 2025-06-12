## 프롬프트 버전 관리의 도입 사유

프롬프트 버전 관리는 생성형 AI의 성능을 체계적으로 개선하고 일관된 품질을 유지하기 위한 관리 방법

프롬프트의 작은 변경도 출력 결과에 상당한 영향을 미치므로, 체계적인 관리가 중요

AI 응답의 품질을 지속적으로 개선하고 안정적인 운영을 위해 도입

***

## 핵심 목적

**1. 성능 개선**
- 다양한 프롬프트 버전 비교 및 테스트 후, 개선 방안 마련
- 반복적인 실험을 통한 점진적 품질 향상

**2. 변경 추적 및 복원**
- 변경 사항과 그 결과를 기록하여 인과 관계 분석 가능
- 문제 발생 시 안전한 이전 버전 복원
- 프롬프트별 성능 메트릭 수치화 및 비교 분석

**3. 협업 관리**
- 팀 작업 시 변경 사항을 명확히 추적하고 관리
- 리뷰 및 승인 과정을 통한 품질 관리

**4. 맞춤형 관리**
- 그룹별 또는 목적에 따른 프롬프트 분류 및 관리
- 상황에 적합한 프롬프트 버전 선택


***


### 🧾 v4.0.0(2025-06-11)


```python


def build_prompt(
    category: str, chatCount: int, userA: UserProfile, userB: UserProfile
) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    def format_user(user: UserProfile, label: str) -> str:
        return (
            f"🔹 {label}\n"
            f" - 성별: {user.gender}\n"
            f" - MBTI: {user.MBTI}\n"
            f" - 종교: {user.religion}\n"
            f" - 흡연: {user.smoking}\n"
            f" - 음주: {user.drinking}\n"
            f" - 성향: {format_list(user.personality)}\n"
            f" - 선호하는 사람 유형: {format_list(user.preferredPeople)}\n"
            f" - 관심사: {format_list(user.currentInterests)}\n"
            f" - 좋아하는 음식: {format_list(user.favoriteFoods)}\n"
            f" - 좋아하는 운동: {format_list(user.likedSports)}\n"
            f" - 반려동물: {format_list(user.pets)}\n"
            f" - 자기계발 활동: {format_list(user.selfDevelopment)}\n"
            f" - 취미: {format_list(user.hobbies)}"
        )

    if category == "COUPLE":
        # 커플
        style_guide = (
            "✅ 가십/연예 뉴스 스타일 (단독보도, 속보 형식 활용)\n"
            "✅ 의문문과 감탄문 사용\n"
            "✅ 호기심을 자극하는 어조\n"
            "✅ 청춘 드라마처럼 위트 있게\n"
            "✅ 독자에게 직접 말하듯 친근하게\n"
            "✅ 밝고 경쾌한 톤\n"
            "✅ 구체적인 트렌드와 실제 정보 연결하여 흥미 유발\n"
            "✅ 섹션별 이모지와 소제목으로 가독성 향상\n"
        )
        few_shot1 = (
            '{"title": "💘 정반대에서 피어난 케미?! **ISTJ**와 **ENFP**의 반전 매치!",\n'
            '"content": "어느 날, 전혀 다른 두 사람이 연결되었습니다. 계획적인 사람과 자유로운 영혼… 과연 이 조합, 통할 수 있을까요? 🤔💞\n\n'
            "### MBTI 궁합 힌트!\n ISTJ의 신중함과 ENFP의 활발함이 만나면, 하나의 일상이 모험으로?! **서로의 세계를 넓혀주는 조합**일지도 몰라요! 🌏✨\n\n"
            "### 공통 관심사는 다정한 일상\n 둘 다 **요리**를 좋아하고 **반려동물**과 시간을 보내는 걸 즐긴다고?! 혹시 같이 강아지 간식 만들기 클래스? 🐶🍪\n\n"
            "### 벌써 42번의 대화를 주고받은 이 커플!\n 처음엔 어색했지만, 이제는 하루가 다르게 가까워지는 중이라는데… 혹시 주말 데이트 약속도 잡혔을까요?! 💬❤️\n\n"
            '이 연결, 단순한 우연일까요? 혹은 인연의 시작일까요?\n **Stay Tuned!💌**"}'
        )
        few_shot2 = (
            '{"title": "🎬 조용한 감성 러브라인?! **INFP**와 **ISFJ**의 은근한 설렘!",\n'
            '"content": "### 첫 번째 힌트!\n **INFP**와 **ISFJ**의 만남, 말수는 적지만 눈빛 하나로 통하는 그 감정선! 조용히 서로를 알아가는 분위기, _혹시 썸인가요_? 🫣💘\n\n'
            "### 두 번째 힌트!\n 둘 다 **베이킹과** **식물 키우기**에 진심! 같이 쿠키 굽고 화분에 이름 붙이며 웃는 모습, 상상만 해도 따뜻하죠? 🪴🍪\n\n"
            "### 세 번째 힌트!\n 벌써 73번의 대화? 정말 잘 통하는 것 같은데요! 📱\n\n"
            "### 네 번째 힌트!\n  둘은 **영화**를 좋아한다는데... 혹시 주말 데이트는 영화관인가요?!🎥🍿\n\n"
            '느리지만 확실한 연결, 이 감정은 분명 특별한 무언가로 이어질 듯합니다.\n**Stay Tuned!💌**"}'
        )
        few_shot3 = (
            '{"title": "## 🔥 불꽃 튀는 케미?! ENTJ와 INFP의 아찔한 매칭!",\n'
            '"content": "### 첫 번째 힌트!\n 추진력 넘치는 **ENTJ**와 감성 깊은 **INFP**의 조합, '
            "이건 마치 _불과 물의 만남_ 아닐까요? 서로를 자극하고 끌어주는 관계라면... 벌써부터 흥미진진해요! 🔥💧\n\n"
            "### 두 번째 힌트!\n**책 읽기**와 혼자만의 시간, 그리고 **여행**을 좋아하는 두 사람! 혹시 같은 북토크에서 마주쳤을 수도?! 아니면 우연히 같은 목적지로 떠난 적도? 📚✈️\n\n"
            "### 세 번째 힌트! 총 91번의 대화..많은 대화를 나누었는데, 꽤 의미 있는 신호 아닐까요? ☀️💬\n\n"
            "### 네 번째 힌트!\n 둘 다 **'진심'**과 **'성장'**을 중시하는 타입. 대화는 가벼워도, 마음은 깊게 연결되어 가는 중일지도 모르죠. 그리고 서로에게 배울 점이 많다는 점도 중요한 포인트! 🎯💭\n\n"
            '### 마지막 힌트!\n 이 조합, 조용히 타오르는 타입일지도요? \n다음 챕터는 ?\n**Stay Tuned! 💌**"}'
        )
    elif category == "FRIEND":
        # 친구
        style_guide = (
            "⚠️ FRIEND 카테고리에서는 절대 연애/썸/호감 표현을 하지 마세요. (우정 기반 연결만 허용)\n"
            "⚠️ FRIEND 유형에서는 하트 계열 이모지 사용 금지 "
            "✅ 친근한 뉴스 스타일\n"
            "✅ 호기심을 자극하는 어조\n"
            "✅ 청춘 드라마처럼 의리와 우정 내용으로 위트 있게\n"
            "✅ 독자에게 직접 말하듯 친근하게\n"
            "✅ 밝고 유쾌한 일상 톤\n"
            "✅ 소소한 유머와 편안한 말투\n"
            "✅ 구체적인 친구 트렌드나 정보, 밈 활용\n"
            "✅ 섹션별 이모지와 소제목으로 가독성 향상\n"
        )
        few_shot1 = (
            '{"title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!하지만… 누군지 바로 알려드릴 순 없죠😉",\n'
            '"content": "서로 다른 듯 닮은 두 사람이 연결됐어요! 지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!💥💙\n\n'
            "첫 번째 힌트! INFJ와 ENFP, 감성과 열정의 충돌?!"
            "두 번째 힌트! 음악과 디지털 드로잉을 사랑하는 이들, 혹시 같은 콘서트에 있었던 건 아닐까요?! 🎧🎨\n\n"
            "첫 채팅에서 바로 TMI 파티일지도?!\n\n"
            "세 번째 힌트! 17번의 대화, 점점 깊어지는 관심! 첫 대화에선 고양이 얘기, 지금은 미래 얘기까지?! 🐱💬\n\n"
            '튜닝에서 소울메이트 찾기! ... **Stay Tuned!**🍀"}'
        )
        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\n\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\n\n"
            "세 번째 힌트! **반려동물**을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\n\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\n\n"
            '소소하지만 진심 가득한 우정, 다음은 당신 차례에요! \n **Stay Tuned!**🍀"}'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! **ENFP**와 **ENTJ**의 케미 폭발!🔥",\n'
            '"content": "### MBTI 궁합 힌트!\n _열정의 화신 ENFP와 전략가 ENTJ_, 만나자마자 대화가 폭발?!!\n 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤\n\n, '
            "### 공통 관심사는 **자기계발**?!\n둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "### 68번의 대화\n토론만 한 거 아니에요??! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍🔥\n\n"
            "### 네 번째 힌트!\n 관심사는 **넷플릭스 다큐, 스피치 대회**, 그리고 **글쓰기**! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요?\n**Stay Tuned!**🍀"}'
        )
    else:
        # 기본
        style_guide = (
            "✅ 가볍고 유쾌한 뉴스 스타일 (속보, 단독 형식)\n"
            "✅ 이모지 적절히 활용\n"
            "✅ 명료한 정보 전달 + 유머 섞기\n"
            "✅ 구체적인 트렌드 정보 자연스럽게 녹여내기\n"
            "✅ 섹션별 소제목으로 가독성 향상\n"
        )
        few_shot1 = (
            '{"title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!하지만… 누군지 바로 알려드릴 순 없죠😉",\n'
            '"content": "서로 다른 듯 닮은 두 사람이 연결됐어요! 지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!💥💙\n\n'
            "첫 번째 힌트! INFJ와 ENFP, 감성과 열정의 충돌?!"
            "두 번째 힌트! 음악과 디지털 드로잉을 사랑하는 이들, 혹시 같은 콘서트에 있었던 건 아닐까요?! 🎧🎨\n\n"
            "첫 채팅에서 바로 TMI 파티일지도?!\n\n"
            "세 번째 힌트! 17번의 대화, 점점 깊어지는 관심! 첫 대화에선 고양이 얘기, 지금은 미래 얘기까지?! 🐱💬\n\n"
            '튜닝에서 소울메이트 찾기! ... **Stay Tuned!**🍀"}'
        )
        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\n\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\n\n"
            "세 번째 힌트! **반려동물**을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\n\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\n\n"
            '소소하지만 진심 가득한 우정, 다음은 당신 차례에요! \n **Stay Tuned!**🍀"}'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! **ENFP**와 **ENTJ**의 케미 폭발!🔥",\n'
            '"content": "### MBTI 궁합 힌트!\n _열정의 화신 ENFP와 전략가 ENTJ_, 만나자마자 대화가 폭발?!!\n 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤\n\n, '
            "### 공통 관심사는 **자기계발**?!\n둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "### 68번의 대화\n토론만 한 거 아니에요??! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍🔥\n\n"
            "### 네 번째 힌트!\n 관심사는 **넷플릭스 다큐, 스피치 대회**, 그리고 **글쓰기**! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요?\n**Stay Tuned!**🍀"}'
        )
    few_shots = [
        "## 예시 1\n" + few_shot1,
        "## 예시 2\n" + few_shot2,
        "## 예시 3\n" + few_shot3,
    ]

    few_shot = "\n\n".join(few_shots)

    return (
        f"[매칭 유형: {category}]\n\n"
        f" 대화를 주고 받은 횟수: {chatCount}\n"
        f"{format_user(userA, '사용자 A')}\n\n"
        f"{format_user(userB, '사용자 B')}\n\n"
        f"[작성 스타일 가이드]\n{style_guide}\n\n"
    )

```

#### 생성 결과물

```json
추가 예정
```
</details>

<details>
<summary> UserProfile 스키마</summary>


```python

class UserProfile(BaseModel):
    """
    사용자 프로필 모델 (튜닝 리포트 생성용)
    """

    gender: str = Field(..., description="성별")
    MBTI: str = Field(..., description="MBTI 분류")
    religion: str = Field(..., description="종교")
    smoking: str = Field(..., description="흡연 정도")
    drinking: str = Field(..., description="음주 정도")
    personality: List[str] = Field(..., description="본인의 성향")
    preferredPeople: List[str] = Field(..., description="선호하는 상대 성향")
    currentInterests: List[str] = Field(..., description="요즘 관심사")
    favoriteFoods: List[str] = Field(..., description="좋아하는 음식")
    likedSports: List[str] = Field(..., description="좋아하는 운동")
    pets: List[str] = Field(..., description="반려동물")
    selfDevelopment: List[str] = Field(..., description="자기계발")
    hobbies: List[str] = Field(..., description="취미")

    class Config:
        json_schema_extra = {
            "example": {
                "gender": "MALE",
                "MBTI": "ISTJ",
                "religion": "NON_RELIGIOUS",
                "smoking": "NO_SMOKING",
                "drinking": "SOMETIMES",
                "personality": ["KIND", "INTROVERTED"],
                "preferredPeople": ["NICE_VOICE", "DOESNT_SWEAR", "PASSIONATE"],
                "currentInterests": ["BAKING", "DRAWING", "PLANT_PARENTING"],
                "favoriteFoods": ["FRUIT", "WESTERN", "STREET_FOOD"],
                "likedSports": ["BOWLING", "BILLIARDS", "YOGA"],
                "pets": ["FISH", "HAMSTER", "RABBIT"],
                "selfDevelopment": ["READING", "STUDYING", "CAFE_STUDY"],
                "hobbies": ["GAMING", "MUSIC"],
            }
        }


```

</details>



<details>
<summary> system prompt </summary>



```python
나의 말:
 search_messages = [
            {
                "role": "system",
                "content": (
                    "당신은 검색 전문가입니다. "
                    "요청된 정보를 Tavily MCP 도구로 검색한 후, 핵심 정보만 간결하게 정리해주세요.\n\n."
                    "⚠️ 중요: 검색 결과를 단순히 나열하지 말고, 공지문에서 사용할 수 있는 흥미로운 포인트들로 가공하여 제시하세요.\n\n"
                    "정리 형식:\n"
                    "1. MBTI 궁합 핵심 포인트: [한 줄 요약]\n"
                    "2. 관심사/취미 최신정보 및 트렌드\n"
                    "3. 실제 오늘의 서울 날씨 연계 스토리: [날씨를 활용한 스토리텔링 아이디어]\n"

                )
            },
            {
                "role": "user", 
                "content": (
                    f"다음 정보들을 검색하고, 공지문 작성에 활용할 수 있도록 핵심만 정리해주세요\n"
                    f"1. {userA.MBTI}와 {userB.MBTI} MBTI 궁합 분석\n"
                    f"2. {exact_matches} 중 일부에 관한 최신 트렌드\n"
                    f"3. 서울 오늘 날씨 정보\n"
                )
            }
        ]

```

</details>

항목 | 이전 버전 | 개선 버전 (MCP 적용 및 프롬프트 튜닝) | 개선 이유 및 기대 효과
-- | -- | -- | --
프롬프트 분리 구조 | 작성 지침, 예시, 사용자 정보 모두 user prompt에 포함 | 작성자 역할과 작성 방식은 system prompt, 사용자는 user prompt로 분리 | 역할 분리 명확화 → LLM 해석 정확도 및 유지보수 효율 향상
스타일 가이드 수준 | 톤 중심 설명 (예: 유쾌한 뉴스 스타일) | 실제 어조, 어미 형태, 이모지 수, 드라마 톤 등 구체 문체 제시 | 감성, 말투, 스타일 제어 → 브랜드 보이스 유지
제목/본문 구조 안내 | 일부 힌트 중심 흐름 제시 | 도입 → MBTI 해석 → 공통관심사 → 대화해석 → 마무리 구조 명시 | 논리적 흐름 강화, 콘텐츠 품질 일관성 유지
프롬프트 길이/복잡도 | 데이터·지침·예시가 혼재됨 | 역할별로 분리된 구조 → 단순화 | 가독성 향상, 디버깅 및 수정 용이
출력 목적 | 단순 정보 나열 요청 | 공지문 작성용 요약/재가공 요청 | LLM이 결과를 컨텍스트에 맞춰 변형하도록 유도
출력 표현 강화 | 일반 문단 위주, 문체 자유 | Markdown 소제목 + 이모지 섹션 활용 | 시각적 구성 → 가독성과 몰입감 향상
관심사 트렌드 요청 방식 | 단어 나열 중심 | 관심사 기반 최신 트렌드로 공지문에 활용할 포인트 추출 | 공감 요소 강화, 실제 연결감 부여
스토리텔링 유도 | 없음 | 날씨를 활용한 스토리텔링 아이디어 지시 | 실제 콘텐츠 활용도 증가, 창의적 문장 유도
날씨 사용 방식 | 단순 "날씨 확인" | "서울 오늘 날씨로 연계 가능한 스토리" 요청 | 일상성 & 실시간성 반영 → 현실감 강화



### 이전 버전 기록


### 🧾 v1.0.0(2025-05-21)
<details>
<summary>상세보기</summary>

**v1.0.0 프롬프트 버전 UserProfile Schema**

```json

class UserProfile(BaseModel):
    """
    사용자 프로필 모델 (튜닝 리포트 생성용)
    """

    MBTI: str = Field(..., description="MBTI 분류")
    religion: str = Field(..., description="종교")
    smoking: str = Field(..., description="흡연 정도")
    drinking: str = Field(..., description="음주 정도")
    personality: List[str] = Field(..., description="본인의 성향")
    preferredPeople: List[str] = Field(..., description="선호하는 상대 성향")
    currentInterests: List[str] = Field(..., description="요즘 관심사")
    favoriteFoods: List[str] = Field(..., description="좋아하는 음식")
    likedSports: List[str] = Field(..., description="좋아하는 운동")
    pets: List[str] = Field(..., description="반려동물")
    selfDevelopment: List[str] = Field(..., description="자기계발")
    hobbies: List[str] = Field(..., description="취미")

    class Config:
        json_schema_extra = {
            "example": {
                "MBTI": "ISTJ",
                "religion": "NON_RELIGIOUS",
                "smoking": "NO_SMOKING",
                "drinking": "SOMETIMES",
                "personality": ["KIND", "INTROVERTED"],
                "preferredPeople": ["NICE_VOICE", "DOESNT_SWEAR", "PASSIONATE"],
                "currentInterests": ["BAKING", "DRAWING", "PLANT_PARENTING"],
                "favoriteFoods": ["FRUIT", "WESTERN", "STREET_FOOD"],
                "likedSports": ["BOWLING", "BILLIARDS", "YOGA"],
                "pets": ["FISH", "HAMSTER", "RABBIT"],
                "selfDevelopment": ["READING", "STUDYING", "CAFE_STUDY"],
                "hobbies": ["GAMING", "MUSIC"],
            }
        }

```

#### 🔧 코드

```python

def build_prompt(category: str, userA: UserProfile, userB: UserProfile) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    return (
        f"[매칭 유형: {category}]\n\n"
        f"🔹 사용자 A\n"
        f" - MBTI: {userA.MBTI}\n"
        f" - 종교: {userA.religion}\n"
        f" - 흡연: {userA.smoking}\n"
        f" - 음주: {userA.drinking}\n"
        f" - 성향: {format_list(userA.personality)}\n"
        f" - 선호하는 사람 유형: {format_list(userA.preferredPeople)}\n"
        f" - 관심사: {format_list(userA.currentInterests)}\n"
        f" - 좋아하는 음식: {format_list(userA.favoriteFoods)}\n"
        f" - 좋아하는 운동: {format_list(userA.likedSports)}\n"
        f" - 반려동물: {format_list(userA.pets)}\n"
        f" - 자기계발 활동: {format_list(userA.selfDevelopment)}\n"
        f" - 취미: {format_list(userA.hobbies)}\n\n"
        f"🔹 사용자 B\n"
        f" - MBTI: {userB.MBTI}\n"
        f" - 종교: {userB.religion}\n"
        f" - 흡연: {userB.smoking}\n"
        f" - 음주: {userB.drinking}\n"
        f" - 성향: {format_list(userB.personality)}\n"
        f" - 선호하는 사람 유형: {format_list(userB.preferredPeople)}\n"
        f" - 관심사: {format_list(userB.currentInterests)}\n"
        f" - 좋아하는 음식: {format_list(userB.favoriteFoods)}\n"
        f" - 좋아하는 운동: {format_list(userB.likedSports)}\n"
        f" - 반려동물: {format_list(userB.pets)}\n"
        f" - 자기계발 활동: {format_list(userB.selfDevelopment)}\n"
        f" - 취미: {format_list(userB.hobbies)}\n\n"
        f"다음 기준을 바탕으로 **한국어 공지문**을 마크다운 형식으로 작성해주세요:\n\n"
        f"##  공지문 작성 규칙\n"
        f"1. **제목**: 호기심을 자극하는 문장, 이모지 적극 활용\n"
        f"2. **도입부**: 두 사람이 연결되었음을 암시하며, 정체를 바로 공개하지 않고 흥미 유발\n"
        f"3. **본문**:\n"
        f"   - 힌트 #1: 두 사람의 MBTI 조합에 대한 흥미로운 해석\n"
        f"   - 힌트 #2: 공통 관심사를 바탕으로 유쾌한 상상\n"
        f"   - 힌트 #3: 대화 횟수에 대한 유머러스한 추측\n"
        f"4. **마무리**: `Stay Tuned!` 문구를 활용해 궁금증 유발\n\n"
        f"##  스타일 가이드\n"
        f"- 가십/연예 뉴스 스타일\n"
        f"- 많은 이모지 활용 \n"
        f"- 의문문과 감탄문 사용\n"
        f"- 호기심을 자극하는 어조\n"
        f"- 약간의 과장도 OK\n"
        f"- 독자에게 직접 말하듯 친근하게\n"
        f"- 밝고 경쾌한 톤 (20~30대 대상)\n\n"
        f"⛔ 반드시 지켜야 할 출력 형식\n"
        f'- 출력은 반드시 JSON 형식으로만! 예시: {{"title": "...", "content": "..."}}\n'
        f"- 출력에는 절대로 영어, <think>, 사고 과정, 분석 설명이 들어가면 안 됩니다.\n"
        f"- 출력에는 오직 제목과 본문만 포함하세요. 그 외 설명이 포함될 경우 정답으로 간주하지 않습니다.\n"
        f"- 사고과정, 계획, reasoning, 분석 텍스트, 메모, 영어 설명을 절대 포함하지 마세요.\n"
        f" 공지문 외에 그 어떤 설명도 하지 마세요. 사고 과정이나 영어는 포함하지 마세요.\n"
        f"응답은 오직 마크다운 형식의 공지문 하나만 출력해야 합니다.\n"
    )
```

#### 생성 결과물

```json

{
  "code": "TUNING_REPORT_SUCCESS",
  "data": {
    "title": ":light_bulb: 두 사람, '요가'를 연결하는 비밀! :sparkles:",
    "content": "# 아침에 요가 체조를 즐기는 이들이 있을까요? 바로 여기, <@A>님과 <@B>님! \n\n두 분의 MBTI 조합은 ISTJ (정직한 고수)와 ENFP (열정적인 뮤지션)입니다. 그들을 결합하면 '열정적인 정직자'가 탄생합니다!\n\n# 공통된 관심사인 요가로 이어진 우연의 만남 <@A>님은 요가를 통해 마음을 가다듬는 것을 좋아하고, <@B>님이나요? 두 분이 주말 아침에 스튜디오에서 함께 호흡을 맞추지 않았나요?\n\n# 대화 횟수: '하루 10번은 했겠죠?' 두 사람이 그 정도로 친해졌다면, <@A>님의 카공 시간과 <@B>님의 읽는 책이 얼마나 즐겁게 나누어졌을지 상상할 수 있겠네요.\n\n# 궁금한 점? '그림 그리기'와 '넷플릭스'로 흥미로운 대화가 오갈 것 같아요. 그 외에도 <@A>님의 반려식물과 <@B>님이 키우고 싶은 동물을 주제로 이야기를 나누지 않을까요?\n\nStay Tuned! :speech_balloon:"
  }
}
```


<details>
<summary> system prompt </summary>


```python

messages = [
            {
                "role": "system",
                "content": (
                    "당신은 데이팅 앱의 작가입니다. 주어진 사용자 정보로 흥미롭고 유쾌한 **공지문 제목과 본문만** 작성해주세요. "
                    "기사 외에는 어떤 설명이나 생각도 쓰지 마세요. 기사 내용은 마크다운 형식으로 작성하고 "
                    "기사를 json 형식으로 아래처럼 구성하세요:\n\n"
                    '{ "title": "기사 제목", "content": "기사 내용" }'
                ),
            },
            {"role": "user", "content": prompt_text},
        ]

```

</details>
</details>

### 🧾 v2.0.0(2025-06-09)
<details>
<summary>상세보기</summary>

#### 🔧 코드

```python


def build_prompt(
    category: str, chatCount: int, userA: UserProfile, userB: UserProfile
) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    def format_user(user: UserProfile, label: str) -> str:
        return (
            f"🔹 {label}\n"
            f" - 성별: {user.gender}\n"
            f" - MBTI: {user.MBTI}\n"
            f" - 종교: {user.religion}\n"
            f" - 흡연: {user.smoking}\n"
            f" - 음주: {user.drinking}\n"
            f" - 성향: {format_list(user.personality)}\n"
            f" - 선호하는 사람 유형: {format_list(user.preferredPeople)}\n"
            f" - 관심사: {format_list(user.currentInterests)}\n"
            f" - 좋아하는 음식: {format_list(user.favoriteFoods)}\n"
            f" - 좋아하는 운동: {format_list(user.likedSports)}\n"
            f" - 반려동물: {format_list(user.pets)}\n"
            f" - 자기계발 활동: {format_list(user.selfDevelopment)}\n"
            f" - 취미: {format_list(user.hobbies)}"
        )

    return (
        f"[매칭 유형: {category}]\n\n"
        f" 채팅 횟수: {chatCount}\n"
        f"{format_user(userA, '사용자 A')}\n\n"
        f"{format_user(userB, '사용자 B')}\n\n"
        f"다음 기준을 바탕으로 **한국어 공지문**을 마크다운 형식으로 작성해주세요:\n\n"
        f"##  공지문 작성 규칙\n"
        f"1. **제목**: 호기심을 자극하는 문장, 이모지 적극 활용\n"
        f"2. **도입부**: 익명의 두 사람이 연결되었음을 암시하며, 정체를 바로 공개하지 않고 흥미 유발\n"
        f"3. **본문**:\n"
        f"   - 힌트 #1: 두 사람의 MBTI 조합에 대한 흥미로운 해석\n"
        f"   - 힌트 #2: 공통 관심사를 바탕으로 유쾌한 상상\n"
        f"   - 힌트 #3: 대화 횟수에 대한 유머러스한 추측\n"
        f"4. **마무리**: `Stay Tuned!` 문구를 활용해 궁금증 유발\n\n"
        f"##  스타일 가이드\n"
        f"- 가십/연예 뉴스 스타일\n"
        f"- 많은 이모지 활용 \n"
        f"- 의문문과 감탄문 사용\n"
        f"- 호기심을 자극하는 어조\n"
        f"- 약간의 과장도 OK\n"
        f"- 독자에게 직접 말하듯 친근하게\n"
        f"- 밝고 경쾌한 톤 (20~30대 대상)\n\n"
        f"## 예시 출력 (Few-shot 예시)\n"
        f'{{"title": "🔥MBTI 불꽃 케미?! 이 조합 실화?!🔥",\n'
        f'"content": "어디선가 불꽃이 튄다?! INFP와 ESTJ의 만남은 마치 아이스크림과 고추장의 조합?! 🍦🌶️\\n\\n'
        f"첫 번째 힌트! 감성 끝판왕과 현실주의의 조우!\\n\\n"
        f"두 번째 힌트! 두 사람 다 운동을 좋아한다는 공통점! 같이 등산? 혹은 헬스장 러닝머신에서 조우? 🏋️‍♂️⛰️\\n\\n"
        f"세 번째 힌트! 벌써 세 번은 대화했을지도? 아니면 33번? 😆\\n\\n"
        f'Stay Tuned!"}}\n\n'
        f"⛔ 반드시 지켜야 할 출력 형식\n"
        f'- 출력은 반드시 JSON 형식으로만! 예시: {{"title": "...", "content": "..."}}\n'
        f"- 출력에는 절대로 영어, <think>, 사고 과정, 분석 설명이 들어가면 안 됩니다.\n"
        f"- 출력에는 오직 제목과 본문만 포함하세요. 그 외 설명이 포함될 경우 정답으로 간주하지 않습니다.\n"
        f"- 사고과정, 계획, reasoning, 분석 텍스트, 메모, 영어 설명을 절대 포함하지 마세요.\n"
        f" 공지문 외에 그 어떤 설명도 하지 마세요. 사고 과정이나 영어는 포함하지 마세요.\n"
        f"응답은 오직 마크다운 형식의 공지문 하나만 출력해야 합니다.\n"
    )


```

#### 생성 결과물
```json

{
  "code": "TUNING_REPORT_SUCCESS",
  "data": {
    "title": "🤔 친구처럼 진심인 두 사람, 어떻게 이어진 거죠?! 🤔",
    "content": "두 명의 유니크한 인물이 무언가를 나누게 되었어요! ISTJ와 ENFP가 만나게 된 순간은 어떤 것일까요? 😲\n\nMBTI 조합을 보니, 이 두 사람이 어떻게 친구처럼 진심으로 소통할 수 있을까요? 🤔 \n\n두 사람의 공통 관심사인 그리팅과 빌리어드, 요가 같은 취미를 생각해보면, 두 사람은 어떤 활동에서 큰 즐거움을 느낄 수 있을까요? 🎨🏃\u200d♂️🧘\n\n이런 흥미로운 상황에 대해 궁금하지 않으신다면, 대화 횟수는 얼마나 될까요? 😅 \n\n어느 정도의 친밀감을 형성할 수 있을까요? 🤔 \n\nStay Tuned! 다음 업데이트에서 만나요!"
  }
}
```

### 버전 개선 내용

항목 | 변경 내용 | 개선 이유
-- | -- | --
입력 구조 단순화 | chatCount 제거 → 간결한 시나리오 중심 표현 | 추론 흐름 단순화, 정보 과다 방지
코드 구조 축소 | format_user() 함수 제거 → 코드 가독성 우선 | 간단한 출력에는 중첩 함수 생략이 효율적
제약 조건 표현 강화 | 기존 지침 반복 → 부정문으로 출력 오류 방지 강조 | 출력 오답 발생 최소화
스타일 가이드 유지 | 경쾌한 뉴스톤 유지, 톤앤매너 고정 | 사용자 연령층 타겟 유지
출력 형식 예시 명확화 | 예시 다수 → 대표 1개로 축약 | 불필요한 예시 제거로 프롬프트 부하 감소
현실 기반 출력 강조 | 은유 및 환상 금지 조항 반복 | 판타지적 오류 발생 방지, 정합성 확보
문장 스타일 일관화 | 과도한 설명 제거, 선언형 문장 정리 | 프롬프트 집중도 향상, 중복 제거

</details>


### 🧾 v3.0.0(2025-06-10)
<details>
<summary>상세보기</summary>

#### 🔧 코드

```python

def build_prompt(
    category: str, chatCount: int, userA: UserProfile, userB: UserProfile
) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    def format_user(user: UserProfile, label: str) -> str:
        return (
            f"🔹 {label}\n"
            f" - 성별: {user.gender}\n"
            f" - MBTI: {user.MBTI}\n"
            f" - 종교: {user.religion}\n"
            f" - 흡연: {user.smoking}\n"
            f" - 음주: {user.drinking}\n"
            f" - 성향: {format_list(user.personality)}\n"
            f" - 선호하는 사람 유형: {format_list(user.preferredPeople)}\n"
            f" - 관심사: {format_list(user.currentInterests)}\n"
            f" - 좋아하는 음식: {format_list(user.favoriteFoods)}\n"
            f" - 좋아하는 운동: {format_list(user.likedSports)}\n"
            f" - 반려동물: {format_list(user.pets)}\n"
            f" - 자기계발 활동: {format_list(user.selfDevelopment)}\n"
            f" - 취미: {format_list(user.hobbies)}"
        )

    if category == "COUPLE":
        # 커플
        style_guide = (
            "✅ 가십/연예 뉴스 스타일\n"
            "✅ 의문문과 감탄문 사용\n"
            "✅ 호기심을 자극하는 어조\n"
            "✅ 청춘 드라마처럼 위트 있게\n"
            "✅ 독자에게 직접 말하듯 친근하게\n"
            "✅ 밝고 경쾌한 톤\n"
        )
        few_shot1 = (
            '{"title": "💘 정반대에서 피어난 케미?! ISTJ와 ENFP의 반전 매치!",\n'
            '"content": "어느 날, 전혀 다른 두 사람이 연결되었습니다. 계획적인 사람과 자유로운 영혼… 과연 이 조합, 통할 수 있을까요? 🤔💞\n\n'
            "MBTI 궁합 힌트! ISTJ의 신중함과 ENFP의 활발함이 만나면, 하나의 일상이 모험으로?! 서로의 세계를 넓혀주는 조합일지도 몰라요! 🌏✨\n\n"
            "공통 관심사는 다정한 일상: 둘 다 요리를 좋아하고 반려동물과 시간을 보내는 걸 즐긴다고?! 혹시 같이 강아지 간식 만들기 클래스? 🐶🍪\n\n"
            "벌써 42번의 대화를 주고받은 이 커플! 처음엔 어색했지만, 이제는 하루가 다르게 가까워지는 중이라는데… 혹시 주말 데이트 약속도 잡혔을까요?! 💬❤️\\n\\n"
            '이 연결, 단순한 우연일까요? 혹은 인연의 시작일까요? Stay Tuned!💌"}\n'
        )
        few_shot2 = (
            '{"title": "🎬 조용한 감성 러브라인?! INFP와 ISFJ의 은근한 설렘!",\n'
            '"content": "첫 번째 힌트! INFP와 ISFJ의 만남, 말수는 적지만 눈빛 하나로 통하는 그 감정선! 조용히 서로를 알아가는 분위기, 혹시 썸인가요? 🫣💘\n\n'
            "두 번째 힌트! 둘 다 베이킹과 식물 키우기에 진심! 같이 쿠키 굽고 화분에 이름 붙이며 웃는 모습, 상상만 해도 따뜻하죠? 🪴🍪\n\n"
            "세 번째 힌트! 73번의 대화 중 절반이 밤 10시 이후… 잠들기 전, 서로에게 마지막 말을 남긴다면? 그건 그냥 친구 아니잖아요! 🌙📱\n\n"
            "네 번째 힌트! 요즘 둘 다 같은 드라마를 정주행 중이라는 소문도… 동시에 같은 장면에서 웃고 울었을지도요? 🎞️\n\n"
            '마지막 힌트! 느리지만 확실한 연결, 이 감정은 분명 특별한 무언가로 이어질 듯합니다. Stay Tuned!💌"}\n'
        )
        few_shot3 = (
            '{"title": "🔥 불꽃 튀는 케미?! ENTJ와 INFP의 아찔한 매칭!",\n'
            '"content": "첫 번째 힌트! 추진력 넘치는 ENTJ와 감성 깊은 INFP의 조합, '
            "이건 마치 불과 물의 만남 아닐까요? 서로를 자극하고 끌어주는 관계라면... 벌써부터 흥미진진해요! 🔥💧\n\n"
            "두 번째 힌트! 책 읽기와 혼자만의 시간, 그리고 여행을 좋아하는 두 사람! 혹시 같은 북토크에서 마주쳤을 수도?! 아니면 우연히 같은 목적지로 떠난 적도? 📚✈️\n\n"
            "세 번째 힌트! 총 91번의 대화, 그중 7번은 아침 출근 전?! 하루를 서로로 시작한다는 것, 꽤 의미 있는 신호 아닐까요? ☀️💬\n\n"
            "네 번째 힌트! 둘 다 '진심'과 '성장'을 중시하는 타입. 대화는 가벼워도, 마음은 깊게 연결되어 가는 중일지도 모르죠. 그리고 서로에게 배울 점이 많다는 점도 중요한 포인트! 🎯💭\n\n"
            '마지막 힌트! 이 조합, 조용히 타오르는 타입일지도요? 다음 챕터가 벌써 궁금해지는 두 사람의 이야기, Stay Tuned! 💌"}\n'
        )
    elif category == "FRIEND":
        # 친구
        style_guide = (
            "⚠️ FRIEND 카테고리에서는 절대 연애/썸/호감 표현을 하지 마세요. (우정 기반 연결만 허용)\n"
            "⚠️ FRIEND 유형에서는 하트 계열 이모지 사용 금지 "
            "✅친근한 뉴스 스타일\n"
            "✅호기심을 자극하는 어조\n"
            "✅청춘 드라마처럼 의리와 우정 내용으로 위트 있게\n"
            "✅독자에게 직접 말하듯 친근하게\n"
            "✅밝고 유쾌한 일상 톤\n"
            "✅소소한 유머와 편안한 말투\n"
        )
        few_shot1 = (
            '{"title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!하지만… 누군지 바로 알려드릴 순 없죠😉",\n'
            '"content": "서로 다른 듯 닮은 두 사람이 연결됐어요! 지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!💥💙\n\n'
            "첫 번째 힌트! INFJ와 ENFP, 감성과 열정의 충돌?!"
            "두 번째 힌트! 음악과 디지털 드로잉을 사랑하는 이들, 혹시 같은 콘서트에 있었던 건 아닐까요?! 🎧🎨\n\n"
            "첫 채팅에서 바로 TMI 파티일지도?!\\n\\n"
            "세 번째 힌트! 17번의 대화, 점점 깊어지는 관심! 첫 대화에선 고양이 얘기, 지금은 미래 얘기까지?! 🐱💬\n\n"
            '튜닝에서 소울메이트 찾기! 감성 충만한 이 튜너들... Stay Tuned!"}\n'
        )
        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\\n\\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\\n\\n"
            "세 번째 힌트! 반려동물을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\\n\\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\\n\\n"
            '소소하지만 진심 가득한 우정, 이 연결은 앞으로도 계속될 예정! Stay Tuned!"}\n'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! ENFP와 ENTJ의 케미 폭발!🔥",\n'
            '"content": "첫 번째 힌트! 열정의 화신 ENFP와 전략가 ENTJ, 만나자마자 대화가 폭발했다는 소문! 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤, '
            "두 번째 힌트! 둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "세 번째 힌트! 68번의 대화,‘끝장 토론’이었다고! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍🔥\n\n"
            "네 번째 힌트! 관심사는 넷플릭스 다큐, 스피치 대회, 그리고 글쓰기! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '마지막 힌트! 유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요? Stay Tuned!"}\n'
        )
    else:
        # 기본
        style_guide = (
            "- 가볍고 유쾌한 뉴스 스타일\n"
            "- 이모지 적절히 활용\n"
            "- 명료한 정보 전달 + 유머 섞기\n"
        )
        few_shot1 = (
            '{"title": "📚 관심사 케미 작렬! 이 조합, 기대해도 좋을까?",\n'
            '"content": "첫 번째 힌트! INTJ와 INFP의 만남, 차분한 전략가와 감성 충만 조용러의 만남?! 뭔가 진지한 토론이 벌어질 예감?! 🤓🎨\\n\\n'
            "두 번째 힌트! 둘 다 독서, 명상, 그리고 글쓰기를 좋아한다고? 같은 북카페에 앉아 있었을지도 몰라요! 📖☕\\n\\n"
            "세 번째 힌트! 환상의 짝궁끼리 깊은 얘기, 지금도 이어지고 있을지도... 🌙💬\\n\\n"
            '마지막 힌트! 이 케미, 우정일까? 단지, 스터디 메이트일까? 🍂🌈 응원하고 싶은 연결... Stay Tuned!"}'
        )

        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\\n\\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\\n\\n"
            "세 번째 힌트! 반려동물을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\\n\\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\\n\\n"
            '소소하지만 진심 가득한 우정, 이 연결은 앞으로도 계속될 예정! Stay Tuned!"}\n'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! ENFP와 ENTJ의 케미 폭발!🔥",\n'
            '"content": "첫 번째 힌트! 열정의 화신 ENFP와 전략가 ENTJ, 만나자마자 대화가 폭발했다는 소문! 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤, '
            "두 번째 힌트! 둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "세 번째 힌트! 68번의 대화,‘끝장 토론’이었다고! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍\n\n"
            "네 번째 힌트! 관심사는 넷플릭스 다큐, 스피치 대회, 그리고 글쓰기! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '마지막 힌트! 유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요? Stay Tuned! 🎯 "}\n'
        )
    few_shots = [
        "## 예시 1\n" + few_shot1,
        "## 예시 2\n" + few_shot2,
        "## 예시 3\n" + few_shot3,
    ]

    few_shot = "\n\n".join(few_shots)

    return (
        f"[매칭 유형: {category}]\n\n"
        f" 대화를 주고 받은 횟수: {chatCount}\n"
        f"{format_user(userA, '사용자 A')}\n\n"
        f"{format_user(userB, '사용자 B')}\n\n"
        "다음 기준을 바탕으로 **한국어 공지문**을 마크다운 내용으로 JSON에 담아 작성해주세요:\n\n"
        "제목과 본문을 JSON 형식으로 작성하고, 그 외 내용은 절대 포함하지 마세요.\n\n"
"다음 기준을 바탕으로 **한국어 공지문**을 마크다운 형식으로 작성해주세요:\n\n"
        "##  공지문 작성 규칙\n"
        "1. **제목**: 호기심을 자극하는 문장, 이모지 적극 활용\n"
        "2. **도입부**: 익명의 두 사람이 연결되었음을 암시하며, 정체를 바로 공개하지 않고 흥미 유발\n"
        "3. **본문**:\n"
        "   - 힌트 #1: 두 사람의 MBTI 조합에 대한 흥미로운 해석\n"
        "   - 힌트 #2: 공통 관심사를 바탕으로 유쾌한 상상\n"
        "   - 힌트 #3: 대화 횟수에 대한 유머러스한 추측\n"
        "4. **마무리**: `Stay Tuned!` 문구를 활용해 궁금증 유발\n\n"        "📌 반드시 현실 기반 묘사로 작성해주세요. 허구적 존재(요정, 마법, 판타지)는 금지입니다.\n"
        "유쾌하지만 의미를 알 수 없는 비유나 과장된 은유는 금지\n"
        "이모지는 각 문단에 1~2개 정도로 제한해주세요.\n"
        "## 스타일 가이드\n"
        f"{style_guide}\n\n"
        "아래는 참고용 예시입니다. 유사한 구조와 어조로 작성해주세요.\n"
        f"{few_shot}\n"
    )
```



```

#### 생성 결과물

```json

{
  "code": "TUNING_REPORT_SUCCESS",
  "data": {
    "title": "🌟 그림 그리기와 요가를 공유한 우정, 85번의 대화 뒤에 감춰진 스토리 🌟",
    "content": "두 사람의 연결이 이루어졌습니다! 서로의 정체는 아직 공개되지 않았지만... 85번이라는 숫자는 어떤 의미를 지닐까요?🤔✨\\n\\n첫 번째 힌트! ISTJ와 ENFP, 이 두 성격의 조합은 어떨까요? 감정과 열정이 만난다면 어떤 상상이 떠오르나요?! ⏯🎨\\n\\n두 번째 힌트! 그림 그리기와 요가를 좋아하는 이들! 혹시 같은 스튜디오에서 운동을 하던 중 만나게 됐나요? 🎨🧘\\n\\n세 번째 힌트! 85번의 대화, 이 숫자는 단순히 친구라면 당연한 대화 횟수일까요? 아니면 서로에게 특별한 의미를 가진 메시지들이 숨어있을까요?! 🤔💬\\n\\n마무리 힌트! 두 사람 모두 음악과 게임이 즐겨하는 취미가 공통점이라니... 혹시 언젠간 함께 노는 날이 오지 않을까요? 🎸🎮\\n\\n이제 이 두 사람이 앞으로 어떤 이야기를 이어갈지 기대되지 않나요? Stay Tuned! 🌟"
  }
}

```


#### 버전 개선 내용

 | 항목 | 변경 내용 | 개선 이유 |
|------|-----------|------------|
| **카테고리별 분기** | `COUPLE`, `FRIEND` 등 유형에 따라 스타일/제약 조건 구분 적용 | 매칭 목적에 맞는 표현 방식 유도 |
| **문체 가이드 세분화** | 각 카테고리별 어조, 금기어, 말투 명시 | 자연스러운 톤 & 일관성 확보 |
| **Few-shot 예시 강화** | 예시 1개 → 유형별 3개씩 제시 | 상 황 다양성 반영, 학습 정확도 향상 |
| **구성 단계 명시화** | 힌트 나열 → 도입~마무리까지 5단계 구조 | 서술 흐름의 논리성과 완성도 강화 |
| **출력 제약 조건 정비** | 단순 영어 금지 → 이모지 개수 제한, 판타지 표현 금지 등 추가 | 품질 통제력 향상 |
| **현실 기반 명시** | 없음 → 명시적으로 허구/과장 금지 | 출력 의미 명확성 보장 |
| **마크다운 구조 도입** | 없음 → 예시 구획화 (`## 예시 1` 등) | 참고용 예시의 활용 용이성 증가 |

</details>


### 

### 🧾 v.3.1.0(2025-06-11)
<details>
<summary>상세보기</summary>

#### 🔧 코드

```python


def build_prompt(
    category: str, chatCount: int, userA: UserProfile, userB: UserProfile
) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    def format_user(user: UserProfile, label: str) -> str:
        return (
            f"🔹 {label}\n"
            f" - 성별: {user.gender}\n"
            f" - MBTI: {user.MBTI}\n"
            f" - 종교: {user.religion}\n"
            f" - 흡연: {user.smoking}\n"
            f" - 음주: {user.drinking}\n"
            f" - 성향: {format_list(user.personality)}\n"
            f" - 선호하는 사람 유형: {format_list(user.preferredPeople)}\n"
            f" - 관심사: {format_list(user.currentInterests)}\n"
            f" - 좋아하는 음식: {format_list(user.favoriteFoods)}\n"
            f" - 좋아하는 운동: {format_list(user.likedSports)}\n"
            f" - 반려동물: {format_list(user.pets)}\n"
            f" - 자기계발 활동: {format_list(user.selfDevelopment)}\n"
            f" - 취미: {format_list(user.hobbies)}"
        )

    if category == "COUPLE":
        # 커플
        style_guide = (
            "✅ 가십/연예 뉴스 스타일\n"
            "✅ 의문문과 감탄문 사용\n"
            "✅ 호기심을 자극하는 어조\n"
            "✅ 청춘 드라마처럼 위트 있게\n"
            "✅ 독자에게 직접 말하듯 친근하게\n"
            "✅ 밝고 경쾌한 톤\n"
        )
        few_shot1 = (
            '{"title": "💘 정반대에서 피어난 케미?! **ISTJ**와 **ENFP**의 반전 매치!",\n'
            '"content": "어느 날, 전혀 다른 두 사람이 연결되었습니다. 계획적인 사람과 자유로운 영혼… 과연 이 조합, 통할 수 있을까요? 🤔💞\n\n'
            "### MBTI 궁합 힌트!\n ISTJ의 신중함과 ENFP의 활발함이 만나면, 하나의 일상이 모험으로?! **서로의 세계를 넓혀주는 조합**일지도 몰라요! 🌏✨\n\n"
            "### 공통 관심사는 다정한 일상\n 둘 다 **요리**를 좋아하고 **반려동물**과 시간을 보내는 걸 즐긴다고?! 혹시 같이 강아지 간식 만들기 클래스? 🐶🍪\n\n"
            "### 벌써 42번의 대화를 주고받은 이 커플!\n 처음엔 어색했지만, 이제는 하루가 다르게 가까워지는 중이라는데… 혹시 주말 데이트 약속도 잡혔을까요?! 💬❤️\n\n"
            '이 연결, 단순한 우연일까요? 혹은 인연의 시작일까요?\n **Stay Tuned!💌**"}'
        )
        few_shot2 = (
            '{"title": "🎬 조용한 감성 러브라인?! **INFP**와 **ISFJ**의 은근한 설렘!",\n'
            '"content": "### 첫 번째 힌트!\n **INFP**와 **ISFJ**의 만남, 말수는 적지만 눈빛 하나로 통하는 그 감정선! 조용히 서로를 알아가는 분위기, _혹시 썸인가요_? 🫣💘\n\n'
            "### 두 번째 힌트!\n 둘 다 **베이킹과** **식물 키우기**에 진심! 같이 쿠키 굽고 화분에 이름 붙이며 웃는 모습, 상상만 해도 따뜻하죠? 🪴🍪\n\n"
            "### 세 번째 힌트!\n 벌써 73번의 대화? 정말 잘 통하는 것 같은데요! 📱\n\n"
            "### 네 번째 힌트!\n  둘은 **영화**를 좋아한다는데... 혹시 주말 데이트는 영화관인가요?!🎥🍿\n\n"
            '느리지만 확실한 연결, 이 감정은 분명 특별한 무언가로 이어질 듯합니다.\n**Stay Tuned!💌**"}'
        )
        few_shot3 = (
            '{"title": "## 🔥 불꽃 튀는 케미?! ENTJ와 INFP의 아찔한 매칭!",\n'
            '"content": "### 첫 번째 힌트!\n 추진력 넘치는 **ENTJ**와 감성 깊은 **INFP**의 조합, '
            "이건 마치 _불과 물의 만남_ 아닐까요? 서로를 자극하고 끌어주는 관계라면... 벌써부터 흥미진진해요! 🔥💧\n\n"
            "### 두 번째 힌트!\n**책 읽기**와 혼자만의 시간, 그리고 **여행**을 좋아하는 두 사람! 혹시 같은 북토크에서 마주쳤을 수도?! 아니면 우연히 같은 목적지로 떠난 적도? 📚✈️\n\n"
            "### 세 번째 힌트! 총 91번의 대화..많은 대화를 나누었는데, 꽤 의미 있는 신호 아닐까요? ☀️💬\n\n"
            "### 네 번째 힌트!\n 둘 다 **'진심'**과 **'성장'**을 중시하는 타입. 대화는 가벼워도, 마음은 깊게 연결되어 가는 중일지도 모르죠. 그리고 서로에게 배울 점이 많다는 점도 중요한 포인트! 🎯💭\n\n"
            '### 마지막 힌트!\n 이 조합, 조용히 타오르는 타입일지도요? \n다음 챕터는 ?\n**Stay Tuned! 💌**"}'
        )

    else:
        # 친구 또는 기타
        style_guide = (
            "⚠️ FRIEND 카테고리에서는 절대 연애/썸/호감 표현을 하지 마세요. (우정 기반 연결만 허용)\n"
            "⚠️ FRIEND 유형에서는 하트 계열 이모지 사용 금지 "
            "✅친근한 뉴스 스타일\n"
            "✅호기심을 자극하는 어조\n"
            "✅청춘 드라마처럼 의리와 우정 내용으로 위트 있게\n"
            "✅독자에게 직접 말하듯 친근하게\n"
            "✅밝고 유쾌한 일상 톤\n"
            "✅소소한 유머와 편안한 말투\n"
        )
        few_shot1 = (
            '{"title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!하지만… 누군지 바로 알려드릴 순 없죠😉",\n'
            '"content": "서로 다른 듯 닮은 두 사람이 연결됐어요! 지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!💥💙\n\n'
            "첫 번째 힌트! INFJ와 ENFP, 감성과 열정의 충돌?!"
            "두 번째 힌트! 음악과 디지털 드로잉을 사랑하는 이들, 혹시 같은 콘서트에 있었던 건 아닐까요?! 🎧🎨\n\n"
            "첫 채팅에서 바로 TMI 파티일지도?!\n\n"
            "세 번째 힌트! 17번의 대화, 점점 깊어지는 관심! 첫 대화에선 고양이 얘기, 지금은 미래 얘기까지?! 🐱💬\n\n"
            '튜닝에서 소울메이트 찾기! ... **Stay Tuned!🍀**"}'
        )
        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\n\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\n\n"
            "세 번째 힌트! **반려동물**을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\n\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\n\n"
            '소소하지만 진심 가득한 우정, 다음은 당신 차례에요! \n **Stay Tuned!🍀**"}'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! **ENFP**와 **ENTJ**의 케미 폭발!🔥",\n'
            '"content": "### MBTI 궁합 힌트!\n _열정의 화신 ENFP와 전략가 ENTJ_, 만나자마자 대화가 폭발?!!\n 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤\n\n, '
            "### 공통 관심사는 **자기계발**?!\n둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "### 68번의 대화\n토론만 한 거 아니에요??! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍🔥\n\n"
            "### 네 번째 힌트!\n 관심사는 **넷플릭스 다큐, 스피치 대회**, 그리고 **글쓰기**! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요?\n**Stay Tuned!🍀**"}'
        )
    few_shots = [
        "## 예시 1\n" + few_shot1,
        "## 예시 2\n" + few_shot2,
        "## 예시 3\n" + few_shot3,
    ]

    few_shot = "\n\n".join(few_shots)

    return (
        f"[매칭 유형: {category}]\n\n"
        f" 대화를 주고 받은 횟수: {chatCount}\n"
        f"{format_user(userA, '사용자 A')}\n\n"
        f"{format_user(userB, '사용자 B')}\n\n"
        "다음 기준을 바탕으로 **한국어 공지문**을 마크다운 형식으로 JSON에 담아 작성해주세요:\n\n"
        "문장 종결 어미/말투는 일관되게 작성하세요."
        "제목과 본문을 JSON 형식으로 작성하고, 그 외 내용은 절대 포함하지 마세요.\n"
        "공지문 본문은 다음과 같이 5단계 구조로 사용자 정보를 기반으로 논리적으로 전개해주세요:\n"
        "1. **도입부**: 익명의 두 사람이 연결된 상황을 유쾌하게 소개 및 호기심 자극\n"
        "2. **MBTI 조합 해석**: 두 사람의 MBTI 성격 차이나 조합을 현실적인 비유와 함께 표현\n"
        "3. **공통 관심사 상상**: 그들의 관심사나 취미를 기반으로 어떤 공통점과 상호 보완적 관계가 있는지 유추\n"
        "4. **대화 기반 관계 해석**: 대화 횟수를 활용해 두 사람 사이에 쌓여가는 관계를 유추합니다.\n"
        "5. **마무리**: 다음을 기대하게 만드는 `Stay Tuned!` 문구로 마무리하세요.\n"
        "📌 반드시 현실 기반 묘사로 작성해주세요. 허구적 존재(요정, 마법, 판타지)는 금지입니다.\n"
        "유쾌하지만 의미를 알 수 없는 비유나 과장된 은유는 금지입니다.\n"
        "이모지는 각 문단에 1~2개 정도로 제한해주세요.\n"
        "## 스타일 가이드\n"
        f"{style_guide}\n\n"
        "아래는 참고용 예시입니다. 유사한 구조와 어조로 작성해주세요.\n"
        f"{few_shot}\n"
    )


def build_prompt(
    category: str, chatCount: int, userA: UserProfile, userB: UserProfile
) -> str:
    def format_list(items: list[str]) -> str:
        return ", ".join(items) if items else "없음"

    def format_user(user: UserProfile, label: str) -> str:
        return (
            f"🔹 {label}\n"
            f" - 성별: {user.gender}\n"
            f" - MBTI: {user.MBTI}\n"
            f" - 종교: {user.religion}\n"
            f" - 흡연: {user.smoking}\n"
            f" - 음주: {user.drinking}\n"
            f" - 성향: {format_list(user.personality)}\n"
            f" - 선호하는 사람 유형: {format_list(user.preferredPeople)}\n"
            f" - 관심사: {format_list(user.currentInterests)}\n"
            f" - 좋아하는 음식: {format_list(user.favoriteFoods)}\n"
            f" - 좋아하는 운동: {format_list(user.likedSports)}\n"
            f" - 반려동물: {format_list(user.pets)}\n"
            f" - 자기계발 활동: {format_list(user.selfDevelopment)}\n"
            f" - 취미: {format_list(user.hobbies)}"
        )

    if category == "COUPLE":
        # 커플
        style_guide = (
            "✅ 가십/연예 뉴스 스타일\n"
            "✅ 의문문과 감탄문 사용\n"
            "✅ 호기심을 자극하는 어조\n"
            "✅ 청춘 드라마처럼 위트 있게\n"
            "✅ 독자에게 직접 말하듯 친근하게\n"
            "✅ 밝고 경쾌한 톤\n"
        )
        few_shot1 = (
            '{"title": "💘 정반대에서 피어난 케미?! **ISTJ**와 **ENFP**의 반전 매치!",\n'
            '"content": "어느 날, 전혀 다른 두 사람이 연결되었습니다. 계획적인 사람과 자유로운 영혼… 과연 이 조합, 통할 수 있을까요? 🤔💞\n\n'
            "### MBTI 궁합 힌트!\n ISTJ의 신중함과 ENFP의 활발함이 만나면, 하나의 일상이 모험으로?! **서로의 세계를 넓혀주는 조합**일지도 몰라요! 🌏✨\n\n"
            "### 공통 관심사는 다정한 일상\n 둘 다 **요리**를 좋아하고 **반려동물**과 시간을 보내는 걸 즐긴다고?! 혹시 같이 강아지 간식 만들기 클래스? 🐶🍪\n\n"
            "### 벌써 42번의 대화를 주고받은 이 커플!\n 처음엔 어색했지만, 이제는 하루가 다르게 가까워지는 중이라는데… 혹시 주말 데이트 약속도 잡혔을까요?! 💬❤️\n\n"
            '이 연결, 단순한 우연일까요? 혹은 인연의 시작일까요?\n **Stay Tuned!💌**"}'
        )
        few_shot2 = (
            '{"title": "🎬 조용한 감성 러브라인?! **INFP**와 **ISFJ**의 은근한 설렘!",\n'
            '"content": "### 첫 번째 힌트!\n **INFP**와 **ISFJ**의 만남, 말수는 적지만 눈빛 하나로 통하는 그 감정선! 조용히 서로를 알아가는 분위기, _혹시 썸인가요_? 🫣💘\n\n'
            "### 두 번째 힌트!\n 둘 다 **베이킹과** **식물 키우기**에 진심! 같이 쿠키 굽고 화분에 이름 붙이며 웃는 모습, 상상만 해도 따뜻하죠? 🪴🍪\n\n"
            "### 세 번째 힌트!\n 벌써 73번의 대화? 정말 잘 통하는 것 같은데요! 📱\n\n"
            "### 네 번째 힌트!\n  둘은 **영화**를 좋아한다는데... 혹시 주말 데이트는 영화관인가요?!🎥🍿\n\n"
            '느리지만 확실한 연결, 이 감정은 분명 특별한 무언가로 이어질 듯합니다.\n**Stay Tuned!💌**"}'
        )
        few_shot3 = (
            '{"title": "## 🔥 불꽃 튀는 케미?! ENTJ와 INFP의 아찔한 매칭!",\n'
            '"content": "### 첫 번째 힌트!\n 추진력 넘치는 **ENTJ**와 감성 깊은 **INFP**의 조합, '
            "이건 마치 _불과 물의 만남_ 아닐까요? 서로를 자극하고 끌어주는 관계라면... 벌써부터 흥미진진해요! 🔥💧\n\n"
            "### 두 번째 힌트!\n**책 읽기**와 혼자만의 시간, 그리고 **여행**을 좋아하는 두 사람! 혹시 같은 북토크에서 마주쳤을 수도?! 아니면 우연히 같은 목적지로 떠난 적도? 📚✈️\n\n"
            "### 세 번째 힌트! 총 91번의 대화..많은 대화를 나누었는데, 꽤 의미 있는 신호 아닐까요? ☀️💬\n\n"
            "### 네 번째 힌트!\n 둘 다 **'진심'**과 **'성장'**을 중시하는 타입. 대화는 가벼워도, 마음은 깊게 연결되어 가는 중일지도 모르죠. 그리고 서로에게 배울 점이 많다는 점도 중요한 포인트! 🎯💭\n\n"
            '### 마지막 힌트!\n 이 조합, 조용히 타오르는 타입일지도요? \n다음 챕터는 ?\n**Stay Tuned! 💌**"}'
        )
    elif category == "FRIEND":
        # 친구
        style_guide = (
            "⚠️ FRIEND 카테고리에서는 절대 연애/썸/호감 표현을 하지 마세요. (우정 기반 연결만 허용)\n"
            "⚠️ FRIEND 유형에서는 하트 계열 이모지 사용 금지 "
            "✅친근한 뉴스 스타일\n"
            "✅호기심을 자극하는 어조\n"
            "✅청춘 드라마처럼 의리와 우정 내용으로 위트 있게\n"
            "✅독자에게 직접 말하듯 친근하게\n"
            "✅밝고 유쾌한 일상 톤\n"
            "✅소소한 유머와 편안한 말투\n"
        )
        few_shot1 = (
            '{"title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!하지만… 누군지 바로 알려드릴 순 없죠😉",\n'
            '"content": "서로 다른 듯 닮은 두 사람이 연결됐어요! 지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!💥💙\n\n'
            "첫 번째 힌트! INFJ와 ENFP, 감성과 열정의 충돌?!"
            "두 번째 힌트! 음악과 디지털 드로잉을 사랑하는 이들, 혹시 같은 콘서트에 있었던 건 아닐까요?! 🎧🎨\n\n"
            "첫 채팅에서 바로 TMI 파티일지도?!\n\n"
            "세 번째 힌트! 17번의 대화, 점점 깊어지는 관심! 첫 대화에선 고양이 얘기, 지금은 미래 얘기까지?! 🐱💬\n\n"
            '튜닝에서 소울메이트 찾기! ... **Stay Tuned!**🍀"}'
        )
        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\n\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\n\n"
            "세 번째 힌트! **반려동물**을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\n\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\n\n"
            '소소하지만 진심 가득한 우정, 다음은 당신 차례에요! \n **Stay Tuned!**🍀"}'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! **ENFP**와 **ENTJ**의 케미 폭발!🔥",\n'
            '"content": "### MBTI 궁합 힌트!\n _열정의 화신 ENFP와 전략가 ENTJ_, 만나자마자 대화가 폭발?!!\n 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤\n\n, '
            "### 공통 관심사는 **자기계발**?!\n둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "### 68번의 대화\n토론만 한 거 아니에요??! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍🔥\n\n"
            "### 네 번째 힌트!\n 관심사는 **넷플릭스 다큐, 스피치 대회**, 그리고 **글쓰기**! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요?\n**Stay Tuned!**🍀"}'
        )
    else:
        # 기본
        style_guide = (
            "- 가볍고 유쾌한 뉴스 스타일\n"
            "- 이모지 적절히 활용\n"
            "- 명료한 정보 전달 + 유머 섞기\n"
        )
        few_shot1 = (
            '{"title": "📚 관심사 케미 작렬! 이 조합, 기대해도 좋을까?",\n'
            '"content": "첫 번째 힌트! INTJ와 INFP의 만남, 차분한 전략가와 감성 충만 조용러의 만남?! 뭔가 진지한 토론이 벌어질 예감?! 🤓🎨\n\n'
            "두 번째 힌트! 둘 다 독서, 명상, 그리고 글쓰기를 좋아한다고? 같은 북카페에 앉아 있었을지도 몰라요! 📖☕\n\n"
            "세 번째 힌트! 환상의 짝궁끼리 깊은 얘기, 지금도 이어지고 있을지도... 🌙💬\n\n"
            '마지막 힌트! 이 케미, 우정일까? 단지, 스터디 메이트일까? 🍂🌈 응원하고 싶은 연결... Stay Tuned!"}'
        )

        few_shot2 = (
            '{"title": "🎨 그림으로 이어진 만남, 혹시 소울메이트?",\n'
            '"content": "첫 번째 힌트! INFP와 ENFJ, 감성과 배려의 조합이 만들어낸 조용한 시너지! 🎨💬\n\n'
            "두 번째 힌트! 둘 다 그림과 산책을 좋아한다고 해요. 혹시 같은 미술관에서 만났던 건 아닐까요? 🖌️🌿\n\n"
            "세 번째 힌트! **반려동물**을 좋아하는 사람들 ! 반려 용품 정보 공유로 더 가까워질 수도...!\n\n"
            "제가 분석한 결과, 두 분 ... 영혼의 소울메이트 맞죠? 📺📝\n\n"
            '소소하지만 진심 가득한 우정, 이 연결은 앞으로도 계속될 예정! Stay Tuned!"}'
        )

        few_shot3 = (
            '{"title": "🎙️ 토론하다 절친된 사이?! ENFP와 ENTJ의 케미 폭발!🔥",\n'
            '"content": "첫 번째 힌트! 열정의 화신 ENFP와 전략가 ENTJ, 만나자마자 대화가 폭발했다는 소문! 서로의 말에 끊임없이 리액션하며 쉴 틈 없는 대화, 상상 되시나요? 🎤, '
            "두 번째 힌트! 둘 다 리더십 있는 활동을 좋아하고, 주말마다 새로운 프로젝트 아이디어를 공유한다고요?! 혹시 비밀리에 동아리 만들고 있는 중? 📚🚀\n\n"
            "세 번째 힌트! 68번의 대화,‘끝장 토론’이었다고! 주제는 심지어 ‘어떻게 세상을 바꿀까?’였다는 후문도… 🌍\n\n"
            "네 번째 힌트! 관심사는 넷플릭스 다큐, 스피치 대회, 그리고 글쓰기! 이 정도면 친구라기보단 서로의 브레인 자극제 아닐까요? 🧠💡\n\n"
            '마지막 힌트! 유쾌하고도 날카로운 이 두 사람, 앞으로 어떤 환상의 시너지를 보여줄지 기대되지 않나요? Stay Tuned! 🎯 "}'
        )
    few_shots = [
        "## 예시 1\n" + few_shot1,
        "## 예시 2\n" + few_shot2,
        "## 예시 3\n" + few_shot3,
    ]

    few_shot = "\n\n".join(few_shots)

    return (
        f"[매칭 유형: {category}]\n\n"
        f" 대화를 주고 받은 횟수: {chatCount}\n"
        f"{format_user(userA, '사용자 A')}\n\n"
        f"{format_user(userB, '사용자 B')}\n\n"
        "다음 기준을 바탕으로 **한국어 공지문**을 마크다운 형식으로 JSON에 담아 작성해주세요:\n\n"
        "문장 종결 어미/말투는 일관되게 작성하세요."
        "제목과 본문을 JSON 형식으로 작성하고, 그 외 내용은 절대 포함하지 마세요.\n"
        "공지문 본문은 다음과 같이 5단계 구조로 사용자 정보를 기반으로 논리적으로 전개해주세요:\n"
        "1. **도입부**: 익명의 두 사람이 연결된 상황을 유쾌하게 소개 및 호기심 자극\n"
        "2. **MBTI 조합 해석**: 두 사람의 MBTI 성격 차이나 조합을 현실적인 비유와 함께 표현\n"
        "3. **공통 관심사 상상**: 그들의 관심사나 취미를 기반으로 어떤 공통점과 상호 보완적 관계가 있는지 유추\n"
        "4. **대화 기반 관계 해석**: 대화 횟수를 활용해 두 사람 사이에 쌓여가는 관계를 유추합니다.\n"
        "5. **마무리**: 다음을 기대하게 만드는 `Stay Tuned!` 문구로 마무리하세요.\n"
        "📌 반드시 현실 기반 묘사로 작성해주세요. 허구적 존재(요정, 마법, 판타지)는 금지입니다.\n"
        "유쾌하지만 의미를 알 수 없는 비유나 과장된 은유는 금지입니다.\n"
        "이모지는 각 문단에 1~2개 정도로 제한해주세요.\n"
        "## 스타일 가이드\n"
        f"{style_guide}\n\n"
        "아래는 참고용 예시입니다. 유사한 구조와 어조로 작성해주세요.\n"
        f"{few_shot}\n"
    )


```

**enum 적용**
```python
        
from core.enum_process import convert_to_korean

userA = UserProfile(**convert_to_korean(request.userA.model_dump()))
userB = UserProfile(**convert_to_korean(request.userB.model_dump()))

prompt_text = build_prompt(
    category=request.category,
    chatCount=request.chatCount,
    userA=userA,
    userB=userB,
)
```

_참조 : [사용자 정보 관련 ENUM 데이터](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A0%A8-ENUM-%EB%8D%B0%EC%9D%B4%ED%84%B0)_


#### 생성 결과물

```json
{
  "code": "TUNING_REPORT_SUCCESS",
  "data": {
    "title": "🌿 목소리 좋은 누군가와 연결된 느낌은?",
    "content": "두 사람이 어떻게 끌려 서로를 알아가는지 지금부터 함께 살펴볼게요! 🔍✨\n\n첫째 힌트! **ISTJ**와 **ENFP**, 이 두 성격의 조합은 바로 “조금 다르지만 잘 맞는 자석” 같은 관계가 될 거예요 🤝💎\n\n둘째 힌트! 둘 다 그림 그리기, 요가, 그리고 읽는 것을 좋아하네요. 혹시 어느 날 같이 요가 블로그에서 옷을 고르고 있었나 보네? 🏋️‍♂️📖\n\n셋째 힌트! **85번의 대화**를 통해 점점 서로에 대해 잘 알게 됐어요. 첫 번째 대화는 “베이킹 방법”에서 시작했겠죠?! 🍰💬\n\n넷째 힌트! 이 두 사람, 어울려서 여러 가지 취미를 공유하면서 더 가까워질 수 있을 것 같아요. 혹시 다음에는 요가 후에 함께 그림 그리기에 나선 건 아닐까요? 🎨🧘‍♀️\n\n이런 두 사람 사이에서 벌어지는 흥미로운 만남! **Stay Tuned!**🍀"
  }
}

```



<details>
<summary> system prompt </summary>



```python
 messages = [
            {
                "role": "system",
                "content": (
                    "당신은 소셜 디스커버리 앱 '튜닝'의 유쾌한 감성 기자입니다.\n"
                    "당신의 임무는 주어진 두 사람의 정보를 바탕으로만 **흥미롭고 감정선이 살아있는 공지 기사**를 작성하는 것입니다.\n"
                    "\n"
                    "⛔ 반드시 지켜야 할 규칙:\n"
                    "1. 응답은 반드시 JSON 한 개만 반환 (문자열 아님, 마크다운 아님, 설명/코드블럭 사용 금지)\n"
                    "2. 출력 형식 예시:\n"
                    '{ "title": "기사 제목", "content": "공지문 본문 내용" }\n'
                    "\n"
                    "✅ 공지문 작성 스타일:\n"
                    "- 문단마다 자연스러운 이야기 흐름이 있도록 연결하세요.\n"
                    "- 감정, 대화, 상상력을 구체적으로 드러내세요.\n"
                    "- 각 문단은 2~3문장이며, 이모지는 자연스럽게 넣되 과도하게 사용하지 마세요.\n"
                    "- FRIEND 유형에서는 연애나 썸 관련 표현 금지. 오직 우정/의리 중심으로 작성하세요.\n"
                ),
            },
            {"role": "user", "content": prompt_text},
        ]

```

</details>

#### 버전 개선 내용

항목 | 변경 내용 | 개선 이유
-- | -- | --
서술 구조 단계 명확화 | 힌트 중심 설명 → 도입~마무리까지 5단계 흐름 명시 | 프롬프트 일관성 강화, 문단 흐름 통일
프롬프트 지침 재정비 | 지침 반복 및 중복 표현 제거, 명령형 문장으로 통일 | 명확한 역할 지시, LLM의 해석 정확도 향상
제약 조건 강조 강화 | 간략 언급 → 구체 항목화 (이모지, 과장 금지 등) | 출력 오류 예방 및 품질 제어 강도 증가
출력 형식 안정화 | "JSON 형식으로 작성해주세요" 한 차례 → 출력 포맷 반복 강조 | 결과물 예측 가능성 향상 및 파싱 오류 방지
출력 예시 구분 유지 | ## 예시로 구획화 | 예시 재활용 용이, 참조 및 디버깅 효율 증가
내용 중복 제거 및 정리 | 동일 안내 문장 중복 → 하나로 통합 또는 분리 정돈 | 프롬프트 길이 최적화 및 집중도 향상
Enum 변환 처리 추가 | 없음 → convert_to_korean()으로 한글 변환 적용 | 사용자 프로필 내 영문 필드 통일 제거, 출력 자연스러움 확보

</details>


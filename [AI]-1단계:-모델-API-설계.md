[API 설계서](https://docs.google.com/spreadsheets/d/1bCaIb_QRHuS8CImXIkQiq05IkFpvobnwKbt4H5vilZE/edit?usp=sharing)

## 목차
* [1. API 엔드포인트 목록 및 기능](#api-엔드포인트-목록-및-기능)
* [2. API 입/출력 명세](#api-입/출력-명세)
* [3. API 역할 및 연동 관계](#api-역할-및-연동-관계)
* [4. API 호출 및 응답 예시](#api-호출-및-응답-예시)

<br><br>



## API 엔드포인트 목록 및 기능

엔드포인트 목록 | Method |기능 설명
-- | -- | --
/api/v1/users | POST | 회원가입시 벡터 DB 추가
/api/v1/users | PUT | 회원정보수정시 벡터 DB 수정
/api/v1/users/{userId} | DELETE | 회원탈퇴시 벡터 DB 삭제
/api/v1/tuning?userId={userId} | GET | 튜닝 추천
/api/v2/tuning?userId={userId}&category={category} | GET | 카테고리별 튜닝 추천
/api/v2/report | POST | 매칭된 두 사용자의 정보를 기반으로 튜닝 리포트를 생성
/api/v3/cleanbot | POST | 대화 내용 입력시 부적절한 내용 감지

<br>



## API 입/출력 명세

### 공통입력스키마
```python
from typing import List, Optional, Dict
from pydantic import BaseModel, Field, EmailStr

# 신규 유저 등록
class EmbeddingRegister(BaseModel):
    userId: int
    emailDomain: EmailStr
    gender: str
    ageGroup: str
    MBTI: str
    religion: str
    smoking: str
    drinking: str
    personality: List[str]
    preferredPeople: List[str]
    currentInterests: List[str]
    favoriteFoods: List[str]
    likedSports: List[str]
    pets: List[str]
    selfDevelopment: List[str]
    hobbies: List[str]

# 유저 정보 수정
class EmbeddingModify(BaseModel):
    userId: int
    emailDomain: EmailStr
    gender: str
    ageGroup: str
    MBTI: str
    religion: str
    smoking: str
    drinking: str
    personality: List[str]
    preferredPeople: List[str]
    currentInterests: List[str]
    favoriteFoods: List[str]
    likedSports: List[str]
    pets: List[str]
    selfDevelopment: List[str]
    hobbies: List[str]

# 회원 탈퇴
class EmbeddingDelete(BaseModel):
    userId: int = Field(..., description="삭제할 사용자의 ID")

# 튜닝 추천
class TuningMatching(BaseModel):
    userId: int = Field(..., description="매칭할 사용자의 ID")

# 튜닝 리포트 생성 - 유저프로필
class UserProfile(BaseModel):
    MBTI: str
    religion: str
    smoking: str
    drinking: str
    personality: List[str]
    preferredPeople: List[str]
    currentInterests: List[str]
    favoriteFoods: List[str]
    likedSports: List[str]
    pets: List[str]
    selfDevelopment: List[str]
    hobbies: List[str]

# 튜닝 리포트 생성
class TuningReport(BaseModel):
    category: String
    userA: UserProfile
    userB: UserProfile

# 채팅 클린봇
class CensoringChat(BaseModel):
    text: str
```

### 공통출력스키마
```python
# 임베딩
class BaseResponse(BaseModel):
    code: str
    data: dict | None = None

# 튜닝 추천
class TuningResponse(BaseModel):
    code: str
    data: Dict[List[int]]

# 채팅 클린봇
class CensoringChatResponse(BaseModel):
    code: str
    data: Dict[bool]

# 튜닝 리포트
class TuningReportResponse(BaseModel):
    code: str
    data: Dict[str, str]
```

### 예외응답스키마
```python
# 에러코드 400, 404, 500
class ErrorResponse(BaseModel):
    code: str
    data: dict | None = None

# 에러코드 409
class ErrorResponse(BaseModel):
    code: str
    data: Dict[int]
```

<br>






## API 역할 및 연동 관계

> API 역할 및 연동 관계 다이어그램

```mermaid
graph TD
A[User] --> B[Frontend]
B --> A
B --> C[Backend]
C --> B
C --> |"튜닝 요청
/api/v1/tuning?userId={userId}
/api/v2/tuning?userId={userId}&category={category} "| F[Tuning API]
C --> |가입/수정
/api/v1/users| D[Embedding API]
C --> |"탈퇴
/api/v1/users/{userId}"| D
D --> |코사인 유사도 계산 및 저장| E[ChromaDB]
F --> |유사도 기반 사용자 조회| E
E --> |유사도 높은 사용자 정보| F
F --> |추천 상대방 리스트| C
C --> |튜닝 유저 정보
/api/v2/report| G[NEWS API]
G --> |생성된 튜닝 리포트| C
C --> |입력 텍스트
/api/v3/cleanbot| H[Censoring API]
H --> |검열 여부| C
```

### 1. Embedding API (`/api/v1/users`)
- **주요 기능**: 사용자 데이터의 벡터화
- **핵심 역할**: 
  - 코사인 유사도 기반 사용자 데이터 계산
  - 사용자 간 관심사 및 성향 벡터 저장
- **ChromaDB 연동**: 
  - 생성된 벡터 데이터 저장

### 2. Tuning API (`/api/v2/tuning?userId={userId}&category={category}`)
- **주요 기능**: 관심사 기반 카테고리별 유사한 사용자 매칭 프로세스
- **핵심 역할**:
  - 유사도 기반 매칭 알고리즘 구현
  - 추천 상대방 리스트 생성
- **ChromaDB 연동**:
  - Embedding API에서 저장된 벡터 데이터 활용
  - 사용자 간 최적의 매칭 후보 조회
- _**`/api/v1/tuning?userId={userId}` 버전**: 카테고리 분류 미적용된 사용자 매칭 프로세스_


### 3. News API (`/api/v2/report`)
- **주요 기능**: 매칭 결과 콘텐츠 생성
- **핵심 역할**:
  - 매칭된 사용자 정보 기반 뉴스 형식 리포트 생성
  - 매일 특정시간대에 튜닝 리포트 제공
- **연동 특징**:
  - Tuning API의 매칭 결과 활용
  - 흥미로운 매칭 스토리 콘텐츠화

### 4. Censoring API (`/api/v3/cleanbot`)
- **주요 기능**: 대화 내용 필터링
- **핵심 역할**:
  - 부적절한 언어 자동 검열
  - 안전한 대화 환경 유지
- **연동 특징**:
  - 부적절한 콘텐츠 차단 및 알림

### 데이터 흐름
1. 사용자 데이터 → Embedding API
2. 벡터화된 데이터 → ChromaDB 저장
3. Tuning API에서 매칭 알고리즘 실행
4. 매칭 결과 → News API 콘텐츠 생성
5. 대화 진행 중 Censoring API 실시간 모니터링


<br>






## API 호출 및 응답 예시

_참조 : [사용자 정보 관련 ENUM 데이터](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A0%A8-ENUM-%EB%8D%B0%EC%9D%B4%ED%84%B0)_
### `/api/v1/users` - POST
> 유저의 개인정보, 키워드, 관심사를 임베딩 벡터화하기 위한 회원 정보 수집
#### Request
```
{
    "userId": 1,
    "emailDomain":"kakaotech.com"
    "gender":"남자",
    "ageGroup":"AGE_20S",
    "MBTI": "ESTP",
    "religion": "NON_RELIGIOUS",
    "smoking": "NO_SMOKING",
    "drinking": "SOMETIMES",
    "personality": [ "KIND", "INTROVERTED" ],
    "preferredPeople": [ "NICE_VOICE", "DOESNT_SWEAR", "PASSIONATE" ],
    "currentInterests": [ "BAKING", "DRAWING", "PLANT_PARENTING"],
    "favoriteFoods": [ "FRUIT", "WESTERN", "STREET_FOOD" ],
    "likedSports": [ "BOWLING", "BILLIARDS", "YOGA" ],
    "pets": [ "FISH", "HAMSTER", "RABBIT" ],
    "selfDevelopment": [ "READING", "STUDYING", "CAFE_STUDY" ],
    "hobbies": [ "GAMING", "MUSIC" ]
}
```
* `userId` : 유저 식별용 ID
* `emailDomain` : 유저간 조직 구분용 이메일 도메인
* `gender` : 성별
* `ageGroup` : 연령대
* `MBTI` : MBTI 분류
* `religion` : 종교
* `smoking` : 흡연 정도
* `drinking` : 음주 정도
* `personality` : 본인의 성향
* `preferredPeople` : 선호하는 상대 성향
* `currentInterests` : 요즘 관심사
* `favoriteFoods` : 좋아하는 음식
* `likedSports` : 좋아하는 운동
* `pets` : 반려동물
* `selfDevelopment` : 자기계발
* `hobbies` : 취미


#### Response
```
{
    "code" : "EMBEDDING_REGISTER_SUCCESS",
    "data" : null
}
```

### `/api/v1/users` - PUT
> 유저의 개인정보, 키워드, 관심사에 변경사항이 있을시 임베딩 벡터 재계산을 위한 회원 정보 수집
#### Request
```
{
    "userId": 1,
    "emailDomain":"kakaotech.com"
    "gender":"남자",
    "ageGroup":"AGE_20S",
    "MBTI": "ESTP",
    "religion": "NON_RELIGIOUS",
    "smoking": "NO_SMOKING",
    "drinking": "SOMETIMES",
    "personality": [ "KIND", "INTROVERTED" ],
    "preferredPeople": [ "NICE_VOICE", "DOESNT_SWEAR", "PASSIONATE" ],
    "currentInterests": [ "BAKING", "DRAWING", "PLANT_PARENTING"],
    "favoriteFoods": [ "FRUIT", "WESTERN", "STREET_FOOD" ],
    "likedSports": [ "BOWLING", "BILLIARDS", "YOGA" ],
    "pets": [ "FISH", "HAMSTER", "RABBIT" ],
    "selfDevelopment": [ "READING", "STUDYING", "CAFE_STUDY" ],
    "hobbies": [ "GAMING", "MUSIC" ]
}
```

#### Response
```
{
    "code" : "EMBEDDING_MODIFY_SUCCESS",
    "data" : null
}
```

### `/api/v1/users/{user_id}` - DELETE
> 유저가 회원탈퇴시 임베딩 벡터를 삭제
#### Response
```
{
    "code" : "EMBEDDING_DELETE_SUCCESS",
    "data" : null
}
```

### `/api/v1/tuning?userId={userId}`, `/api/v2/tuning?userId={userId}&category={category}` - GET
> 유저가 매칭 추천을 원할시 같은 조직 내 유저 중 매칭점수가 높은 순으로 정렬하여 결과 반환
#### Response
```
{
  "code": "TUNING_SUCCESS",
  "data": {
     "userIdList": [30, 1, 5, 6, 99, 56]    
    }
}
```
* `userIdList` : 매칭점수가 높은 순으로 최대 100명까지의 리스트

### `/api/v2/report` - POST
> 매칭된 두 유저의 정보로부터 튜닝 리포트를 생성
#### Request
```
{
   "category":"FRIEND",
   "userA" : {  
       "MBTI" : "ISTJ",
       "religion": "NON_RELIGIOUS",
       "smoking": "NO_SMOKING",
       "drinking": "SOMETIMES",
       "personality": [ "KIND", "INTROVERTED" ],
       "preferredPeople": [ "NICE_VOICE", "DOESNT_SWEAR", "PASSIONATE" ],
       "currentInterests": [ "BAKING", "DRAWING", "PLANT_PARENTING"],
       "favoriteFoods": [ "FRUIT", "WESTERN", "STREET_FOOD" ],
       "likedSports": [ "BOWLING", "BILLIARDS", "YOGA" ],
       "pets": [ "FISH", "HAMSTER", "RABBIT" ],
       "selfDevelopment": [ "READING", "STUDYING", "CAFE_STUDY" ],
       "hobbies": [ "GAMING", "MUSIC" ]
   },
   "userB" : {  
       "MBTI" : "ENFP",
       "religion": "CHRISTIANITY",
       "smoking": "SOMETIMES",
       "drinking": "SOMETIMES",
       "personality": [ "NICE", "CALM" ],
       "preferredPeople": [ "CUTE", "PASSIONATE" ],
       "currentInterests": [ "NETFLIX", "DRAWING" ],
       "favoriteFoods": [ "TTEOKBOKKI", "WESTERN", "BAKERY" ],
       "likedSports": [ "GOLF", "YOGA" ],
       "pets": [ "WANT_TO_HAVE" ],
       "selfDevelopment": [ "READING", "DIET" ],
       "hobbies": [ "OUTDOOR", "MUSIC", "INSTRUMENT" ]
   }
}
```
* `category` : 매칭 유형 
* `userA` & `userB` : 매칭된 두 사람(두 유저를 구분하기 위함. 특정 유저를 가리키는 키 아님)


#### Response
```
{
  "code" : "TUNING_REPORT_SUCCESS",
  "data" : {
    "title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!",
    "content": "이번 주, 새로운 연결이 성사되었습니다!\n\n하지만… 누군지 바로 알려드릴 순 없죠😉\n\n지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!\n\n## 🧩 힌트 #1 – MBTI 궁합이 심상치 않다?!\n**이번 커플의 MBTI 조합은 바로…INTJ와 ENFP!**\n과묵한 전략가와 자유로운 영혼의 만남이라니…완벽한 상극 속 케미, 기대해도 좋겠죠?\n\n## 🎯 힌트 #2 – 공통 interests 발견!\n두 사람 모두 \"디지털 드로잉\"과 \"넷플릭스 심야 감상\"을 즐긴다고 해요.\n새벽에 그림 그리며 나누는 대화…혹시 예술혼이 불타오르는 중?\n\n## 💬 힌트 #3 – 대화가 끊이질 않았다\n* 서로 나눈 대화만 **17회**!\n* 이쯤 되면 '그냥 친구'는 아닌 듯?\n* 매일매일, 새로운 이야기를 쌓아가는 중이라는 소문입니다.\n\n> 📡 **Stay Tuned!** \"다음 소식을 기대해 주세요!\""
   }
}
```
* `title` : 생성된 튜닝 리포트의 제목
* `content`: 생성된 튜닝 리포트의 내용(마크다운 형식)


### `/api/v3/cleanbot` - POST
> 대화 내용 입력시 부적절한 내용 감지
#### Request
```
{
  "text": "이런 XX, 당장 내 눈 앞에서 꺼져!",
}
```
* `text` : 필터링할 텍스트 내용

#### Response
```
{
  "code" : "CENSORED_SUCCESS",
  "data" : {
       "result": true
   }
}
```
* `result` : 대화 내용 중 부적절한 내용 포함 여부(True/False)

FUNCTION_NAME 리스트

| Request Method | URL | FUNCTION_NAME(Uppercase only) |
|----------|----------|------|
| POST | `/api/v1/users` | EMBEDDING_REGISTER
| PUT | `/api/v1/users` | EMBEDDING_MODIFY
| DELETE | `/api/v1/users/{userId}` | EMBEDDING_DELETE
| GET | `/api/v1/tuning/{userId}` | TUNING
| GET | `/api/v2/tuning?userId={userId}&category={category}` | TUNING
| POST | `/api/v3/cleanbot` | CENSORED
| POST | `/api/v2/report`  | TUNING_REPORT


<br>
응답코드

| 상태 코드 | 메세지 | 설명 |
|----------|----------|------|
| 200 | {FUNCTION_NAME}_SUCCESS | 요청 성공
| 201 | {FUNCTION_NAME}_CREATED | 생성 성공 |
| 400 | {FUNCTION_NAME}_BAD_REQUEST | 잘못된 요청 형식 또는 필수 파라미터 누락 |
| 404 | {FUNCTION_NAME}_NOT_FOUND | 지정 리소스 찾을 수 없음 |
| 409 | {FUNCTION_NAME}_CONFLICT | 요청 충돌 |
| 500 | {FUNCTION_NAME}_INTERNAL_SERVER_ERROR | 서버 처리 중 예기치 않은 오류 발생 |

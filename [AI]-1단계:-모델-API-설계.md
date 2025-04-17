[API 설계서](https://docs.google.com/spreadsheets/d/1bCaIb_QRHuS8CImXIkQiq05IkFpvobnwKbt4H5vilZE/edit?usp=sharing)
현재 진행중

## 목차
* [1. 튜닝 추천 시스템](#튜닝-추천-시스템)
* [2. 채팅 클린봇](#채팅-클린봇)
* [3. 튜닝 리포트 생성](#튜닝-리포트-생성)

<br><br>

> API 역할 및 연동 관계 다이어그램

```mermaid
graph TD
    A[사용자] -->|가입/수정/탈퇴| B[Embedding API]
    B -->|코사인 유사도 계산 및 저장| C[ChromaDB]
    A -->|추천 사용자 요청| D[Tuning API]
    D -->|유사도 기반 사용자 조회| C
    C -->|유사도 높은 사용자 정보| D
    D -->|추천 사용자 제공| A
    E[백엔드 시스템] -->|매칭 리스트 제공| F[NEWS API]
    F -->|AI 리포트 생성| F
    F -->|Tuning 리포트 제공| E
    E -->|뉴스/리포트 표시| A

```


## 튜닝 추천 시스템

### 1. API 엔드포인트 목록 및 기능

엔드포인트 목록 | 기능 설명
-- | --
/embedding/register | 회원가입시 벡터 DB 추가
/embedding/modify | 회원정보수정시 벡터 DB 수정
/embedding/delete | 회원탈퇴시 벡터 DB 삭제
/tuning/{user_id} | 튜닝 추천

<br>

### 2. API 입/출력 명세서

엔드포인트 #1
- **URL**: `/embedding/register`
- **Method**: POST
- **설명**: 이 엔드포인트의 기능 설명

#### 요청 형식
```json
{
  "user_id": "Long[]",
  "MBTI": "String[]",
  "common_interests": "String[]"
}
```
엔드포인트 #2
- **URL**: `/embedding/modify`
- **Method**: PUT
- **설명**: 이 엔드포인트의 기능 설명

#### 요청 형식
```json
{
  "user_id": "Long[]",
  "MBTI": "String[]",
  "common_interests": "String[]"
}
```

엔드포인트 #3
- **URL**: `/embedding/delete`
- **Method**: DELETE
- **설명**: 이 엔드포인트의 기능 설명

#### 요청 형식
```json
{
  "user_id": "Long[]",
  "MBTI": "String[]",
  "common_interests": "String[]"
}
```

엔드포인트 #4
- **URL**: `/tuning/{user_id}`
- **Method**: GET
- **설명**: 이 엔드포인트의 기능 설명

#### 요청 형식
```json
{
  "user_id": "Long[]",
  "MBTI": "String[]",
  "common_interests": "String[]"
}
```

> 응답코드

| 상태 코드 | 메세지 | 설명 |
|----------|----------|------|
| 201 | tuning_success | 성공 |
| 400 | tuning_bad_request | 클라이언트 오류 |
| 500 | tuning_internal_server_error | 내부 서버 오류 |

<br>

### 3. API 역할 및 연동 관계

상단 다이어그램 참고

<br>

### 4. API 호출 및 응답 예시

> 호출 예시
```python

```

> 응답 예시
```python

```




<br><br>

## 채팅 클린봇

### 1. API 엔드포인트 목록 및 기능

엔드포인트 목록 | 기능 설명
-- | --
/chat/check | 대화 내용 입력시 부적절한 내용 감지

<br>

### 2. API 입/출력 명세서

엔드포인트
- **URL**: `/chat/check`
- **Method**: POST
- **설명**: 이 엔드포인트의 기능 설명

#### 요청 형식
```json
{
  "user_id": "Long[]",
  "MBTI": "String[]",
  "common_interests": "String[]"
}
```

> 응답코드

| 상태 코드 | 메세지 | 설명 |
|----------|----------|------|
| 201 | tuning_success | 성공 |
| 400 | tuning_bad_request | 클라이언트 오류 |
| 500 | tuning_internal_server_error | 내부 서버 오류 |

<br>

### 3. API 역할 및 연동 관계

상단 다이어그램 참고

<br>

### 4. API 호출 및 응답 예시

> 호출 예시
```python

```

> 응답 예시
```python

```


<br><br>

## 튜닝 리포트 생성


### 1. API 엔드포인트 목록 및 기능

엔드포인트 목록 | 기능 설명
-- | --
/report | 매칭된 두 사용자의 정보를 기반으로 튜닝 리포트를 생성

<br>

### 2. API 입/출력 명세서

엔드포인트
- **URL**: `/report`
- **Method**: POST
- **설명**: 매칭된 두 사용자의 정보(MBTI, 종교, 스포츠, 취미 등)를 기반으로 뉴스 제목, 뉴스 내용 형식의 튜닝 리포트를 생성

#### 요청 형식(예시)
```
{
   "userA" : {  
       "MBTI" : "ISTJ",
       "religion": "NON_RELIGIOUS",
       "smoking": "NO_SMOKING",
       "drinking": "SOMETIMES",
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
* `userA` & `userB` : 매칭된 두 사람(두 유저를 구분하기 위함. 특정 유저를 가르키는 키가 아님)
* `MBTI` : MBTI 분류
* `religion` : 종교
* `smoking` : 흡연 정도
* `drinking` : 음주 정도
* `preferredPeople` : 선호하는 상대 성향
* `currentInterests` : 요즘 관심사
* `favoriteFoods` : 좋아하는 음식
* `likedSports` : 좋아하는 운동
* `pets` : 반려동물
* `selfDevelopment` : 자기계발
* `hobbies` : 취미

#### 응답 형식(예시)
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

응답코드

| 상태 코드 | 메세지 | 설명 |
|----------|----------|------|
| 201 | TUNING_REPORT_SUCCESS | 튜닝 리포트 생성 성공 |
| 400 | TUNING_REPORT_BAD_REQUEST | 잘못된 요청 형식 또는 필수 파라미터 누락 |
| 500 | TUNING_REPORT_INTERNAL_SERVER_ERROR | 서버 처리 중 예기치 않은 오류 발생 |

<br>

### 3. API 역할 및 연동 관계

상단 다이어그램 참고

<br>

### 4. API 호출 및 응답 예시

호출 예시
```
curl -X POST http://localhost:8000/generate-comic \
  -H "Content-Type: application/json" \
  -d '{
    "user_id" : [1, 2],
    "MBTI" : ["ISTJ", "ENFP"],
    "common_interests" : ["그림그리기", "드라마"]
  }'
```

응답 예시
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "news_success",
  "data" : {
    "title": "📢 [속보] 누가 누구랑? 이번 주 새롭게 연결된 인연 공개!",
    "content": "이번 주, 새로운 연결이 성사되었습니다!\n\n하지만… 누군지 바로 알려드릴 순 없죠😉\n\n지금부터 공개되는 힌트 3가지, 눈 크게 뜨고 확인하세요!\n\n## 🧩 힌트 #1 – MBTI 궁합이 심상치 않다?!\n**이번 커플의 MBTI 조합은 바로…INTJ와 ENFP!**\n과묵한 전략가와 자유로운 영혼의 만남이라니…완벽한 상극 속 케미, 기대해도 좋겠죠?\n\n## 🎯 힌트 #2 – 공통 interests 발견!\n두 사람 모두 \"디지털 드로잉\"과 \"넷플릭스 심야 감상\"을 즐긴다고 해요.\n새벽에 그림 그리며 나누는 대화…혹시 예술혼이 불타오르는 중?\n\n## 💬 힌트 #3 – 대화가 끊이질 않았다\n* 서로 나눈 대화만 **17회**!\n* 이쯤 되면 '그냥 친구'는 아닌 듯?\n* 매일매일, 새로운 이야기를 쌓아가는 중이라는 소문입니다.\n\n> 📡 **Stay Tuned!** \"다음 소식을 기대해 주세요!\"",
    }
}
```

> 에러 응답 예시(400)

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "code" : "TUNING_REPORT_BAD_REQUEST",
  "data" : null
}
```

> 에러 응답 예시(500)

```
HTTP/1.1 500 Internal Server Error
Content-Type: application/json

{
  "code" : "TUNING_REPORT_INTERNAL_SERVER_ERROR",
  "data" : null
}
```

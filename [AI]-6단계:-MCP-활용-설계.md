## 목차
* [1. MCP 도입 배경](#MCP-도입-배경)
* [2. MCP 도입 설계도](#MCP-도입-설계도)
* [3. MCP 프로토콜 상 메시지 포맷](#MCP-프로토콜-상-메시지-포맷)
* [4. 기대효과와 적용상의 어려움 및 극복 방안](#기대효과와-적용상의-어려움-및-극복-방안)
* [5. 장기적 확장성 및 기능 구현에 미치는 영향](#장기적-확장성-및-기능-구현에-미치는-영향)
* [6. 결론 및 고찰](#결론-및-고찰)

<br><br>



# MCP 도입 배경

## 서비스 개요

TUNING은 조직 내부 사용자 간의 자연스럽고 부담 없는 소통을 돕는 소셜 매칭 서비스이다.

본 서비스는 AI 기반으로 다음과 같은 기능을 제공한다:

- 사용자 관심사 기반 임베딩 벡터화 및 유사도 검색을 통한 매칭
- 부적절한 내용을 검열하는 대화 모니터링 기능
- 매칭된 사용자 정보를 기반으로 뉴스 콘텐츠 생성

이 중 특히 **뉴스 콘텐츠 생성 서비스**는 LLM 모델을 활용하여 매칭된 두 사용자의 프로필 정보를 바탕으로 흥미로운 튜닝 리포트를 생성하여 유저들의 관심을 모으는 중요한 역할을 한다.

## 문제점

- 각 외부 API마다 별도의 연동 코드 작성 필요로 개발 복잡성 증가
- 카테고리별 특성에 맞는 최신 외부 정보 활용 필요
- MBTI 조합과 같은 카테고리간 복잡한 연결 관계에 대한 정보 필요
- 일괄적 접근으로 인한 단일적인 콘텐츠 생성 능력

## MCP 도입 목적

모델 컨텍스트 프로토콜(MCP)은 LLM이 외부 도구나 데이터 소스와 상호작용할 때 표준화된 방식으로 Context를 주고받을 수 있도록 하는 프로토콜이다. 튜닝 리포트 생성 서비스에 MCP를 도입하는 주요 목적은 다음과 같다:

1. **개발 및 유지보수 효율성**: 표준화된 접근 방식을 통한 코드 복잡성 감소 및 재사용성 증가
2. **콘텐츠 품질 향상**: 외부 정보 소스를 활용한 더 풍부하고 정확한 튜닝 리포트 생성
3. **콘텐츠 생성 프로세스 개선**: 단계별 생성 과정에 따른 콘텐츠 생성 능력
4. **LLM 모델과 외부 도구 간 표준화된 상호작용**: 튜닝 리포트 생성 시 필요한 다양한 외부 데이터 소스와 도구를 일관된 방식으로 통합

<br>

# MCP 도입 설계도
> FastAPI 기반 LLM 서버가 MCP Client로서 동작하여 뉴스 콘텐츠 생성에 필요한 기능들을 MCP Server로서 호출

```mermaid
flowchart TD
    A[튜닝 API 요청] --> B[FastAPI]
    B --> C[tuning_report_service.py]
    C <--> D[MCP 서버]
    
    subgraph "MCP 서버"
    D --> E1[Sequential Thinking]
    D --> E2[Google Search]
    D --> E3[YouTube]
    D --> E4[Spotify]
    end
    
    E2 --> G[웹 검색 결과]
    E3 --> H[동영상 트렌드 정보]
    E4 --> I[음악 트렌드 정보]
    C --> K[결과 반환]
    K --> L[튜닝 리포트 생성]
```

<br>

# MCP를 통해 연동한 외부 도구/서비스 목록과 각 연동 목적

> 각 도구는 튜닝 리포트 생성 과정의 특정 측면을 담당하며, MCP 프로토콜을 통해 통합적으로 운영<br>
> 특히 Sequential Thinking을 통해 체계적인 추론 과정을 수행하고, 다양한 외부 서비스(Google Search, YouTube, Spotify 등)의 최신 정보를 활용하여 풍부하고 시의적절한 튜닝 리포트를 생성

도구/서비스 | 연동 목적 | 상세 기능
-- | -- | --
Sequential Thinking | 복잡한 추론 단계를 체계적으로 수행 | • 매칭된 두 사용자의 프로필을 단계적으로 분석<br>• 공통점/차이점을 논리적으로 추출하고 연결성 발견<br>• 흥미로운 스토리라인을 구조화된 사고 과정으로 개발<br>• 단계별 추론을 통한 고품질 튜닝 리포트 생성
Google Search MCP Server | 웹 검색을 통한 최신 정보 및 맥락 수집 | • 사용자 관심사 기반 최신 정보 검색<br>• 매칭된 주제에 대한 배경 정보 및 트렌드 수집<br>• 공통 관심사에 대한 시의성 있는 소식이나 이벤트 정보 통합
YouTube MCP Server | 동영상 콘텐츠 트렌드 및 추천 정보 통합 | • 매칭된 관심사 관련 인기 YouTube 콘텐츠 조회<br>• 최신 영상 트렌드를 튜닝 리포트에 반영<br>• 두 사용자가 함께 즐길 수 있는 콘텐츠 추천
Spotify MCP Server | 음악 취향 분석 및 최신 트렌드 통합 | • 사용자들의 음악 관련 관심사 분석<br>• 공통 음악 취향 기반 최신 발매 앨범이나 플레이리스트 정보 수집<br>• 음악 취향 기반의 대화 주제 제안




<br>

# MCP 프로토콜 상 메시지 포맷

### 1. Sequential Thinking 도구 요청/응답

**요청:**

```json
{
  "request_id": "seq-456",
  "tool": "sequential_thinking",
  "action": "analyze",
  "parameters": {
    "user_a_profile": {
      "MBTI": "ISTJ",
      "interests": ["DRAWING", "MUSIC", "GAMING"],
      "personality": ["INTROVERTED", "LOGICAL"]
    },
    "user_b_profile": {
      "MBTI": "ENFP",
      "interests": ["MUSIC", "OUTDOOR", "PHOTOGRAPHY"],
      "personality": ["EXTROVERTED", "CREATIVE"]
    },
    "analysis_steps": ["common_interests", "personality_compatibility", "conversation_topics", "activity_suggestions"]
  },
  "context": {
    "category": "FRIEND",
    "generation_goal": "engaging_tuning_report"
  }
}

```

**응답:**

```json
{
  "request_id": "seq-456",
  "status": "success",
  "result": {
    "data": {
      "reasoning_steps": [
        {
          "step": "common_interests",
          "analysis": "두 사용자는 'MUSIC'이라는 공통 관심사를 가지고 있습니다. ISTJ 사용자는 논리적이고 체계적인 음악 감상을, ENFP 사용자는 감성적이고 다양한 장르 탐색을 선호할 가능성이 높습니다."
        },
        {
          "step": "personality_compatibility",
          "analysis": "ISTJ와 ENFP는 상반된 성격 유형이지만, 이론적으로 서로 보완적인 관계를 형성할 수 있습니다. 내향적/외향적, 논리적/감성적 특성이 서로 균형을 이룰 수 있습니다."
        },
        {
          "step": "conversation_topics",
          "analysis": "음악을 중심으로 한 대화가 자연스러울 것입니다. ISTJ의 게임 관심사와 ENFP의 야외 활동 관심사가 서로에게 새로운 경험을 소개하는 기회가 될 수 있습니다."
        },
        {
          "step": "activity_suggestions",
          "analysis": "라이브 음악 공연 관람, 음악을 감상하며 진행하는 그림 활동, 야외 사진 촬영 등이 두 사용자가 함께 즐길 수 있는 활동입니다."
        }
      ],
      "conclusion": "상반된 성격 특성을 가졌지만 음악이라는 강한 공통 관심사를 중심으로 흥미로운 대화와 활동을 공유할 수 있는 잠재력이 있는 매칭입니다."
    },
    "metadata": {
      "reasoning_depth": "medium",
      "confidence": "high",
      "processing_time": "1.8s"
    }
  }
}

```

### 2. Google Search MCP Server 요청/응답

**요청:**

```json
{
  "request_id": "search-123",
  "tool": "google_search",
  "action": "search",
  "parameters": {
    "query": "최신 음악 트렌드 K-pop 인디 밴드 2025",
    "num_results": 3,
    "search_type": "news"
  },
  "context": {
    "related_interests": ["MUSIC", "K-POP", "INDIE"],
    "purpose": "tuning_report_enrichment"
  }
}

```

**응답:**

```json
{
  "request_id": "search-123",
  "status": "success",
  "result": {
    "data": {
      "search_results": [
        {
          "title": "2025년 K-인디 신에서 주목해야 할 5개 밴드",
          "snippet": "올해 음악 시장에서 가장 혁신적인 사운드를 선보이는 신예 인디 밴드들...",
          "source": "음악저널",
          "published_date": "2025-04-02"
        },
        {
          "title": "서울 언더그라운드 음악 페스티벌, 다음 달 개최 예정",
          "snippet": "5월 둘째 주말, 홍대 지역에서 30개 이상의 인디 밴드가 참여하는 대규모 페스티벌이...",
          "source": "문화뉴스",
          "published_date": "2025-04-15"
        },
        {
          "title": "스트리밍 시대의 K-인디: 디지털 플랫폼에서 글로벌 팬덤 확장",
          "snippet": "국내 인디 밴드들이 스포티파이, 유튜브 뮤직을 통해 해외 팬층 확보에 성공...",
          "source": "테크투데이",
          "published_date": "2025-03-28"
        }
      ],
      "search_stats": {
        "total_results": 157000,
        "search_time": "0.42s"
      }
    },
    "metadata": {
      "query_expansion": true,
      "content_freshness": "very_recent"
    }
  }
}

```

### 3. YouTube MCP Server 요청/응답

**요청:**

```json
{
  "request_id": "yt-789",
  "tool": "youtube",
  "action": "get_trending",
  "parameters": {
    "category": "music",
    "region": "KR",
    "limit": 2,
    "keywords": ["indie", "live performance"]
  },
  "context": {
    "user_interests": ["MUSIC", "INDIE"],
    "purpose": "content_recommendation"
  }
}

```

```json
{
  "request_id": "yt-789",
  "status": "success",
  "result": {
    "data": {
      "trending_videos": [
        {
          "title": "혁오(HYUKOH) - Full Live Session at Seoul Forest",
          "channel": "한국인디음악채널",
          "views": 1250000,
          "published_date": "2025-04-01",
          "trending_rank": 3,
          "description": "봄맞이 특별 공연으로 서울숲에서 진행된 혁오의 어쿠스틱 라이브 세션"
        },
        {
          "title": "새소년 - '여름깃' 라이브 클립",
          "channel": "인디스테이션",
          "views": 890000,
          "published_date": "2025-04-10",
          "trending_rank": 12,
          "description": "새앨범 발매 기념 특별 라이브 영상, 봄과 여름 사이의 감성을 담은 퍼포먼스"
        }
      ],
      "trending_topics": ["어쿠스틱 라이브", "봄 콘서트", "인디 페스티벌"]
    },
    "metadata": {
      "data_timestamp": "2025-04-23T08:30:00Z",
      "category_popularity": "rising"
    }
  }
}

```

<br>

# 기대효과와 적용상의 어려움 및 극복 방안

## 기대되는 이점

### 1. 콘텐츠 품질 향상

- Sequential Thinking을 통한 체계적이고 논리적인 추론으로 고품질 콘텐츠 생성
- Google Search, YouTube, Spotify 등의 외부 서비스에서 최신 트렌드 정보를 통합하여 시의성 있는 콘텐츠 제공
- 사용자 관심사에 맞는 실시간 웹 정보를 활용한 맥락이 풍부한 튜닝 리포트 생성

### 2. 실시간 정보 통합

- Google Search를 통한 최신 뉴스, 트렌드, 이벤트 정보 접근
- YouTube, Spotify 등의 인기 콘텐츠 및 트렌드 반영
- 사용자 관심사 관련 실시간 정보를 반영한 콘텐츠 제공

### 3. 개발 효율성 향상

- 모든 외부 서비스를 동일한 MCP 프로토콜로 통합하여 일관된 개발 경험 제공
- 새로운 정보 소스(예: 다른 소셜 미디어 플랫폼, 뉴스 API 등) 추가가 용이
- 단계별 추론 과정과 정보 수집 과정의 모듈화로 개발 및 테스트 효율성 증가

## 적용상의 어려움 및 극복 방안

### 1. 초기 개발 비용

**어려움**: MCP 도입을 위한 초기 설계 및 구현에 상당한 리소스 필요

**극복 방안**: 핵심 기능부터 시작하여 점진적으로 확장 및 도입

### 2. 성능 오버헤드

**어려움**: 추가적인 통신 및 처리 레이어로 인한 성능 저하 가능성

**극복 방안**: 병렬 처리 가능한 작업의 비동기 실행으로 전체 지연 시간 감소

### 3. 외부 도구 의존성 관리

**어려움**: 다양한 외부 도구와 API에 대한 의존성 관리 복잡성

**극복 방안**: 특정 도구 실패 시 대체 전략 구현


<br>


# 장기적 확장성 및 기능 구현에 미치는 영향

### 1. 콘텐츠 다양화 지원

- 본 서비스는 텍스트 기반의 튜닝 리포트에 중점을 두고 있으나, 향후 이미지, 차트 등 다양한 형태의 콘텐츠로 확장 가능
- 이는 사용자 경험을 풍부하게 하고 정보 전달력을 높일 수 있음

### 2. 카테고리 확장 유연성

- 현재 몇 가지 기본 카테고리를 지원하고 있지만, 향후 더 세분화된 카테고리 도입 필요

### 3. 사용자 경험 개인화

- 사용자 피드백, 선호도 분석, 콘텐츠 소비 패턴 등을 통합하여 더 정교한 콘텐츠 경험을 제공할 수 있는 기반 제공
- 생성된 튜닝 리포트를 기반으로 추가 콘텐츠나 활동을 추천하는 기능

<br>

# 결론 및 정리

TUNING 서비스의 튜닝 리포트 생성 부분에 MCP를 도입함으로써, 현재의 문제점을 해결하고 더 높은 품질의 콘텐츠를 더 효율적으로 생성할 수 있는 기반을 마련할 수 있습니다. 초기 도입 비용과 학습 곡선이라는 도전 과제가 있지만, 장기적인 관점에서 MCP는 콘텐츠 품질 향상, 개발 효율성 증가, 모델 유연성 확보, 프로세스 개선 등 다양한 측면에서 큰 이점을 제공할 것으로 예상됩니다.

특히, 콘텐츠 다양화, 카테고리 확장, 개인화 등 서비스의 장기적 발전 방향을 고려할 때, MCP 도입은 전략적으로 올바른 선택이라고 판단됩니다. 단계적 접근 방식을 통해 도입 위험을 최소화하면서 MCP의 이점을 최대한 활용하는 전략을 추진하는 것이 권장됩니다.

따라서, TUNING 서비스의 **튜닝 리포트 생성 부분에 대한 MCP 도입**을 추진하고, 이를 통해 사용자에게 더 가치 있고 개인화된 콘텐츠 경험을 제공할 것을 제안합니다.


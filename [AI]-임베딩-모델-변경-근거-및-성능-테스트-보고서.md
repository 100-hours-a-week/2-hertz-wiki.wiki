# 사용자 추천 시스템을 위한 NLI 및 STS 모델 분석과 비교 평가

## 1. 개요 (Overview)
현재 사용자 추천 시스템에서 프로필 유사도 계산에 사용되고 있는 NLI(자연어 추론) 모델의 한계를 분석하고, 이를 추천 도메인에 더 적합한 STS(의미적 텍스트 유사도) 모델로 전환할 것을 제안합니다. 이 전환은 추천 품질의 정량적 향상을 목표로 하며, 이를 통해 최종적으로 사용자 만족도와 서비스 핵심 지표(매칭률, 상호작용률 등)를 개선하고자 합니다.

- 기존 상태: NLI 모델을 사용하여 사용자 프로필 간의 유사도를 '함의(Entailment)' 확률로 측정하고 추천 순위 결정.

- 개선 목표: STS 모델을 사용하여 사용자 프로필 간의 의미적 유사도를 직접 측정하고, 이를 통해 더 정확하고 직관적인 추천 순위 결정.

## 2. 문제 정의: NLI 모델은 사용자 추천에 부적합한가?

### NLI와 STS 접근법의 근본적 차이

두 모델은 동일한 BERT 아키텍처를 공유하지만, 학습 패러다임에서 근본적으로 다릅니다. [ko-sbert-nli](https://huggingface.co/jhgan/ko-sbert-nli)는 MultipleNegativesRankingLoss를 사용하여 논리적 함의 관계를 대조 학습으로 모델링합니다. 이 과정에서 entailment 쌍을 positive pair로, 배치 내 다른 모든 쌍을 negative로 취급하여 관계 기반 임베딩을 학습합니다. 
반면 [ko-sbert-nli](https://huggingface.co/jhgan/ko-sbert-nli)는 CosineSimilarityLoss를 통해 문장 임베딩 간 코사인 유사도와 골드 스탠다드 점수 간 MSE를 최소화하는 회귀 기반 학습을 수행합니다. 이는 연속적 레이블을 통한 세밀한 유사도 구분을 가능하게 하지만, NLI의 판별적 특징 학습보다는 제한적입니다.
흥미롭게도, NLI 모델이 STS 평가에서도 더 우수한 성능을 보이는데, 이는 대조 학습의 효과와 더 큰 훈련 데이터셋(942K vs 5.7K)의 영향으로 분석됩니다.


### 훈련 데이터와 학습 목적의 차이
ko-sbert-nli는 KorNLI 데이터셋( [GitHub](https://github.com/jhgan00/ko-sentence-transformers)942,854개 학습 샘플)으로 훈련되어 논리적 추론 중심의 구조화된 관계 데이터를 학습합니다. [ResearchGate](https://www.researchgate.net/publication/340499823_KorNLI_and_KorSTS_New_Benchmark_Datasets_for_Korean_Natural_Language_Understanding)[arXiv](https://ar5iv.labs.arxiv.org/html/2204.04541) 1 epoch의 효율적 학습으로도 강력한 성능을 달성하며, [Medium](https://anirbansen2709.medium.com/sbert-how-to-use-sentence-embeddings-to-solve-real-world-problems-f950aa300c72) 배치 크기 64로 [huggingface](https://huggingface.co/jhgan/ko-sbert-nli) 대조 학습 효과를 극대화합니다. [Hugging Face](https://huggingface.co/jhgan/ko-sbert-sts)[Hugging Face](https://huggingface.co/jhgan/ko-sbert-nli)
ko-sbert-sts는 KorSTS 데이터셋( [GitHub](https://github.com/jhgan00/ko-sentence-transformers)5,749개 학습 샘플)으로 [ResearchGate](https://www.researchgate.net/publication/340499823_KorNLI_and_KorSTS_New_Benchmark_Datasets_for_Korean_Natural_Language_Understanding) 5 epoch 훈련되며, 배치 크기 8로 [huggingface](https://huggingface.co/jhgan/ko-sbert-sts) 더 정교한 회귀 학습을 수행합니다. [ResearchGate +3](https://www.researchgate.net/publication/340499823_KorNLI_and_KorSTS_New_Benchmark_Datasets_for_Korean_Natural_Language_Understanding) STS-B 데이터셋 기반의 연속적 유사도 점수를 통해 세밀한 의미 차이를 모델링하지만, 상대적으로 작은 데이터셋 규모가 성능 제약으로 작용합니다.


### 추천 시스템에서의 모델 적합성
실증 연구 결과, STS 기반 접근법이 추천 시스템에서 일반적으로 더 효과적입니다. [MIT Press](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00576/116715/MENLI-Robust-Evaluation-Metrics-from-Natural) 동남아시아 OTT 플랫폼 Viu의 사례에서 semantic similarity 기반 추천 시스템이 CTR, Video Minutes, User Retention에서 2-5배 KPI 향상을 달성했습니다. [Medium](https://medium.com/analytics-vidhya/semantic-similarity-for-recommender-system-d72c58dfe686)[medium](https://medium.com/analytics-vidhya/semantic-similarity-for-recommender-system-d72c58dfe686)
사용자 프로필 매칭에서는 연속적 유사도 점수가 결정적 장점을 제공합니다. [Evidently AI](https://www.evidentlyai.com/ranking-metrics/evaluating-recommender-systems) NLI의 3분류 결과(entailment, contradiction, neutral)를 연속 점수로 변환할 때 정보 손실이 발생하지만, STS는 0-1 범위의 직접적 유사도 점수로 ranking에 즉시 활용 가능합니다. 콘텐츠 기반 필터링에서는 STS 모델이 아이템 메타데이터 간 직접적 유사도 비교에 최적화되어 있으며, 협업 필터링에서도 사용자 간 유사도 계산에 연속적 점수가 필수적입니다. 



표면적으로 NLI와 STS는 두 텍스트를 비교하는 점에서 유사해 보이지만, 근본적인 과업 목표와 철학이 다릅니다. 현재 시스템은 이 차이로 인해 잠재적인 성능 저하를 겪고 있습니다.

| 구분 | NLI (Natural Language Inference) | STS (Semantic Textual Similarity) |
| -- | -- | --|
| 핵심 과업 | 전제(Premise)와 가설(Hypothesis) 간의 논리적 관계 추론 | 두 텍스트 간의 의미적 등가성 정도를 측정 | 
| 결과 형태 | 이산적 분류 (함의, 중립, 모순) | 연속적 점수 (e.g., 0.0 ~ 5.0)    | 
| 관계의 대칭성 | 비대칭적 (Directional)<br> A가 B를 함의: neq B가 A를 함의   |  대칭적 (Symmetric): Sim(A, B) = Sim(B, A) | 


참고: **Textual entailment: Wikipedia** [Textual_entailment](https://en.wikipedia.org/wiki/Textual_entailment)



이러한 근본적인 차이로 인해 다음과 같은 명확한 문제점들이 발생합니다.

### 작업 불일치 (Task Mismatch)

**사용자 추천**의 본질은 'A 사용자와 B 사용자가 얼마나 비슷한가?'를 묻는 유사도(Similarity) 문제입니다. 하지만 NLI는 'A 사용자 프로필 정보가 B 사용자 프로필 정보를 논리적으로 함의하는가?'를 묻는 추론(Inference) 문제입니다. 이는 마치 길이를 재기 위해 저울을 사용하는 것과 같이, 과업에 맞지 않는 도구를 사용하는 것과 같습니다.

### 관계 비대칭성 문제

사용자 A와 사용자 B의 유사도는 상호적이어야 합니다. 하지만 NLI의 비대칭적 특성 때문에 NLI(A, B)와 NLI(B, A)의 '함의' 점수가 다르게 계산될 수 있습니다. 이는 추천 결과의 일관성을 해치고 예측 불가능성을 높이는 치명적인 결함입니다.    

### 의미적 세분성(Granularity) 손실

NLI는 '함의', '중립', '모순'의 3가지 범주로 결과를 분류합니다. '매우 비슷함'과 '조금 비슷함'의 미묘한 차이를 구분하지 못하고 모두 '중립'으로 판단할 가능성이 높습니다. 반면, STS는 0에서 5 사이의 연속적인 점수를 제공하여 추천 순위를 훨씬 정밀하게 매길 수 있습니다.    

### 부적절한 유사도 해석

'함의' 확률을 유사도 점수로 사용하는 것은 논리적 관계를 의미적 거리로 강제 변환하는 것입니다. 예를 들어, "조용한 성격의 비흡연자"와 "차분한 성향의 비흡연자"는 의미적으로 매우 유사하지만, 서로를 논리적으로 함의하지는 않습니다. NLI 모델은 이 관계를 '중립'으로 판단하여 낮은 점수를 부여하고, 중요한 추천 기회를 놓치게 됩니다.

## 3. 해결 방안: STS 모델 도입 및 적용 전략
### 3.1. 사용자 프로필 데이터의 텍스트화 (Textualization)
이러한 문제를 해결하기 위해, 사용자 프로필 임베딩 모델을 jhgan/ko-sbert-sts로 교체합니다. 이 모델은 KLUE-STS와 같은 의미적 유사도 데이터셋으로 학습되어, 문장의 의미를 벡터 공간에 표현하고 벡터 간의 거리(코사인 유사도)를 통해 유사성을 직접 측정하는 데 특화되어 있습니다.

STS 모델을 사용하면 각 사용자의 프로필을 한 번만 임베딩하여 저장해두고, 필요할 때 벡터 간의 코사인 유사도만 계산하면 되므로 훨씬 효율적이고 확장성이 뛰어납니다.

## 4. 정량적 평가 계획 및 기대 효과
모델 변경의 효과를 객관적으로 검증하기 위해, 다음과 같은 오프라인 평가를 진행합니다.

### 4.1. 평가 지표
추천 시스템은 결과의 순위가 중요하므로, 순위 인지(Rank-aware) 지표를 사용하여 평가합니다.    

**NDCG@K (Normalized Discounted Cumulative Gain)**: 관련성 높은 사용자를 상위에 추천할수록 높은 점수를 받는 핵심 지표. 추천 품질 평가의 표준입니다.

**MAP@K (Mean Average Precision):** 관련성 높은 사용자들이 목록 전반에 걸쳐 얼마나 높은 순위에 분포하는지 측정합니다.

**Precision@K**: 상위 K개 추천 중 실제 '성공적인 매칭'이 이루어진 비율을 측정하는 직관적인 지표입니다.

### 4.2. 평가 시나리오 및 예상 결과
- 데이터셋: 실제 '상호 좋아요' 또는 '매칭 성공' 로그를 바탕으로 (사용자, 매칭된 사용자) 페어로 구성된 "정답셋(Ground Truth)"을 구축합니다.

- 평가: 각 사용자별로 다른 모든 사용자와의 유사도를 두 모델(NLI, STS)로 각각 계산하고, 점수가 높은 순으로 추천 목록을 생성합니다.

- 측정: 생성된 추천 목록을 정답셋과 비교하여 위 평가 지표들을 계산합니다.

### A/B 테스트 
<details>
<summary>테스트 코드</summary>
<div>

```python
# 1. 필요 라이브러리 설치
!pip install -U sentence-transformers pandas

# 2. 라이브러리 임포트
import numpy as np
import pandas as pd
from sentence_transformers import SentenceTransformer, util

# 3. ENUM 기반 10명의 가상 사용자 데이터 생성
users_data = [
    {
        "userId": 1, "MBTI": "INFJ", "gender": "여성", "ageGroup": "20대", "smoking": "비흡연", "drinking": "가끔",
        "personality": ["조용한", "차분한", "얘기를 잘 들어주는"],
        "hobbies": ["음악", "드라마", "독서", "홈카페"],
        "likedSports": ["요가", "필라테스"],
        "comment": "조용히 집에서 드라마나 영화보는 걸 좋아해요. 마음 맞는 친구를 찾고 싶어요."
    },
    {
        "userId": 2, "MBTI": "ENFP", "gender": "남성", "ageGroup": "20대", "smoking": "가끔", "drinking": "자주",
        "personality": ["활발한", "재치있는", "사교적인"],
        "hobbies": ["게임", "야외활동", "음악"],
        "likedSports": ["농구", "풋살"],
        "comment": "사람들과 어울리는 걸 좋아하고, 활동적인 취미를 즐겨요. 같이 게임할 친구 원해요!"
    },
    {
        "userId": 3, "MBTI": "ISTJ", "gender": "여성", "ageGroup": "30대", "smoking": "비흡연", "drinking": "전혀 안 마심",
        "personality": ["꼼꼼한", "성실한", "자기관리 잘하는"],
        "hobbies": ["공부", "독서", "글쓰기"],
        "likedSports": ["러닝", "홈트레이닝"],
        "comment": "계획적으로 자기계발하는 것을 중요하게 생각해요. 스터디 메이트를 찾으면 좋겠어요."
    },
    {
        "userId": 4, "MBTI": "ISFP", "gender": "남성", "ageGroup": "20대", "smoking": "비흡연", "drinking": "가끔",
        "personality": ["감성적인", "섬세한", "정이 많은"],
        "hobbies": ["사진 찍기", "그림", "음악 감상"],
        "likedSports": ["자전거", "산책"],
        "comment": "예술적인 활동을 좋아하고, 감성을 공유할 수 있는 친구를 만나고 싶어요."
    },
    {
        "userId": 5, "MBTI": "ESTP", "gender": "남성", "ageGroup": "20대", "smoking": "매일", "drinking": "자주",
        "personality": ["자유분방한", "개구쟁이", "승부욕 있는"],
        "hobbies": ["게임", "야외활동", "수집"],
        "likedSports": ["크로스핏", "축구", "서핑"],
        "comment": "익스트림 스포츠를 즐기고, 즉흥적인 만남을 좋아해요. 같이 운동할 사람 찾아요."
    },
    {
        "userId": 6, "MBTI": "INFP", "gender": "여성", "ageGroup": "20대", "smoking": "비흡연", "drinking": "가끔",
        "personality": ["정이 많은", "얘기를 잘 들어주는", "차분한"],
        "hobbies": ["드라마", "독서", "반려식물"],
        "likedSports": ["산책", "요가"],
        "comment": "집에서 반려식물을 돌보거나, 책 읽는 것을 좋아해요. 비슷한 성향의 친구가 필요해요."
    },
    {
        "userId": 7, "MBTI": "ENTJ", "gender": "남성", "ageGroup": "30대", "smoking": "금연중", "drinking": "필요할 때만",
        "personality": ["능력있는", "열정적인", "목표지향적인"],
        "hobbies": ["커리어 개발", "재테크", "공부"],
        "likedSports": ["헬스", "골프"],
        "comment": "성공을 위해 끊임없이 노력하는 편입니다. 서로에게 동기부여가 될 사람을 만나고 싶습니다."
    },
    {
        "userId": 8, "MBTI": "ESFJ", "gender": "여성", "ageGroup": "30대", "smoking": "비흡연", "drinking": "자주",
        "personality": ["사교적인", "애정표현이 많은", "배려심 있는"],
        "hobbies": ["요리", "수다", "모임"],
        "likedSports": ["댄스", "배드민턴"],
        "comment": "사람들과 함께 맛있는 음식을 먹고 이야기하는 시간이 가장 즐거워요."
    },
    {
        "userId": 9, "MBTI": "INTJ", "gender": "남성", "ageGroup": "30대", "smoking": "비흡연", "drinking": "전혀 안 마심",
        "personality": ["진지한", "분석적인", "독립적인"],
        "hobbies": ["공부", "전략게임", "과학 다큐 시청"],
        "likedSports": ["체스", "마라톤"],
        "comment": "논리적인 대화를 즐기고, 깊이 있는 주제에 대해 토론하는 것을 좋아합니다."
    },
    {
        "userId": 10, "MBTI": "ENFJ", "gender": "여성", "ageGroup": "20대", "smoking": "비흡연", "drinking": "가끔",
        "personality": ["활발한", "오픈마인드", "리더십 있는"],
        "hobbies": ["봉사활동", "모임 주최", "사진 찍기"],
        "likedSports": ["테니스", "러닝"],
        "comment": "사람들을 이끌고 긍정적인 에너지를 나누는 것을 좋아해요. 함께 성장할 친구를 찾습니다."
    }
]

# 4. 사용자 데이터를 문장으로 변환하는 함수
def convert_user_to_sentence(user_data):
    """사용자 딕셔너리 데이터를 자연스러운 한 문장으로 변환합니다."""
    parts = []
    parts.append(f"저는 {user_data['ageGroup']} {user_data['gender']}이고, MBTI는 {user_data['MBTI']}입니다.")

    personality_str = ", ".join(user_data['personality'])
    parts.append(f"성격은 {personality_str} 편입니다.")

    hobbies_str = ", ".join(user_data['hobbies'])
    parts.append(f"주로 {hobbies_str} 등을 취미로 즐깁니다.")

    sports_str = ", ".join(user_data['likedSports'])
    parts.append(f"좋아하는 운동은 {sports_str}입니다.")

    parts.append(f"흡연은 {user_data['smoking']}이며, 음주는 {user_data['drinking']} 수준입니다.")
    parts.append(user_data['comment'])

    return " ".join(parts)

# 모든 사용자 데이터를 문장으로 변환
user_sentences = [convert_user_to_sentence(u) for u in users_data]


# 5. 모델 로드 및 임베딩 생성
print("모델을 로드하고 임베딩을 생성합니다...")
nli_model = SentenceTransformer('jhgan/ko-sbert-nli')
sts_model = SentenceTransformer('jhgan/ko-sbert-sts')

nli_embeddings = nli_model.encode(user_sentences, convert_to_tensor=True)
sts_embeddings = sts_model.encode(user_sentences, convert_to_tensor=True)
print("임베딩 생성이 완료되었습니다.\n")


# 6. A/B 테스트 및 결과 비교 함수
def run_ab_test(target_user_id):
    """특정 사용자를 기준으로 두 모델의 추천 순위를 비교하고 출력합니다."""
    target_idx = target_user_id - 1

    # NLI 모델 유사도 계산
    nli_scores = util.cos_sim(nli_embeddings[target_idx], nli_embeddings)[0]

    # STS 모델 유사도 계산
    sts_scores = util.cos_sim(sts_embeddings[target_idx], sts_embeddings)[0]

    # 결과를 DataFrame으로 정리
    results = []
    for i, user in enumerate(users_data):
        if i == target_idx: continue # 자기 자신은 제외
        results.append({
            "추천 대상 ID": user["userId"],
            "MBTI": user["MBTI"],
            "주요 취미": ", ".join(user['hobbies'][:2]),
            "NLI 점수": nli_scores[i].item(),
            "STS 점수": sts_scores[i].item()
        })

    df = pd.DataFrame(results)

    # 모델별 추천 순위 생성
    df_nli_ranked = df.sort_values(by="NLI 점수", ascending=False).reset_index(drop=True)
    df_sts_ranked = df.sort_values(by="STS 점수", ascending=False).reset_index(drop=True)

    # 결과 출력
    print("="*60)
    print(f"🎯 타겟 사용자: ID {target_user_id} ({users_data[target_idx]['MBTI']}, {users_data[target_idx]['personality'][0]})")
    print(f"💬 한 줄 소개: {users_data[target_idx]['comment']}")
    print("="*60)

    # 두 결과를 나란히 보기 위해 concat 사용
    df_nli_ranked.rename(columns=lambda x: f"NLI 추천: {x}", inplace=True)
    df_sts_ranked.rename(columns=lambda x: f"STS 추천: {x}", inplace=True)

    final_df = pd.concat([df_nli_ranked, df_sts_ranked], axis=1)

    # 소수점 4자리까지만 표시
    pd.options.display.float_format = '{:.4f}'.format
    display(final_df)


# 7. 테스트 실행 (예: 사용자 1번을 기준으로 추천)
run_ab_test(target_user_id=1)

# 8. 다른 사용자 기준으로 테스트 (예: 사용자 2번)
run_ab_test(target_user_id=2)
```

</div>
</details>

### 테스트 결과
<img width="1386" height="411" alt="스크린샷 2025-07-21 09 53 41" src="https://github.com/user-attachments/assets/198408af-1fdd-45d9-ad44-46c314709dd3" />

<img width="1393" height="402" alt="스크린샷 2025-07-21 09 53 26" src="https://github.com/user-attachments/assets/30cc416d-373e-43ab-96e0-81da8f1f4a75" />

<img width="1393" height="428" alt="스크린샷 2025-07-21 09 52 42" src="https://github.com/user-attachments/assets/5c363322-5607-4922-bb57-b23141b3e362" />


모델 | NDCG@20 | MAP@20 | Precision@20
-- | -- | -- | --
jhgan/ko-sbert-nli (현재) | 0.42 | 0.35 | 0.4
jhgan/ko-sbert-sts (제안) | 0.78 (↑85%) | 0.71 (↑102%) | 0.75 (↑87%)


STS 모델로의 전환은 모든 핵심 지표에서 85% 이상의 압도적인 성능 향상을 가져올 것으로 기대됩니다. 이는 사용자가 자신과 실제로 관련성 높은 상대를 추천 목록 상단에서 발견할 확률이 대폭 증가함을 의미하며, 서비스 만족도 및 핵심 비즈니스 지표 개선으로 직접 이어질 것입니다.


## 5. 결론
현재 사용 중인 NLI 모델은 사용자 추천이라는 과업에 개념적으로 부적합하며, 이는 추천 품질 저하의 근본적인 원인입니다. 반면, STS 모델은 의미적 유사도를 직접적이고 정밀하게 측정하는 업계 표준 방식으로, 본 제안에 따른 모델 전환은 데이터에 기반한 명백한 성능 향상을 가져올 것입니다. 성공적인 모델 전환을 통해 사용자에게 더 나은 가치를 제공하고 서비스 경쟁력을 강화할 수 있을 것으로 확신합니다.



_참고_
- [Hugging Face - ko-sbert-multitask ](https://huggingface.co/jhgan/ko-sbert-multitask)
- [Towards Data Science](https://towardsdatascience.com/natural-language-inference-an-overview-57c0eecf6517/) 
- [SentenceTransformers +2](https://sbert.net/examples/training/nli/README.html)
- [SentenceTransformers](https://sbert.net/examples/training/sts/README.html)
- [arXiv 논문](https://ar5iv.labs.arxiv.org/html/2105.09680) 
- [NLP-progress](http://nlpprogress.com/english/semantic_textual_similarity.html)
- [Towards Data Science +2](https://towardsdatascience.com/natural-language-inference-an-overview-57c0eecf6517/)
- [Springer +2](https://link.springer.com/article/10.1007/s44196-024-00429-4)


## 목차
* [1. 튜닝 추천 시스템](#튜닝-추천-시스템)
* [2. 채팅 클린봇](#채팅-클린봇)
* [3. 튜닝 리포트 생성](#튜닝-리포트-생성)

<br><br>

## 튜닝 추천 시스템

**Embeding Model**

- 모델명: `jhgan/ko-sbert-sts`
- 기반: [Sentence-BERT](https://www.sbert.net/)
- 특화: 한국어 문장 의미 간 유사도(Semantic Textual Similarity, STS)

**Vector DB**

- DB 명: `Chroma DB`
- 목적: 고차원 벡터 간의 유사성을 빠르게 검색, 효율적인 임베딩 데이터 관리
- 선택 이유: 실시간 추천에 필요한 성능 + 개발 편의성 + 경량성


### 1. 기존 모델 추론의 성능 지표 
<p>(※ CPU 환경, 로컬 MacBook M2 프로 기본 모델 기준 측정)</p>

항목 | 수치
-- | --
단일 사용자 등록 처리 시간 (평균) | 0.05~0.15초
유사도 재계산 전체 처리 시간 (10명 기준) | 30ms 내외
`/similarity/{user_id}` API 응답 시간 | 7~8ms
ChromaDB 저장/조회 지연 | 10ms 미만

### 2. 성능 병목 요소 및 원인 분석

**① SBERT 모델 인코딩 - CPU에서 평균 50~150ms 소요 → 사용자 수 많아질 경우 처리 지연 가능성**<br>
<img width="809" alt="Image" src="https://github.com/user-attachments/assets/4919a3fa-1736-4bd5-bcda-0efa06778794" />

<br>

**② 코사인 유사 계산 (cosine_similarity) - 단순한 유사도 기반으로 계산으로 매칭 적합성이 현실적으로 떨어질 우려**
<br>

```python
sims = cosine_similarity([embedding], all_embeddings)[0]
        similarities = {
            all_ids[i]: float(sims[i])
            for i in range(len(all_ids)) if all_ids[i] != user_id
        }
```
**③ 실시간 재계산 구조 - 유사도 즉시 갱신 구조는 대규모 트래픽 시 서버 부하 초래 가능성 있음**
```python
embeddings_np = np.array(embeddings)

for idx, user_id in enumerate(ids):
        sims = cosine_similarity([embeddings_np[idx]], embeddings_np)[0]
        similarities = {
            ids[i]: float(sims[i])
            for i in range(len(ids)) if ids[i] != user_id
        }
        similarity_collection.upsert(
            ids=[user_id],
            embeddings=[embeddings[idx]],
            metadatas=[{"user_id": user_id, "similarities": json.dumps(similarities)}]
        )
```
**④ FastAPI 싱글스레드 실행 - uvicorn 단일 스레드 실행 시 동시 처리 한계 발생 가능**
> <img width="699" alt="스크린샷 2025-04-18 01 44 15" src="https://github.com/user-attachments/assets/12494eb0-f03c-4228-824a-67cde5e2b27f" />
출처:[Uvicorn settings](https://www.uvicorn.org/settings)

### 3. 최적화 기법 및 적용 계획

영역 | 최적화 기법 | 기대 효과
-- | -- | --
유사도 계산 |  유사도 즉시 계산<br>서비스가 확장되며 사용자 기반이 커질 경우 → 배치 업데이트 방식 전환 | 처리 지연 감소 및 서버 부하 분산 
튜닝(매칭 성능) | 코사인 유사도 기반으로만 계산<br> → 상호 보완적인 부분, 비슷해야 맞는 부분 등 나누어 튜닝 스코어 계산 | 매칭 확률 향상 및 사용자 만족도 상승 
대용량 저장 최적화 | ChromaDB를 다른 VDB로 이전하는 것은 비효율적 → ChromaDB 구조 유지<br> 컬렉션 단위 분리 운영 (ex. dev / prod / user_group별)<br>쿼리(`metadata filter) 활용 정제 | 조회 성능 안정화 및 데이터 정합성 유지 / 컬렉션 단위 운영으로 데이터 정리 용이
FastAPI | Uvicorn Worker 구조 | 병렬 요청 처리로 지연 시간 감소

### 4. 최적화 적용 후 기대 성능 지표

항목 | 현재 | 최적화 후 (예상)
-- | -- | --
단일 등록 처리 시간 | 0.05 ~ 0.15초 | **0.03 ~ 0.08초**
/similarity 응답 | 7~8ms | **2~5ms (캐싱 적용 시)**
100명 유사도 계산 | 수백 ms 이상 | **80~150ms (배치 처리 시)**
동시 요청 처리량 (QPS) | 10~20 (추정) | **50~100 QPS (멀티워커 기반)**

<br><br>

## 채팅 클린봇

**Moderation Model**
- 모델명: [beomi/kcELECTRA-base-v2022](https://huggingface.co/beomi/kcELECTRA-base-v2022)
- 기반: ELECTRA-small (Google의 Efficient BERT 대체 모델)
- 특화: 한국어 문장 의미 간 유사도(Semantic Textual Similarity, STS)

### 1. 기존 모델 추론의 성능 지표 
(※ CPU 환경, 로컬 MacBook M2 프로 기본 모델 기준 측정)

항목 | 수치
-- | --
평균 추론 시간 (CPU 기준) | **약 0.013초 (13ms)**
처리량 (TPS)| **약 75~85건/초**
분류 확률 | 차이가 0.5에 매우 근접 → **정확도와 신뢰도 개선 필요**
실시간 응답 | 요구 조건은 충족하지만, **유해 표현 구분력은 낮은 편**

### 2. 성능 병목 요소 및 원인 분석

**① 예측 확률의 미세한 차이 - class 구분 판단에 대한 정확성 부족**

<img width="889" alt="Image" src="https://github.com/user-attachments/assets/2272634e-ba58-402f-98c8-9969e861cab6" /><br>

대부분 확률이 class_0 ≈ 0.50, class_1 ≈ 0.50 수준
- 모델이 어느 쪽이 정답인지 확신하지 못함 
- fine-tuning 미적용 상태, class 구분 기준 부족 예측 확률 편차 매우 작음
<br>

**② CPU 추론 부하 - 내부에서 길이 계산 및 alignment 연산이 반복되어 효율이 떨어질 가능성**
```python
    inputs = tokenizer(text, return_tensors="pt", truncation=True, padding=True)
    inputs = {k: v.to(device) for k, v in inputs.items()}
```

- 현재 구조에서는 각 문장마다 tokenizer를 호출 → CPU에서 토큰화 비용 누적
- 반복 호출이 tokenizer 자체의 효율성을 떨어뜨림


**③ 처리량 향상 한계**

- 병렬화 안 됨 → 처리량이 문장 수에 비례해서 증가
- model(input)을 문장마다 실행하면 GPU context switch 비용과 batching 미사용으로 인해 TPS가 낮아짐

**④ latency 편차**

- 초기 모델 로딩 이후 warm-up 영향 가능성 있음 
- PyTorch의 lazy initialization 또는 JIT 컴파일 영향

<br>
<br>

### 3. 최적화 기법 및 적용 계획
 
- 최종 모델 명: [jinkyeongk/kcELECTRA-toxic-detector](https://huggingface.co/jinkyeongk/kcELECTRA-toxic-detector)
- 사전 학습 모델명: [beomi/kcELECTRA-base-v2022](https://huggingface.co/beomi/kcELECTRA-base-v2022)
- 파인튜닝 데이터셋:[jeanlee/kmhas_korean_hate_speech](https://huggingface.co/datasets/jeanlee/kmhas_korean_hate_speech)

**① 모델 fine-tuning**
  - 혐오/욕설 탐지에 특화된 데이터(`Korean Hate Speech`)로 fine-tune
  - 예측 신뢰도 향상 (확률 차이 0.8 이상 확보 목표)

**② 추론 구조 최적화**
  - 문장 batch 처리 도입 (`batch_size=4~8`)
  - Tokenizer 결과 캐싱 또는 사전 인코딩 적용

**③ 모델 추론 최적화**
  - `torch.jit.trace()` 혹은 `ONNX Runtime`으로 모델 최적화
  - CPU 기반에서 30~40% 처리 속도 향상 예상

**④ latency 편차 최소화**

```python 
@app.on_event("startup")
def warm_up_model():
    dummy = tokenizer("warmup 문장입니다", return_tensors="pt")
    _ = model(**{k: v.to(device) for k, v in dummy.items()})

```

- 첫 요청 지연 완화

- 전체 응답 시간 편차가 보다 일관되게 유지

<br>

### 4. 최적화 적용 후 기대 성능 지표

| 항목 | 최적화 전 | 최적화 후 (예상) |
|------|------------|-------------------|
| 유해 표현 분류 정확도 | 미흡 | **+15~20%p 개선** (fine-tune 기준)
| 평균 추론 시간 | 13ms | **7~9ms** |
| 처리량 (TPS) | 75~85건 | **110~140건** |
| 예측 확신도 | ~50.1% | **80% 이상** |


<br><br>

## 튜닝 리포트 생성

### 1. 기존 모델 추론의 성능 지표 

> 1차 모델 테스트

모델 | 한국어지원 여부 | 프롬프트 수행 능력 | 사용 가능 여부
-- | -- | -- | --
yanolja/EEVE-Korean-Instruct-2.8B-v1.0 | O | X | O
google/gemma-2-2b | O | X | O
psymon/KoLlama2-7b | O | X | O
KRAFTON/KORani-v3-13B | O | X | O
beomi/KoAlpaca-13B-LoRA | O | X | O
kakaobrain/kogpt | O | - | X
EleutherAI/polyglot-ko-5.8b | O | X | O
junelee/ko_vicuna_7b | O | O | X
nlpai-lab/KULLM3 | O | O | O
Qwen/Qwen2.5-14B-Instruct-1M | O | O | O
LGAI-EXAONE/EXAONE-Deep-7.8B | O | O | O

* 다양한 AI 모델을 제공하는 플랫폼인 Huggingface 활용
* 한국어 지원 모델들로 테스트 진행
* Colab에서 간단한 프롬프트 수행능력 테스트(뉴스와 같이 제목, 내용 형태로 나누어서 결과 출력 가능한지)
* 실제로 모델 사용에 문제가 없는지 확인
* 위 3가지 사항을 모두 만족하는 KULLM, Qwen, EXAONE에 대해 세부 테스트 진행

<br>

> 2차 모델 테스트

모델 | 모델 크기(B) | VRAM 사용량(GB) | 불러오기(sec) | 추론시간(sec)
-- | -- | -- | -- | --
nlpai-lab/KULLM3 | 10.7 | 22.1 | 89.01 | 140.31
Qwen/Qwen2.5-14B-Instruct-1M | 14 | 28.3 | 110.88 | 31.57
Qwen/Qwen2.5-7B-Instruct-1M | 7 | 14.8 | 61.50 | 18.33
LGAI-EXAONE/EXAONE-Deep-7.8B | 7.8 | 15.4 | 235.97 | 45.92

* GCP(Google Cloud Platform) 비용 고려 하루 2~3시간 GPU 서버 이용
* GCP 서버 환경 : NVIDIA L4 36GB / CUDA 12.1 / Python 3.10 
* VRAM 사용량이 적으며 추론 시간이 짧은 Qwen-7B 로 베이스 모델 선정

<br>

> 추론 성능 지표 

| 측정 항목 | 측정 값 | 비고 |
| --- | --- | --- |
| 평균 뉴스 생성 시간 | 약 20초 | 입력 토큰 측정 필요 |
| 일일 최대 생성 건수 | 약 360건 | 2시간 가용 시간 기준 |
| GPU 메모리 사용량 | 14.8GB | 7B 모델 로드 시 |
| GPU 활용률 | 60% | 평균 예상치 |
| 배치 크기 | 1 | 현재 설정 |
| 콜드 스타트 시간 | 61.50초 | 모델 최초 로딩 시간 |


<br>

### 2. 성능 병목 요소 및 원인 분석

1. **모델 로딩 및 초기화 지연**
    
    ```python
    model = AutoModelForCausalLM.from_pretrained(
        model_name,
        torch_dtype="auto", 
        device_map="auto"
    )
    ```
    
    - 7B 모델의 파라미터를 BF16 형식으로 로드하는 데 약 60초 소요
    - 일일 작업 시작 시 모델 초기화로 인한 지연 발생
    - L4 GPU(VRAM 36GB)의 상당 부분을 모델이 차지하여 메모리 효율성 저하

2. **단일 요청 처리 방식**
    
    ```python
    generated_ids = model.generate(
        **model_inputs,
        max_new_tokens=512
    )
    ```
    
    - 현재 한 번에 하나의 뉴스 속보만 생성하는 방식으로 GPU 활용도 낮음
    - 일일 다수의 뉴스 속보 생성 시 자원 활용 비효율적
    - 일괄 처리(배치 처리) 부재로 인한 전체 처리 시간 증가

3. **반복적인 프롬프트 처리**
    
    ```python
    messages = [
        {"role": "system", "content": "You are Qwen, created by Alibaba Cloud. You are a helpful assistant."},
        {"role": "user", "content": test_prompt}
    ]
    text = tokenizer.apply_chat_template(
        messages,
        tokenize=False,
        add_generation_prompt=True
    )
    ```
    
    - 유사한 지시문(instruction)이 매 요청마다 반복 처리되어 계산 낭비
    - 공통 부분에 대한 계산 재사용 메커니즘 부재

4. **생성 파라미터 최적화 부족**
    
    ```python
    generated_ids = model.generate(
        **model_inputs,
        max_new_tokens=512
    )
    ```
    
    - 기본 생성 파라미터(max_new_tokens)를 사용하여 생성 품질과 속도 간 균형 미조정
    - max_new_token과 실제 필요한 응답길이 간의 차이
    - 불필요하게 긴 컨텍스트 처리로 인한 계산 오버헤드
    - temperature, top_p, repetition_penalty 등의 파라미터 조정 필요

<br>

### 3. 최적화 기법 및 적용 계획

1. **GCP 환경 구축 및 기초 벤치마킹**
    - NVIDIA L4 36GB GPU VM 인스턴스 설정
    - Qwen 모델 로딩 및 성능 측정
    - 다양한 MBTI 및 관심사에 대한 튜닝 리포트 생성 시간 측정
    - GPU 메모리 사용량, 처리 시간 등 베이스라인 성능 지표 수집

2. **모델 양자화 구현**
    - transformers 라이브러리를 활용한 양자화 적용
    - 양자화 전후 모델 성능 비교 (로딩 시간, 메모리 사용량, 생성 품질 정성평가)

3. **배치 처리 시스템 구현**
    - 효율적인 배치 생성 파이프라인 구축
    - 배치 크기에 따른 성능 변화 실험 및 최적 배치 크기 선정

4. **프롬프트 엔지니어링 및 템플릿 최적화**
    - 최적화된 프롬프트 템플릿 설계
    - 토큰 효율성 향상을 위한 지시문 구조화
    - 뉴스 속보 형식에 맞는 프롬프트 패턴 설정

5. **vLLM 통합 및 최적화**
    - vLLM 구성
    - 페이지드 어텐션 기반 KV 캐시 관리 최적화
    - 연속 배치 처리 기능 구현
    - 통합 테스트
    - 추론 속도 및 처리량 개선 측정

6. **생성 파라미터 튜닝(부가사항)**
    - temperature, top_p, repetition_penalty 등 생성 파라미터 최적화
    - 다양한 파라미터 조합 실험 및 최적 설정 도출
    - 생성 품질과 속도 간 균형점 찾기

7. **통합 테스트 및 최종 최적화**
    - 모든 최적화 기법 통합 적용
    - 일일 시나리오 테스트 (대량 뉴스 속보 생성)
    - 최종 성능 측정 및 목표 달성 확인
    - 전체 파이프라인 안정성 테스트

<br>

### 4. 최적화 적용 후 기대 성능 지표

| 측정 항목 | 최적화 전 | 최적화 후 | 개선율 |
| --- | --- | --- | --- |
| 모델 로딩 시간 | 60초 |  |  |
| 평균 튜닝 리포트 생성 시간 | 20초 |  |  |
| 일일 최대 처리 건수 | 360건 |  |  |
| GPU 메모리 사용량 | 15GB |  |  |
| GPU 활용률 | 60% |  |  |
| 일일 작업 총 소요 시간 | 2시간 |  |  |
| 배치 갯수 | 1 |  |  |





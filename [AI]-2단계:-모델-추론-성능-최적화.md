## 목차
* [1. 튜닝 추천 시스템](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BAI%5D-2%EB%8B%A8%EA%B3%84%3A-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94/_edit#1-%ED%8A%9C%EB%8B%9D-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C)
* [2. 채팅 클린봇](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BAI%5D-2%EB%8B%A8%EA%B3%84%3A-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94/_edit#1-%ED%8A%9C%EB%8B%9D-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C)
* [3. 튜닝 리포트 생성](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BAI%5D-2%EB%8B%A8%EA%B3%84%3A-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94/_edit#1-%ED%8A%9C%EB%8B%9D-%EC%B6%94%EC%B2%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C)


## 1. 튜닝 추천 시스템

### 1. 기존 모델 추론의 성능 지표 
### 2. 성능 병목 요소 및 원인 분석
### 3. 최적화 기법 및 적용 계획
### 4. 최적화 적용 후 기대 성능 지표


## 2. 채팅 클린봇

### 1. 기존 모델 추론의 성능 지표 
### 2. 성능 병목 요소 및 원인 분석
### 3. 최적화 기법 및 적용 계획
### 4. 최적화 적용 후 기대 성능 지표

## 3. 튜닝 리포트 생성

### 1. 기존 모델 추론의 성능 지표 
모델 | 모델 크기(B) | VRAM 사용량(GB) | 불러오기(sec) | 추론시간(sec)
-- | -- | -- | -- | --
KULLM(고려대) | 10.7 | 22.1 | 89.01 | 140.31
Qwen(알리바바) | 14 | 28.3 | 110.88 | 31.57
Qwen(알리바바) | 7 | 14.8 | 61.50 | 18.33
Exaone(lg) | 7.8 | 15.4 | 235.97 | 45.92

> 코랩 환경에서 기본 동작 테스트 수행 결과로 추후 GCP VM 설정 후 재측정 예정

| 측정 항목 | 예상 값 | 비고 |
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
    - L4 GPU(24GB VRAM)의 상당 부분을 모델이 차지하여 메모리 효율성 저하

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
    - NVIDIA L4 24GB GPU VM 인스턴스 설정
    - Qwen 모델 로딩 및 성능 측정
    - 다양한 MBTI 및 관심사에 대한 튜닝 리포트 생성 시간 측정
    - GPU 메모리 사용량, 처리 시간 등 베이스라인 성능 지표 수집

2. **모델 양자화 구현(초기단계)**
    - transformers 라이브러리를 활용한 양자화 적용
    - 양자화 전후 모델 성능 비교 (로딩 시간, 메모리 사용량, 생성 품질 정성평가)

3. **배치 처리 시스템 구현(초기단계)**
    - 효율적인 배치 생성 파이프라인 구축
    - 배치 크기에 따른 성능 변화 실험 및 최적 배치 크기 선정

4. **프롬프트 엔지니어링 및 템플릿 최적화(중간단계)**
    - 최적화된 프롬프트 템플릿 설계
    - 토큰 효율성 향상을 위한 지시문 구조화
    - 뉴스 속보 형식에 맞는 프롬프트 패턴 설정

5. **vLLM 통합 및 최적화(중간단계)**
    - vLLM 구성
    - 페이지드 어텐션 기반 KV 캐시 관리 최적화
    - 연속 배치 처리 기능 구현
    - 통합 테스트
    - 추론 속도 및 처리량 개선 측정

6. **TODO: 스케일 아웃 아키텍처 구현(최종단계)**
    - (자료조사중…)

7. **생성 파라미터 튜닝(부가사항)**
    - temperature, top_p, repetition_penalty 등 생성 파라미터 최적화
    - 다양한 파라미터 조합 실험 및 최적 설정 도출
    - 생성 품질과 속도 간 균형점 찾기

8. **통합 테스트 및 최종 최적화**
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





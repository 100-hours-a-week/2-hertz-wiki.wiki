
# **배포 구성도**
![카카오테크 - Tuning 아키텍처-빅뱅배포 - 아키텍처 drawio](https://github.com/user-attachments/assets/5560102c-d26e-4e5a-a3cd-822d9a35ab24)

# **빅뱅 배포 계획 수립 및 분석**

## 1. 도입 배경

### 1.1 서비스 현황

현재 당사 서비스는 다음과 같은 구조로 운영되고 있습니다:

- **구성 요소**: 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서비스(FastAPI)
- **사용자 규모**: 일일 활성 사용자 약 100명
- **트래픽 패턴**: 특정 시간(튜닝 리포트 알림 전후)에 집중되며, 야간에는 비교적 낮음
- **배포 빈도**: 주 1회 정기 배포
- **개발팀 규모**: FE 1명, BE 2명, AI/ML 2명, 클라우드 엔지니어 2명


### 1.2 Big Bang 방식 선택 이유

### 리소스 제약

- 제품 개발에 집중하기 위해 자동화에 리소스를 투입하기 어려운 상황
- CI/CD 도입이나 인프라 확장보다 핵심 기능 개발의 ROI가 더 크다고 판단

### 기술적 고려사항

- 현재는 복잡한 마이크로서비스 구조가 아니며, 수작업으로도 충분히 관리 가능한 상태
- 팀 내 배포 자동화 경험이 제한적이며, 학습을 위한 시간 투자보다 실질적인 기능 구현이 우선

### 비즈니스적 판단

- 빠른 MVP 출시와 시장 반응 확보가 최우선 목표
- 다운타임 10~30분 수준은 현재 사용자 수와 서비스 중요도에 비추어 허용 가능한 리스크로 간주
- 향후 필요 시 점진적으로 CI/CD 및 무중단 배포 전략을 도입할 계획

---

## 2. 현행 배포 방식의 주요 문제점

### 2.1 시간과 효율성 측면

- **총 배포 소요 시간**: 평균 30~50분 소요
    - 프론트엔드: 8~18분 (의존성, 빌드 포함)
    - 백엔드: 8~18분 (코드량 증가로 점차 증가 중)
    - AI 서비스: 7~15분 (Python 환경 설정 영향)
- **서비스 중단**: 배포 시 평균 10~30분 간 전체 서비스 접근 불가
- **로드밸런서 활용 미흡**: AWS LB를 사용 중이나, Big Bang 방식 특성상 무중단 배포가 불가능하여 다운타임 발생

### 2.2 품질 및 안정성 리스크

- **인적 오류**: 수작업 과정에서 잘못된 명령 입력, 순서 착오 등의 가능성 존재
- **배포 순서 의존성**: API 변경 → FE 반영 등 순서가 중요하지만, 현재는 수동 조율
- **테스트 자동화 부족**: QA 자동화가 이뤄지지 않아, 기능 검증이 수동에 의존
- **긴급 대응력 저하**: 장애 발생 시 빠른 재배포나 롤백이 어려워 실서비스에 영향을 미칠 수 있음

### 2.3 환경 간 불일치 문제

- **로컬 vs 운영 환경 차이**: Java, Node, Python 버전 및 설정 차이로 인해 예기치 않은 실행 오류 발생
- **설정 파일 관리**: `.env`, config 파일을 수작업으로 복사하면서 누락, 오타 발생 가능
- **보안 키 관리 미흡**: 민감 정보가 명확하게 버전 관리되지 않음

---

## 3. 향후 확장성 관점에서의 제약

### 3.1 단기적 한계 (0~6개월 이내)

- **서비스 중단 문제**: 배포 시 사용자 경험 저하 → 이탈이나 불만으로 이어질 가능성
- **배포 안정성 부족**: 긴급 상황 발생 시 빠르게 대응할 수 있는 구조가 부재
- **개발 생산성 저하**: 한 번의 배포에 평균 30~50분 이상 소요, 주요 개발 일정에 지장 발생
- **검증 프로세스 미흡**: 수동 QA에 의존하면서 품질 이슈가 발생할 가능성 증가
- **운영 환경 불일치**: 로컬/운영 환경 차이로 인해 재현되지 않는 버그 발생

### 3.2 중장기적 한계 (6~12개월 이후)

- **기능 확장에 따른 배포 리스크 증가**
    
    기능 수 증가에 따라 전체 배포 범위가 커지고, 하나의 문제가 전체 서비스 중단으로 이어질 가능성이 높아짐
    
- **부분 배포 및 롤백 불가**
    
    특정 기능만을 빠르게 배포하거나 롤백할 수 없어, 사용자 피드백 반영과 오류 대응이 지연됨
    
- **아키텍처 고도화 대응 부족**
    
    실시간 채팅, 운영 기능 분리, EKS 전환 등 인프라 확장이 예정되어 있으나, 기존 수작업 방식으로는 이들을 효율적으로 배포/조율하기 어려움
    
- **비즈니스 민첩성 저하**
    
    수작업 기반으로는 반복적인 실험(A/B test)이나 피처 플래그 운영이 어려워, 제품 개선 속도에 제한이 생김
    

---

## **4. 결론 및 발전 방향**

Big Bang 방식의 수작업 배포는 초기 리소스 제약 속에서 빠른 개발과 출시를 가능하게 했지만,

**서비스 중단, 인적 오류, 환경 불일치, 확장성 부족** 등의 문제로 **지속 운영에는 한계**가 분명해졌습니다.

이에 따라 다음과 같은 단계적 개선이 필요합니다:

- **단기**: 배포 스크립트 정비, 체크리스트 도입, 환경 설정 자동화
- **중기**: Git 기반 CI/CD 도입, staging 환경 분리, Slack 알림 연동
- **장기**: EKS 기반 무중단 배포(Blue/Green), HPA 도입, 마이크로서비스 확장 준비

궁극적으로, **배포 자동화와 인프라 고도화는 서비스 신뢰성과 민첩성을 높이는 핵심 요소**이며,

이를 통해 더 빠르고 안정적인 기능 출시가 가능해질 것입니다.

---

# 📄 수작업 배포 절차 설명서 (우리 서비스 아키텍처 기반)

## 📌 서비스 개요

|항목|내용|
|---|---|
|배포 대상|전체 서비스 (프론트엔드 + 백엔드 + AI 서버)|
|아키텍처 구성|EC2 3대 운영: 프론트엔드(Next.js+Nginx), 백엔드(Spring Boot+MongoDB), AI 서버(FastAPI+ChromaDB)|
|배포 방식|개발자가 EC2에 수동 SSH 접속 → `git pull` → 서비스별 `deploy.sh` 실행|
|담당자|클라우드 팀 (2명)|
|평균 소요 시간|전체 약 15~20분|
|예상 다운타임|AI 서버와 Spring 서버 재시작 구간에서만 잠깐 (~3분 이내)|

---

## 🛠 사용 도구 및 환경

|도구/기술|용도|
|---|---|
|Git / GitHub|버전 관리 및 코드 동기화|
|SSH|EC2 원격 접속|
|Shell Script (`deploy.sh`)|배포 자동화|
|PM2 / Uvicorn|FastAPI 서버 실행|

## 🕒 배포 시점

|항목|내용|
|---|---|
|**배포 주기**|주 1회 정기 배포 (월요일 오전)|
|**긴급 배포**|기능 장애, 보안 패치 발생 시 수시 진행|
|**배포 시간대**|주간 23:30 ~ 00:00|
|**배포 소요 시간**|약 15~30분|
|**사전 공지**|Discord에 최소 6시간 전 공지|

## 👤 담당 역할

|역할|담당자|주요 업무|
|---|---|---|
|**배포 관리자**|클라우드 엔지니어 (toby/zero)|배포 실행 및 총괄|
|**서비스 오너**|백엔드 or AI|배포 승인 및 공지|
|**검증 담당자**|프론트|기능 확인 및 검증|

---

## 🚀 배포 절차 (서버별)

### ✅ 배포 사전 준비 체크리스트

- [ ] 코드 머지 완료 및 브랜치 최신 상태 확인
- [ ] 환경 변수 설정 확인 (`.env`)
- [ ] 배포 대상 서버 SSH 접근 확인
- [ ] SSH Key 확인
- [ ] 배포 일정 Discord 공지

### 1️⃣ 프론트엔드 EC2 (Next.js + Nginx)

|단계|설명|명령어|
|---|---|---|
|1|SSH 접속|`ssh -i key.pem ubuntu@<FRONT_IP>`|
|2|프로젝트 이동|`cd ~/frontend-repo`|
|3|`deploy.sh` 실행|`./deploy.sh`|

⏱ 소요: 약 3~5분 / 다운타임: 없음

---

### 2️⃣ 백엔드 EC2 (Spring Boot)

|단계|설명|명령어|
|---|---|---|
|1|SSH 접속|`ssh -i key.pem ubuntu@<BACKEND_IP>`|
|2|프로젝트 이동|`cd ~/backend-repo`|
|3|`deploy.sh` 실행|`./deploy.sh`|

⏱ 소요: 약 5~7분 / 다운타임: 약 1분

---

### 3️⃣ AI 서버 EC2 (FastAPI + ChromaDB)

|단계|설명|명령어|
|---|---|---|
|1|SSH 접속|`ssh -i key.pem ubuntu@<AI_IP>`|
|2|프로젝트 이동|`cd ~/ai-server`|
|3|`deploy.sh` 실행|`./deploy.sh`|

⏱ 소요: 약 5분 / 다운타임: 약 1분

---

## ✅ 전체 배포 체크리스트

|항목|완료 여부|비고|
|---|---|---|
|[ ] 프론트엔드 코드 Pull 완료||`git pull origin main` 수행 여부|
|[ ] 프론트엔드 빌드 성공||`npm run build` 오류 없는지|
|[ ] 프론트엔드 서비스 재시작 완료||`pm2 restart next` 또는 `systemctl restart nginx`|
|[ ] 백엔드 코드 Pull 완료||`git pull origin main` 수행 여부|
|[ ] 백엔드 빌드 성공||`./gradlew build` 오류 없는지|
|[ ] 백엔드 서버 재시작 완료||기존 프로세스 종료 후 재시작 확인|
|[ ] AI 서버 코드 Pull 완료||`git pull origin main` 수행 여부|
|[ ] 가상환경 활성화 완료||`source venv/bin/activate` 정상 동작 여부|
|[ ] AI 서버 재시작 완료||`uvicorn` 실행 확인|
|[ ] 에러 로그 확인||`tail -n 100 log.txt`로 에러 여부 확인|
|[ ] 배포 완료 보고||Discord 공유 (커밋 해시 포함)|

---

## ⏱ 예상 시간 및 다운타임 요약

|구간|평균 시간|다운타임|
|---|---|---|
|프론트엔드|3~5분|없음|
|백엔드|5~7분|3분 이내|
|AI 서버|4~5분|약 2분|
|**전체 합계**|약 15~20분|전체 중단은 없음 (단일 컴포넌트 수준만 일시 정지)|

---

## 📜 4. 배포 스크립트 예시

✅ 1. 프론트엔드(Next.js + Nginx)

```bash
#!/bin/bash
echo "🚀 [프론트엔드 배포 시작] $(date)"

# 롤백 분기
if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo "🔙 롤백 실행"
    git checkout $(cat prev-deploy.txt) || exit 1
  else
    echo "❌ 롤백 실패: prev-deploy.txt 없음"
    exit 1
  fi
else
  echo "📦 최신 코드 pull"
  git pull origin main || exit 1
fi

# ⬇️ 공통 작업: install → build → restart
echo "🔧 의존성 설치 및 빌드"
npm install || exit 1
npm run build || exit 1

echo "🔁 서비스 재시작"
pm2 restart next || sudo systemctl restart nginx

# ⬇️ 커밋 정보 저장 (배포 성공 시)
if [ "$1" != "--rollback" ]; then
  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
  git rev-parse HEAD > last-deploy.txt
  echo "📝 커밋 정보 저장 완료"
fi

echo "✅ 프론트엔드 배포 완료"
```

✅ 2. 백엔드(Spring Boot + MongoDB)

```bash
#!/bin/bash
echo "🚀 [백엔드(Spring Boot) 배포 시작] $(date)"

# 롤백 분기
if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo "🔙 롤백 실행 중... 이전 커밋으로 되돌립니다."
    git checkout $(cat prev-deploy.txt) || exit 1
  else
    echo "❌ 롤백 실패: prev-deploy.txt 파일이 없습니다."
    exit 1
  fi
else
  echo "📦 최신 코드 Pull"
  git pull origin main || exit 1

  # 이전 커밋 백업
  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
fi

# ⬇️ 공통 작업: 빌드 → 실행
echo "🔧 빌드 시작"
./gradlew build || exit 1

echo "🛑 기존 프로세스 종료"
pkill -f 'java'

echo "🚀 애플리케이션 실행"
nohup java -jar build/libs/app.jar > log.txt 2>&1 &

# 🎯 커밋 저장 (배포 성공 시만)
if [ "$1" != "--rollback" ]; then
  git rev-parse HEAD > last-deploy.txt
  echo "📝 커밋 정보 저장 완료"
fi

echo "✅ 백엔드 배포 완료"
```

✅ 3. AI 서버(FastAPI + Uvicorn + PM2)

```bash
#!/bin/bash
echo "🚀 [AI 서버(FastAPI + ChromaDB) 배포 시작] $(date)"

# 롤백 분기
if [ "$1" == "--rollback" ]; then
  if [ -f prev-deploy.txt ]; then
    echo "🔙 롤백 실행 중... 이전 커밋으로 되돌립니다."
    git checkout $(cat prev-deploy.txt) || exit 1
  else
    echo "❌ 롤백 실패: prev-deploy.txt 파일이 없습니다."
    exit 1
  fi
else
  echo "📦 최신 코드 Pull"
  git pull origin main || exit 1

  # 이전 커밋 백업
  if [ -f last-deploy.txt ]; then
    cp last-deploy.txt prev-deploy.txt
  fi
fi

# ⬇️ 공통 작업: 가상환경 → 재시작
echo "🐍 가상환경 활성화"
source venv/bin/activate || exit 1

echo "🛑 기존 서버 종료"
pkill -f "uvicorn"

echo "🚀 서버 실행"
nohup uvicorn main:app --host 0.0.0.0 --port 8000 > log.txt 2>&1 &

# 🎯 커밋 저장 (배포 성공 시만)
if [ "$1" != "--rollback" ]; then
  git rev-parse HEAD > last-deploy.txt
  echo "📝 커밋 정보 저장 완료"
fi

echo "✅ AI 서버 배포 완료"
```

## 🧯 롤백 전략(배포 스크립트에 포함)

```bash
# 기본 배포 명령어
./deploy.sh

# 롤백 명령어
./deploy.sh --rollback
```

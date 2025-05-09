# 📚 목차

- [📄 빅뱅 배포 계획 수립 및 분석](#-빅뱅-배포-계획-수립-및-분석)
  - [1. 도입 배경](#1-도입-배경)
  - [2. 현행 배포 방식의 주요 문제점](#2-현행-배포-방식의-주요-문제점)
  - [3. 향후 확장성 관점에서의 제약](#3-향후-확장성-관점에서의-제약)
  - [4. 결론 및 발전 방향](#4-결론-및-발전-방향)

- [📄 수작업 배포 절차 설명서](#-수작업-배포-절차-설명서)
  - [1. 서비스 개요](#1-서비스-개요)
  - [2. 예상 비용](#2-예상-비용)
  - [3. 사용 도구 및 환경](#3-사용-도구-및-환경)
  - [4. 배포 시점](#4-배포-시점)
  - [5. 담당 역할](#5-담당-역할)
  - [6. 배포 절차 (서버별)](#6-배포-절차-서버별)
  - [7. 배포 사전 준비 체크리스트](#배포-사전-준비-체크리스트)
  - [8. 예상 시간 및 다운타임 요약](#8-예상-시간-및-다운타임-요약)
  - [9. 배포 스크립트 예시](#9-배포-스크립트-예시)
  - [10. 롤백 전략 (배포 스크립트에 포함)](#10-롤백-전략-배포-스크립트에-포함)

---

# 📄 **빅뱅 배포 계획 수립 및 분석**

## 1. 도입 배경

### 1.1 서비스 현황

현재 우리 서비스는 다음과 같은 구조로 운영되고 있습니다:

- **구성 요소**: 프론트엔드(Next.js), 백엔드(Spring Boot), AI 서비스(FastAPI)
- **사용자 규모**: 일일 활성 사용자 약 100명
- **트래픽 패턴**: 특정 시간(튜닝 리포트 알림 전후)에 집중되며, 야간에는 비교적 낮음

- **배포 빈도**: 주 1회 정기 배포
- **개발팀 규모**: FE 1명, BE 2명, AI/ML 2명, 클라우드 엔지니어 2명

### 1.2 아키텍처 다이어그램
![카카오테크 - Tuning 아키텍처-빅뱅배포 - GCP 아키텍처](https://github.com/user-attachments/assets/a729183b-7422-4b59-9274-3a890ce847f8)


### 1.3 Big Bang 방식 선택 이유

mvp개발 단계로 바닥부터 시작하는 단계이기 때문에 빠른 개발을 하는데 제약이 있을 수 있으며, 헬스체크를 할 수 있는 단계도 아닙니다. 
서비스의 핵심 기능을 빠르게 구현하고 시장 반응을 확인하는 것이 최우선 목표입니다.
이러한 맥락에서, CI/CD나 헬스체크 같은 수평적/운영적 기능보다는 비즈니스 핵심 기능의 수직적 완성이 더 높은 우선순위를 가집니다.

#### 리소스 제약

- 제품 개발에 집중하기 위해 자동화에 리소스를 투입하기 어려운 상황(짧은 개발기간)
- CI/CD 도입이나 인프라 확장보다 핵심 기능 개발의 ROI가 더 크다고 판단

#### 기술적 고려사항

- 현재는 복잡한 마이크로서비스 구조가 아니며, 수작업으로도 충분히 관리 가능한 상태
- 팀 내 배포 자동화 경험이 제한적이며, 학습을 위한 시간 투자보다 실질적인 기능 구현이 우선

#### 비즈니스적 판단

- 빠른 MVP 출시와 시장 반응 확보가 최우선 목표
- 다운타임 10~30분 수준은 현재 사용자 수와 서비스 중요도에 비추어 허용 가능한 리스크로 간주
- 향후 필요 시 점진적으로 CI/CD 및 무중단 배포 전략을 도입할 계획


## 2. 현행 배포 방식의 주요 문제점

### 2.1 시간과 효율성 측면

- **총 배포 소요 시간**: 평균 30~50분 소요
    - 프론트엔드: 8~18분 (의존성, 빌드 포함)
    - 백엔드: 8~18분 (코드량 증가로 점차 증가 중)
    - AI 서비스: 7~15분 (Python 환경 설정 영향)
- **서비스 중단**: 배포 시 평균 10~30분 간 전체 서비스 접근 불가

### 2.2 품질 및 안정성 리스크

- **인적 오류**: 수작업 과정에서 잘못된 명령 입력, 순서 착오 등의 가능성 존재
- **배포 순서 의존성**: API 변경 → FE 반영 등 순서가 중요하지만, 현재는 수동 조율
- **테스트 자동화 부족**: QA 자동화가 이뤄지지 않아, 기능 검증이 수동에 의존
- **긴급 대응력 저하**: 장애 발생 시 빠른 재배포나 롤백이 어려워 실서비스에 영향을 미칠 수 있음

### 2.3 환경 간 불일치 문제

- **로컬 vs 운영 환경 차이**: Java, Node, Python 버전 및 설정 차이로 인해 예기치 않은 실행 오류 발생
- **설정 파일 관리**: `.env`, config 파일을 수작업으로 복사하면서 누락, 오타 발생 가능
- **보안 키 관리 미흡**: 민감 정보가 명확하게 버전 관리되지 않음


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
    

## 4. 결론 및 발전 방향

Big Bang 방식의 수작업 배포는 초기 리소스 제약 속에서 빠른 개발과 출시를 가능하게 했지만,

**서비스 중단, 인적 오류, 환경 불일치, 확장성 부족** 등의 문제로 **지속 운영에는 한계**가 분명해졌습니다.

이에 따라 다음과 같은 단계적 개선이 필요합니다:

- **단기**: 배포 스크립트 정비, 체크리스트 도입, 환경 설정 자동화, Git 기반 CI/CD 도입
- **중기**: Docker 도입, staging 환경 분리, SNS 알림 연동
- **장기**: EKS 기반 무중단 배포(Blue/Green), HPA 도입, 마이크로서비스 확장 준비

궁극적으로, **배포 자동화와 인프라 고도화는 서비스 신뢰성과 민첩성을 높이는 핵심 요소**이며,

이를 통해 더 빠르고 안정적인 기능 출시가 가능해질 것입니다.

---

# 📄 수작업 배포 절차 설명서

## 1. 서비스 개요


| **항목**       | **내용**                                                                                                |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| **배포 대상**    | 전체 서비스 (프론트엔드 + 백엔드 + AI 서버)                                                                          |
| **아키텍처 구성**  | GCP 기반 운영<br>e2-standard-4 인스턴스 2대 (프론트엔드 + 백엔드, AI 모델)                                              |
| **서비스 구성**   | - **FE**: Next.js + Nginx<br>- **BE**: Spring Boot<br>- **AI 모델**: ko-sbert-nli + ChromaDB + FastAPI |
| **배포 방식**    | 개발자가 로컬 서버에서 build -> build file을 ftp로 EC2에 전송 → ssh로 접속하여 deploy_*_remote.sh 실행                                           |
| **담당자**      | 클라우드 팀 (2명)                                                                                           |
| **평균 소요 시간** | 전체 약 15~20분                                                                                           |
| **예상 다운타임**  | AI 서버 및 BE 서버 재시작 시 소폭 (~3분 이내)                                                                       |

## 2. 예상 비용
| **구성**               | **설명**                                           | **월간 비용**         |
| -------------------- | ------------------------------------------------ | ----------------- |
| **BE+FE 서버 / AI 모델** | e2-standard-4 × 2대<br>=> 하루 8시간 × 30일 + 50GB 디스크 | $90.17 _(CSV 기준)_ |
| **총합계**              |                                                  | **✅ $90.17/월**    |

## 3. 사용 도구 및 환경

| 도구/기술                      | 용도             |
| -------------------------- | -------------- |
| **ftp**                        | 실행파일 전송      |
| **Shell Script (`deploy_*_remote.sh`)** | 배포 자동화         |
| **PM2**                        | 통합 앱 실행   |
| **Uvicorn**                    | FastAPI 서버 실행  |

## 4. 배포 시점

| 항목            | 내용                      |
| ------------- | ----------------------- |
| **배포 주기**     | 주 1회 정기 배포 (월요일)        |
| **긴급 배포**     | 기능 장애, 보안 패치 발생 시 수시 진행 |
| **배포 시간대**    | 주간 22:00 ~ 22:30        |
| **배포 소요 시간**  | 약 15~30분                |
| **운영팀 사전 공지** | Discord에 최소 6시간 전 공지    |
| **서비스 사전 공지** | 서비스 배너에 최소 6시간 전 공지     |

## 5. 담당 역할

| 역할         | 담당자                                                  | 주요 업무      |
| ---------- | ---------------------------------------------------- | ---------- |
| **배포 관리자** | 클라우드 엔지니어 (toby.kim/zero.lee)                        | 배포 실행 및 총괄 |
| **서비스 오너** | 백엔드 or AI (daisy.lee/alex.lee or noah.kim/kholé.kim) | 배포 승인 및 공지 |
| **검증 담당자** | 프론트 (daisy.kim)                                      | 기능 확인 및 검증 |

## 6. 배포 절차 (서버별)

### 배포 사용자 설정

| 항목       | 내용                                                                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **사용자명**     | `deploy`                                                                                                                                                                               |
| **생성 명령**    | `sudo adduser deploy`                                                                                                                                                                  |
| **권한 설정**    | `sudo visudo` 편집 → `deploy ALL=(ALL) NOPASSWD: /bin/systemctl, /usr/bin/pm2, /usr/bin/git, /usr/bin/npm, /usr/bin/java, /usr/bin/chmod, /usr/bin/chown, /usr/bin/kill, /usr/bin/pkill` |
| **SSH 키 추가** | `/home/deploy/.ssh/authorized_keys`에 배포 키 등록                                                                                                                                           |                                                                                                              |
| **보안 권장 사항** | root 로그인 비활성화, `deploy` 사용자로만 배포                                                                                                                                                       |

>  **권장 실행 방식**:<br>
> **로컬**에서 `deploy_be_local.sh`, `deploy_fe_local.sh`, `deploy_ai_local.sh`로 FTP 업로드 진행<br>
> **원격**으로 `deploy` 사용자로 직접 SSH 접속 후 `deploy_be_remote.sh`, `deploy_fe_remote.sh`, `deploy_ai_remote.sh`로 배포 진행

---
### 인스턴스 별 초기설정

<details>
<summary> (BE + FE) </summary>
<div markdown="1">

```bash
#1. 공통 사전 준비 (모든 서버 공통)
sudo apt update
sudo apt install nginx git curl unzip -y

#2. Node.js & PM2 설치 (FE용)
# Node.js (LTS)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs

# pm2 전역 설치
npm install -g pm2

# pm2를 시스템 재부팅 시 자동 실행하도록 설정
pm2 startup
pm2 save

#3. Java (Spring Boot) 실행 준비
sudo apt install openjdk-17-jdk -y

#4.PM2 실행 설정
#ecosystem.config.js

module.exports = {
  apps: [
    {
      name: "spring-backend",
      script: "java",
      args: "-jar app.jar",
      cwd: "/home/ubuntu/backend",  // JAR 위치
      interpreter: "",
      env: {
        JAVA_OPTS: "-Xms512m -Xmx1024m"
      }
    },
    {
      name: "next-frontend",
      script: "npm",
      args: "start",
      cwd: "/home/ubuntu/frontend",  // .next 존재 위치
      interpreter: "",
      env: {
        NODE_ENV: "production"
      }
    }
  ]
};
cd /home/ubuntu
vi ecosystem.config.js
pm2 start ecosystem.config.js

#6. pm2 전체 상태 저장
pm2 save  # 현재 실행 상태 저장

#7 deploy 
vi ./deploy_fe_remote.sh
chmod +x ./deploy_fe_remote.sh

vi ./deploy_be_remote.sh
chmod +x ./deploy_be_remote.sh


#8nginx 설정
sudo systemctl enable nginx
sudo systemctl restart nginx
```
</div>
</details>


<details>
<summary> AI </summary>
<div markdown="1">


```bash
# 필수 패키지 설치
sudo apt update
sudo apt install python3 python3-pip git curl unzip -y

# 가상환경 (선택)
python3 -m venv venv
source venv/bin/activate

# 패키지 설치
pip install fastapi uvicorn transformers torch

# PM2 설치 (Node 필요)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
npm install -g pm2

# PM2 재부팅 연동
pm2 startup
pm2 save


#ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "fastapi-ai",
      script: "uvicorn",
      args: "app.main:app --host 0.0.0.0 --port 8002",
      cwd: "/home/ubuntu/ai",  // FastAPI 서버 경로
      interpreter: "python3",
      env: {
        ENV: "prod"
      }
    }
  ]
};


cd /home/ubuntu/
vi ecosystem.config.js
pm2 start ecosystem.config.js

pm2 save  # 현재 실행 상태 저장

vi ./deploy_ai_remote.sh
chmod +x ./deploy_ai_remote.sh

```

</div>
</details>

### 배포 사전 준비 체크리스트

- [ ] 인스턴스 별 초기 설정 수행
- [ ] 환경 변수 설정 확인 (`.env` 및 config 설정)
- [ ] SSH Key 및 FTP 계정 확인
- [ ] 배포 대상 서버 SSH 접근 확인
- [ ] 로컬 배포 스크립트에 실행 권한 부여: `chmod +x deploy_*.sh`
- [ ] 배포 일정 Discord 공지

---

### 1) 프론트엔드 EC2 (Next.js + Nginx)

**[로컬 배포]**
```bash
./deploy_fe_local.sh
```

**[서버 접속 후 배포]**
```bash
ssh -i key.pem deploy@<FRONT_IP>
cd /home/ubuntu
./deploy_fe_remote.sh
```

⏱ 소요: 약 3~5분 / 다운타임: 없음 (pm2 활용)

---

### 2) 백엔드 EC2 (Spring Boot)

**[로컬 배포]**
```bash
./deploy_be_local.sh
```

**[서버 접속 후 배포]**
```bash
ssh -i key.pem deploy@<BACKEND_IP>
cd /home/ubuntu
./deploy_be_remote.sh
```

⏱ 소요: 약 5~7분 / 다운타임: 약 1분 (jar 교체)

---

### 3) AI 서버 EC2 (FastAPI + 모델)

**[로컬 배포]**
```bash
./deploy_ai_local.sh
```

**[서버 접속 후 배포]**
```bash
ssh -i key.pem deploy@<AI_IP>
cd /home/ubuntu
./deploy_ai_remote.sh
```

⏱ 소요: 약 5분 / 다운타임: 약 1분

---

## 전체 배포 체크리스트

| 항목                        | 완료 여부 | 비고                                        |
|---------------------------|-----------|---------------------------------------------|
| 프론트엔드 FTP 업로드 완료         |           | `deploy_fe_local.sh` 실행 여부              |
| 프론트엔드 서버 배포 완료          |           | `deploy_fe_remote.sh` 실행 후 헬스체크 통과     |
| 백엔드 FTP 업로드 완료            |           | `deploy_be_local.sh` 실행 여부              |
| 백엔드 서버 배포 완료             |           | `deploy_be_remote.sh` 실행 후 헬스체크 통과     |
| AI 서버 FTP 업로드 완료           |           | `deploy_ai_local.sh` 실행 여부              |
| AI 서버 배포 완료                |           | `deploy_ai_remote.sh` 실행 후 헬스체크 통과     |
| PM2 상태 확인                    |           | `pm2 ls` → 앱 정상 실행 확인             |
| 에러 로그 확인                   |           | `pm2 logs [앱명]` 또는 `curl`로 헬스체크        |
| 배포 완료 보고                   |           | Discord 공유 (커밋 해시 포함)                 |



## 8. 예상 시간 및 다운타임 요약

|구간|평균 시간|다운타임|
|---|---|---|
|프론트엔드|3~5분|없음|
|백엔드|5~7분|3분 이내|
|AI 서버|4~5분|약 2분|
|**전체 합계**|약 15~20분|전체 중단은 없음 (단일 컴포넌트 수준만 일시 정지)|



## 9. 배포 스크립트 예시

#### 1.프론트엔드(Next.js + Nginx)

<details>
<summary> FE </summary>
<div markdown="1">


```bash
# === [로컬 PC] deploy_local.sh ===
#!/bin/bash

set -e

### ✅ 설정 ###
FTP_HOST="ftp.yourserver.com"
FTP_USER="your_ftp_user"
FTP_PASS="your_ftp_pass"
FTP_TARGET_DIR="/home/ubuntu/frontend_temp"

### 🔨 1. 로컬 빌드 ###
echo "🔨 Next.js 빌드 시작..."
npm install
npm run build

### 📁 2. 전송 폴더 구성 ###
echo "📁 전송 디렉토리 구성 중..."
rm -rf deploy_fe
mkdir deploy_fe
cp -r .next public package.json package-lock.json deploy_fe/


echo "🚀 FTP로 서버에 업로드 중..."
lftp -u "$FTP_USER","$FTP_PASS" $FTP_HOST <<EOF
mirror -R ./deploy_fe $FTP_TARGET_DIR
bye
EOF

if [ $? -ne 0 ]; then
  echo "❌ FTP 업로드 실패"
  exit 1
fi

echo "✅ 파일 전송 완료. 이제 서버에서 SSH 배포 스크립트를 실행하세요."


# === [서버] deploy_remote.sh ===
#!/bin/bash

set -e

### ✅ 설정 ###
FTP_TARGET_DIR="/home/ubuntu/frontend_temp"
DEPLOY_DIR="/home/ubuntu/frontend"
BACKUP_DIR="/home/ubuntu/frontend_backup"
APP_NAME="next-app"

### 📦 기존 버전 백업 ###
echo "📦 기존 버전 백업..."
rm -rf $BACKUP_DIR
mv $DEPLOY_DIR $BACKUP_DIR || echo "기존 버전 없음"

### 🚚 새 버전 적용 ###
echo "🚚 새 버전 적용..."
mv $FTP_TARGET_DIR $DEPLOY_DIR || {
  echo "❌ 디렉토리 이동 실패. 롤백합니다."
  rm -rf $DEPLOY_DIR
  mv $BACKUP_DIR $DEPLOY_DIR
  exit 1
}

### 📦 의존성 설치 ###
echo "📦 의존성 설치..."
cd $DEPLOY_DIR
npm install --production

### 🔁 앱 재시작 ###
echo "🔁 앱 재시작..."
pm2 restart $APP_NAME || pm2 start npm --name $APP_NAME -- start

### 🩺 헬스 체크 ###
echo "🩺 헬스 체크..."
curl -sf http://localhost:3000 || {
  echo "❌ 헬스 체크 실패. 롤백합니다."
  rm -rf $DEPLOY_DIR
  mv $BACKUP_DIR $DEPLOY_DIR
  pm2 delete "$APP_NAME"
  pm2 start /home/ubuntuecosystem.config.js --only "$APP_NAME"

  exit 1
}

### 🧹 백업 정리 ###
echo "✅ 배포 성공. 백업 제거"
rm -rf $BACKUP_DIR

echo "🎉 FE 배포 완료!"

```
</div>
</details>

#### 2. 백엔드(Spring Boot)

<details>
<summary> BE </summary>
<div markdown="1">

```bash
# === [로컬 PC] deploy_be_local.sh ===
#!/bin/bash

set -e

### ✨ 환경 변수 설정 ###
FTP_HOST="ftp.yourserver.com"
FTP_USER="your_ftp_user"
FTP_PASS="your_ftp_pass"
FTP_TARGET_DIR="/home/ubuntu/backend_temp"

JAR_NAME="app.jar"

### 📦 1. 로컬 빌드 ###
echo "🔨 Spring Boot 프로젝트 빌드 중..."
./gradlew clean build -x test || { echo "❌ 빌드 실패"; exit 1; }

### 📁 2. 업로드 디렉토리 구성 ###
echo "📁 전송용 디렉토리 구성..."
rm -rf deploy_be
mkdir deploy_be
cp build/libs/*.jar deploy_be/$JAR_NAME

### 📤 3. FTP 업로드 ###
echo "🚀 FTP로 서버에 업로드 중..."
lftp -u "$FTP_USER","$FTP_PASS" $FTP_HOST <<EOF
mirror -R ./deploy_be $FTP_TARGET_DIR
bye
EOF

if [ $? -ne 0 ]; then
  echo "❌ FTP 업로드 실패"
  exit 1
fi

echo "✅ BE 파일 업로드 완료! SSH로 서버 배포 스크립트를 실행하세요."


# === [서버] deploy_be_remote.sh ===
#!/bin/bash

set -e

### 설정 ###
DEPLOY_DIR="/home/ubuntu/backend"
BACKUP_DIR="/home/ubuntu/backend_backup"
FTP_TARGET_DIR="/home/ubuntu/backend_temp"
JAR_NAME="app.jar"
APP_NAME="spring-app"

### 🛑 기존 앱 종료 ###
echo "🛑 기존 Spring Boot 앱 종료 중..."
pm2 delete $APP_NAME || echo "⚠️ 실행 중인 앱 없음"

### 백업 및 교체 ###
echo "📦 기존 앱 백업 중..."
rm -rf $BACKUP_DIR
mv $DEPLOY_DIR $BACKUP_DIR || echo "⚠️ 백업 대상 없음, 스킵"

echo "🚚 새 앱 이동 중..."
mv $FTP_TARGET_DIR $DEPLOY_DIR

### 실행 준비 ###
cd $DEPLOY_DIR
chmod +x $JAR_NAME

### 🚀 PM2 실행 ###
echo "🚀 PM2로 Spring Boot 앱 실행..."
pm2 start java --name "$APP_NAME" -- -jar $JAR_NAME

### 🩺 헬스체크 ###
echo "✅ 백엔드 헬스체크..."
curl -sf http://localhost:8080/actuator/health || {
  echo "❌ 헬스체크 실패. 롤백합니다."
  rm -rf $DEPLOY_DIR
  mv $BACKUP_DIR $DEPLOY_DIR
  pm2 delete "$APP_NAME"
  pm2 start /home/ubuntu/ecosystem.config.js --only "$APP_NAME"
  exit 1
}

### 🧹 백업 제거 ###
echo "✅ 배포 성공. 백업 제거"
rm -rf $BACKUP_DIR

echo "🎉 BE 배포 완료!"

```
</div>
</details>

#### 3. AI 서버(FastAPI + Uvicorn + PM2)

<details>
<summary> AI </summary>
<div markdown="1">

```bash
# === [로컬 PC] deploy_ai_local.sh ===
#!/bin/bash

set -e

### 🔧 환경 변수 설정 ###
FTP_HOST="ftp.yourserver.com"
FTP_USER="your_ftp_user"
FTP_PASS="your_ftp_pass"
FTP_TARGET_DIR="/home/ubuntu/ai-temp"

### 📦 로컬 파일 준비 ###
echo "📁 배포 파일 압축 중..."
rm -rf deploy_ai
mkdir deploy_ai
cp -r app.py requirements.txt ecosystem.config.js deploy_ai/

### 📤 FTP 업로드 ###
echo "🚀 FTP 업로드 시작..."
lftp -u "$FTP_USER","$FTP_PASS" $FTP_HOST <<EOF
mirror -R ./deploy_ai $FTP_TARGET_DIR
bye
EOF

if [ $? -ne 0 ]; then
  echo "❌ FTP 업로드 실패"
  exit 1
fi

echo "✅ AI 서버 파일 업로드 완료! SSH로 서버 배포 스크립트를 실행하세요."


# === [서버] deploy_ai_remote.sh ===
#!/bin/bash

set -e

### 🔧 설정 ###
DEPLOY_DIR="/home/ubuntu/ai-server"
BACKUP_DIR="/home/ubuntu/ai-backup"
FTP_TARGET_DIR="/home/ubuntu/ai-temp"
PM2_NAME="ai-server"

### 백업 처리 ###
echo "📦 이전 버전 백업 중..."
rm -rf $BACKUP_DIR
mv $DEPLOY_DIR $BACKUP_DIR || echo "이전 버전 없음"

### 새 파일 반영 ###
echo "🚚 새 파일 적용 중..."
mv $FTP_TARGET_DIR $DEPLOY_DIR
cd $DEPLOY_DIR

### 의존성 설치 ###
echo "📦 requirements.txt 설치..."
pip install -r requirements.txt

### PM2 재실행 ###
echo "🔁 PM2 프로세스 재시작..."
pm2 delete $PM2_NAME || echo "기존 프로세스 없음"
pm2 start ecosystem.config.js

### 헬스체크 ###
echo "🧠 AI 서버 헬스체크 중..."
curl -sf http://localhost:8000/health || {
  echo "❌ 헬스체크 실패 → 롤백 중..."
  rm -rf $DEPLOY_DIR
  mv $BACKUP_DIR $DEPLOY_DIR
  pm2 delete "$APP_NAME"
  pm2 start /home/ubuntuecosystem.config.js --only "$APP_NAME"
  exit 1
}

### 백업 제거 ###
echo "🧹 롤백 없이 성공 → 백업 제거"
rm -rf $BACKUP_DIR

echo "✅ AI 서버 배포 완료!"

```
</div>
</details>

## 10. 롤백 전략 (배포 스크립트에 포함)
배포 시 기존의 폴더에 있던 파일을 백업 폴더로 이동시킵니다.
정상 실행 시 백업 폴더를 삭제하고, 헬스체크 실패 시 백업 폴더를 기반으로 재 실행합니다.

```bash
### 헬스체크 ###
echo "🧠 AI 서버 헬스체크 중..."
curl -sf http://localhost:8000/health || {
  echo "❌ 헬스체크 실패 → 롤백 중..."
  rm -rf $DEPLOY_DIR
  mv $BACKUP_DIR $DEPLOY_DIR
  pm2 delete "$APP_NAME"
  pm2 start /home/ubuntuecosystem.config.js --only "$APP_NAME"
  exit 1
}

### 백업 제거 ###
echo "🧹 롤백 없이 성공 → 백업 제거"
rm -rf $BACKUP_DIR

echo "✅ AI 서버 배포 완료!"
```

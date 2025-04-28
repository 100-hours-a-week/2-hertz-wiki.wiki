
# TUNING Cloud WIKI

본 문서는 프로젝트의 설계, 클라우드 인프라, CI/CD, IaC, 보안 및 운영 관련 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.

**[ ☁️ 클라우드 레포지토리](https://github.com/100-hours-a-week/2-hertz-cloud)** <br>
**[ 👥 팀 레포지토리](https://github.com/100-hours-a-week/2-hertz-wiki)**

## 서비스 개요 및 운영 환경
### 📌 서비스 개요
TUNING은 MZ세대를 중심으로 한 관계 기반 소셜 매칭 및 커뮤니티 디스커버리 플랫폼입니다.
사용자의 성향, MBTI, 관심사 데이터를 분석하여, 유사하거나 궁합이 잘 맞는 사람들을 자연스럽게 연결해주는 서비스를 제공합니다.

주요 기능은 다음과 같습니다:
- 개인 매칭: 관심사, 성향 기반으로 개인 맞춤형 매칭 제공
- 그룹 매칭: 소규모 그룹 매칭을 통한 커뮤니티 탐색 기능
- 실시간 채팅: 개인, 그룹 대화방 기능 지원 (Socket.IO 기반)
- 알림 기능: 새로운 매칭, 메시지 수신 시 실시간 알림 제공
- 성향 분석 리포트: 사용자 MBTI, 관심사 기반 성향 분석 제공
- 매칭 리포트 피드: 다른 사용자 간의 매칭 정보를 리포트 형태로 만들어 제공

### ☁️ 클라우드 기반 운영 환경
TUNING 서비스는 AWS와 GCP 클라우드를 혼합하여, 비용 최적화와 확장성, 안정성을 모두 갖춘 인프라를 구축했습니다.
초기에는 빠른 배포를 위해 단순한 수작업 배포로 시작했지만, 운영 중 발생한 다양한 문제를 기반으로 점진적으로 고도화해왔습니다.
이를 통해 트래픽 급증, 장애 복구, 운영 효율성 문제를 해결하며, 단계별로 아키텍처를 체계적으로 확장하고 있습니다.


## 설계문서

### [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 📄 현행 배포 방식(빅뱅배포)분석 
- 📄 수작업 배포 절차 설명서

### [2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
- 📄 CI 설계 문서


### [3단계: CD(지속적 배포) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
- 📄 CD 설계 문서

### [4단계: Docker 컨테이너화 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 📄 Docker 도입 전략 설명서 (vs 기존 CI/CD 소스 배포)
- 📄 시스템 구성도 및 기술 명세(기술 구성 명세)
- 📄 AWS 최종 비용 산정
- 📄 GCP 최종 비용 산정

### [5단계: Kubeadm 오케스트레이션 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 📄 Kubeadm 오케스트레이션 도입 배경 및 설계 설명서
- 📄 오케스트레이션 설계 명세
- 📄 AWS 최종 비용 산정
- 📄 GCP 최종 비용 산정

### [6단계: Managed Kubernetes(EKS) 기반 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%5BCL%5D-Managed-Kubernetes(EKS)-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 📄 Managed Kubernetes 도입 배경 및 설계 설명서
- 📄 Kubernetes 리소스 명세서
- 📄 AWS 최종 비용 산정
- 📄 GCP 최종 비용 산정
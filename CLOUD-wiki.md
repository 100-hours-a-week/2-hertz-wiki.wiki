
# 🌩️ Hertz Cloud Wiki
이 위키는 프로젝트의 설계,클라우드 인프라, CI/CD, IaC, 보안 및 운영 관련 전반적인 내용을 문서화한 공간입니다. 각 섹션은 실제 구성 시 참고할 수 있도록 다이어그램, 도구, 정책 등을 포함하고 있습니다.


## 설계문서
### [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/1%EB%8B%A8%EA%B3%84-%EB%B9%85%EB%B1%85-%EB%B0%B0%ED%8F%AC)
- 현행 배포 방식(빅뱅배포)분석 
- 배포 프로세스 설계
- 구성도 및 명세 작성

### [2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
- CI 파이프라인 다이어그램
- CI 설계 문서
- CI 설정 및 스크립트 명세

### [3단계: CD(지속적 배포) 파이프라인 구축 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/3%EB%8B%A8%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
- CD 파이프라인 흐름도
- CD 설계 설명서
- CD 설정 및 스크립트 명세

### [4단계: Docker 컨테이너화 배포 설계](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
- 도커 도입 전략 설명서
- 도커 배포 다이어그램
- 시스템 구성도 및 기술 명세

### [5단계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
- Kubeadm 도입 필요성 평가
- Kubeadm 클러스터 설계
- 구성도 및 기술 명세
### [6단계: Kubernetes(AWS ECS or EKS)기반 배포 자동화](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/Kubernetes(AWS-EKS)-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EC%A0%84%ED%99%98-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- Managed Kubernetes 도입 필요성 
- Kubernetes 아키텍처 다이어그램
- Kubernetes 리소스 명세서
# 👾 Hertz Backend Wiki
↗️ [Backend Repository](https://github.com/100-hours-a-week/2-hertz-be)


## 목차
> - [개발 표준](#개발-표준)   
> - [트러블 슈팅](#트러블-슈팅)   
> - [문서](#문서)   
> - [테크스펙 설계](#테크스펙-설계)     

---

<br />

## 개발 표준 
1. [컨벤션 룰](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%EC%BB%A8%EB%B2%A4%EC%85%98-%EB%A3%B0)
2. [패키지 구조](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%ED%8C%A8%ED%82%A4%EC%A7%80-%EA%B5%AC%EC%A1%B0)
3. [Git 브랜치 전략](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)
4. [환경 변수 관리 (.ENV)](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EA%B4%80%EB%A6%AC-(.ENV))

<br />

## 트러블 슈팅(이윤빈)
- ["05.25"SSE 연결 끊김, 권한 문제](https://creative-asparagus-222.notion.site/05-25-SSE-210f102f607d80b49cbee8b78bca1c75?pvs=74)
- ["06.06" 클라이언트-서버 환경에서 SSE Pending 현상](https://creative-asparagus-222.notion.site/06-06-SSE-Pending-210f102f607d802db8a6f439ce993385?pvs=74)
- ["06.12" HikariCP 커넥션 수 부족 문제](https://creative-asparagus-222.notion.site/06-12-HikariCP-210f102f607d808ab893f4e4f6754b13)
- ["07.09"(게시글)튜닝레포트 반응 토글 데드락](https://creative-asparagus-222.notion.site/07-09-21df102f607d808d8856d6a9ce708765)
- ["07.11" Redis 캐시 키 설계: 사용자 domain 정보 처리 전략](https://creative-asparagus-222.notion.site/07-11-Redis-domain-22df102f607d80259471fb3b618d4dc5?pvs=74)
- ["07.28" N + 1 쿼리 문제 해결 (채팅 목록 조회 API)](https://creative-asparagus-222.notion.site/07-28-N-1-API-238f102f607d803a9e21e3ef90c0b517?pvs=74)


<br />

## 문서
### ERD 설계서
- [ERD Cloud](https://www.erdcloud.com/d/FHYJSh9Ack7XRzqFi)   
- [테이블 정의서](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%ED%85%8C%EC%9D%B4%EB%B8%94-%EC%A0%95%EC%9D%98%EC%84%9C)

### API 명세서
- [API 설계 원칙 및 방식](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/API-%EC%84%A4%EA%B3%84-%EC%9B%90%EC%B9%99-%EB%B0%8F-%EB%B0%A9%EC%8B%9D)
- [API Spreadsheet](https://docs.google.com/spreadsheets/d/19OiUmoIrlbFr20BKg5lpO1wkBBeqZ8rd7ZEcPmRCkho/edit?gid=0#gid=0)

### ENUM 관련 문서
- [사용자 정보 관련 ENUM 데이터](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EA%B4%80%EB%A0%A8-ENUM-%EB%8D%B0%EC%9D%B4%ED%84%B0)

<br />
 
## 테크스펙 설계
- [채팅 도메인 ‐ SSE 도입 테크스펙](https://github.com/100-hours-a-week/2-hertz-wiki/wiki/%EC%B1%84%ED%8C%85-%EB%8F%84%EB%A9%94%EC%9D%B8-%E2%80%90-SSE-%EB%8F%84%EC%9E%85-%ED%85%8C%ED%81%AC%EC%8A%A4%ED%8E%99)
- [“Polling → SSE” 전환 후, 성능 비교](https://creative-asparagus-222.notion.site/Polling-SSE-Git-Wiki-232f102f607d80debab7d5899f4440d2)
- [Redis를 통한 캐시 전략 적용](https://creative-asparagus-222.notion.site/Redis-Git-Wiki-232f102f607d8052b98dc1ba7146c72e)
- [SSE System - Kafka 도입](https://creative-asparagus-222.notion.site/SSE-System-Kafka-Git-Wiki-223f102f607d8045be16f459c4041f22?pvs=74)


<br />




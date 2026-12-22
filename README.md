# 전민규 | Backend Developer

안녕하세요. Java와 Spring Boot로 백엔드를 개발하고 있습니다.  
기능을 만드는 데서 끝내지 않고, 요청이 몰릴 때도 데이터가 어긋나지 않는지, 장애가 생긴 뒤에는 어떻게 안전하게 복구할지를 생각하고 
다양한 사람들과 커뮤니케이션을 좋아하며 협업하는 것을 좋아하고 어떻게 해야 더 효율적으로 협업 할 수 있는지 고민합니다.

## 기술 스택

### Backend

![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

### Web

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

### Data & Messaging

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)

### AI

![Codex](https://img.shields.io/badge/Codex-000000?style=for-the-badge&logo=openai&logoColor=white)
![GPT](https://img.shields.io/badge/GPT-412991?style=for-the-badge&logo=openai&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

### Infra & Testing

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-2496ED?style=for-the-badge)

### Build & Collaboration

![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## Projects

### <img src="https://raw.githubusercontent.com/minggure/bocho/main/docs/assets/bocho-symbol.png" alt="" width="22" height="22"> [BOCHO](https://github.com/minggure/bocho) | 서버 장애 감지·알림 서비스

등록한 서버를 30초~하루 간격으로 확인해 연속 3번 실패하면 디스코드로 장애 알림, 살아나면 복구 알림을 보내는 개인 프로젝트입니다.  
스케줄러와 워커를 Kafka로 나눠 느린 서버가 있어도 확인 일정이 밀리지 않게 했고, 아웃박스와 DB 알림함으로 Kafka·디스코드·앱 재시작 중에도 알림이 사라지거나 두 번 가지 않게 했습니다. 감시하는 쪽의 인터넷이 끊긴 것과 대상 서버의 장애를 구분해 거짓 장애 알림을 막았습니다.

- **담당:** 전체 설계·구현(백엔드·화면·배포), Docker Compose 실행 구성, GitHub Actions CI
- **검증:** 모니터 1,000개 확인 시작 지연 p95 0.72초, 테스트 225개 CI, 끊김 감지 시험에서 거짓 장애 알림 0건, Redis 정지 때 API 60~122초 → 4초
- **기술:** Java 21, Spring Boot, Kafka, Redis, MySQL, React, Docker, GitHub Actions
- **설계 문서:** [트러블슈팅 / 기술적 의사결정](https://github.com/minggure/bocho#트러블슈팅)

### <img src="https://raw.githubusercontent.com/minggure/minggure/main/assets/icons/getddo.png" alt="" width="22" height="22"> [GETDDO](https://github.com/Uplus-GETDDO/getddo-be) | 출석·미션·게임 기반 이벤트 응모·추첨 플랫폼

LG유플러스 멤버십 사용자가 출석·미션·게임으로 모은 응모권으로 이벤트에 응모하고 당첨 결과를 확인하는 서비스로, LG U+ 유레카 최종융합프로젝트 우수상을 받았습니다.  
저는 백엔드 팀장으로 알림·게임·백오피스를 맡았습니다. 알림은 비동기 워커가 생성과 발송을 처리하고, 실패하면 자동 재시도 후 관리자가 복구할 수 있도록 구현했습니다. 발송 결과를 100건 단위 JDBC 묶음으로 저장해 DB 부하를 줄였습니다. 게임은 클라이언트 점수를 믿지 않고 저장된 seed와 입력 기록으로 서버가 점수를 다시 계산하도록 만들었습니다.

- **담당:** 알림 비동기 생성·발송·재시도·최종 실패 복구, 게임 4종 서버 판정과 일일 보상, 관리자 사용자 조회, 배너 관리
- **검증:** 1,000명 알림 발송 처리 중앙값 13.86초 → 1.06초, commit 1,062회 → 32회
- **기술:** Java 21, Spring Boot, JPA, Spring JDBC, MySQL, Flyway, Testcontainers
- **기여 내역:** [작성한 Pull Request 보기](https://github.com/Uplus-GETDDO/getddo-be/pulls?q=is%3Apr+author%3Aminggure)

### <img src="https://raw.githubusercontent.com/minggure/minggure/main/assets/icons/clutch.png" alt="" width="22" height="22"> [CLUTCH](https://github.com/seok-cess/Clutch-BE) | 경기 이벤트 기반 선착순 쿠폰 서비스

LoL 경기 중 특정 장면이 발생하면 한정 수량의 쿠폰이 열리는 서비스입니다.  
저는 쿠폰 발급 백엔드를 맡아 Redis Lua로 재고 차감과 중복 신청을 한 번에 처리하고, 실제 발급 결과는 MySQL에 안전하게 남기도록 구현했습니다. Redis 장애 시 MySQL을 기준으로 재고를 복구하는 기능과, 요청이 몰릴 때 발생하던 DB 병목을 줄이는 작업도 진행했습니다.

- **담당:** 선착순 발급, 중복 방지, 실제 쿠폰 생성과 보상 처리, Redis 장애 복구, 실시간 재고, 관리자 쿠폰 통계
- **검증:** 20,000건 K6 테스트에서 성공 10,000건·품절 10,000건·초과 발급 0건, p95 951.19ms
- **기술:** Java 21, Spring Boot, MySQL, Redis Lua, Kafka, SSE, k6
- **기여 내역:** [작성한 Pull Request 보기](https://github.com/seok-cess/Clutch-BE/pulls?q=is%3Apr+author%3Aminggure)

### <img src="https://raw.githubusercontent.com/minggure/minggure/main/assets/icons/daenggo.png" alt="" width="22" height="22"> [Daenggo](https://github.com/meongkk/daenggo-BE) | 반려견 동반 생활 플랫폼

반려견과 함께 갈 수 있는 장소를 찾고, 산책 기록과 커뮤니티를 이용할 수 있는 팀 프로젝트입니다.  
저는 게시글과 댓글, 이미지 등록 기능을 구현하고 작성자만 글을 수정하거나 삭제할 수 있도록 권한을 검증했습니다. 팀원들이 같은 환경에서 서비스를 실행할 수 있도록 Docker 기반 실행 환경도 구성했습니다.

- **담당:** 게시글·댓글 API, 이미지 등록, 조회수, 작성자 권한 검증, Docker 실행 환경
- **기술:** Java 21, Spring Boot, Spring Security, JPA, MySQL, Docker Compose
- **기여 내역:** [작성한 Pull Request 보기](https://github.com/meongkk/daenggo-BE/pulls?q=is%3Apr+author%3Aminggure)

## What I care about

- 동시에 요청이 들어와도 깨지지 않는 데이터
- 장애를 숨기지 않고 안전하게 멈추고 복구하는 방법
- 느낌이 아닌 테스트 결과로 설명할 수 있는 개선

## Contribution Animation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/minggure/minggure/output/dist/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/minggure/minggure/output/dist/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/minggure/minggure/output/dist/github-contribution-grid-snake.svg" />
</picture>

## Portfolio

<a href="https://minggure.github.io/"><img alt="Portfolio | minggure.github.io" src="https://img.shields.io/badge/Portfolio-minggure.github.io-1e40af?style=for-the-badge&logo=githubpages&logoColor=white" /></a>

프로젝트별 문제·해결·검증 결과를 한 페이지에 정리한 포트폴리오 사이트입니다.

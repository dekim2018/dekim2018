![header](https://capsule-render.vercel.app/api?type=waving&height=180&section=header&text=Kim%20Da%20Eun&fontSize=44&fontColor=ffffff&fontAlignY=38&desc=Backend%20Developer&descAlignY=60&descSize=18&color=0:1F4D3A,100:B8E04A)

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Noto+Sans+KR&weight=500&size=22&duration=3000&pause=1000&color=1F4D3A&center=true&vCenter=true&width=600&height=50&lines=%EA%B2%B0%EC%A0%9C%EC%99%80%20%EC%A0%95%EC%82%B0%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EA%B0%80%20%EC%96%B4%EA%B8%8B%EB%82%98%EC%A7%80%20%EC%95%8A%EA%B2%8C%20%EB%A7%8C%EB%93%AD%EB%8B%88%EB%8B%A4;%EA%B0%99%EC%9D%80%20%EB%AC%B8%EC%A0%9C%EA%B0%80%20%EB%91%90%20%EB%B2%88%20%EC%83%9D%EA%B8%B0%EB%A9%B4%20%EA%B5%AC%EC%A1%B0%EB%A1%9C%20%ED%95%B4%EA%B2%B0%ED%95%A9%EB%8B%88%EB%8B%A4;%EC%84%A4%EA%B3%84%EB%8A%94%20%EB%AC%B8%EC%84%9C%EB%A1%9C%2C%20%EA%B2%80%EC%A6%9D%EC%9D%80%20%EC%88%AB%EC%9E%90%EB%A1%9C" alt="결제와 정산 데이터가 어긋나지 않게 만듭니다" />
</p>

<p align="center">
  <a href="mailto:kimda0719@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/dekim2018"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <img src="https://komarev.com/ghpvc/?username=dekim2018&label=Visitors&color=1F4D3A&style=flat-square" alt="방문자 수" />
</p>

## 안녕하세요, 백엔드 개발자 김다은입니다

**결제와 정산 서비스 4개를 설계부터 운영까지 맡으며, 같은 문제가 두 번 생기면 구조로 해결해 온 3년차 Java, Spring Boot 백엔드 개발자입니다.**

- 2021.04 ~ 2024.02, 약 3년 동안 결제와 정산 서비스 4개를 백엔드 중심으로 개발하고 운영했습니다.
- 지금은 팀 프로젝트로 만든 이커머스의 정산 도메인을 포크해 리팩토링하고 있습니다.
- 개인 프로젝트 3개로 동시 편집, 장애 격리, 폭주 트래픽 같은 문제를 직접 실험하고 수치로 확인했습니다.

<br>

## 대표 프로젝트

### [Palette-BE](https://github.com/dekim2018/Palette-BE) - 입점형 이커머스의 정산과 쿠폰

> 팀 프로젝트([원본 레포](https://github.com/prgrms-be-adv-devcourse/beadv8_2_TRSS_BE))에서 정산과 쿠폰을 맡았고, 끝난 뒤 포크해서 정산 구조를 계속 리팩토링하고 있습니다.

- 월 정산을 **Spring Batch**로 만들고 판매자별 트랜잭션과 커서 재시작을 적용해, 중간에 멈춰도 멈춘 판매자부터 이어서 확정합니다.
- 정산 지급을 선점, 지급 요청, 결과 기록 3구간으로 나누고 **멱등 키**를 붙여, 결제사 응답이 없어도 이중 지급이 나지 않게 했습니다. 지급 단위 테스트 35개
- 정산서와 결제 원장을 매일 양방향으로 대조해, 어긋난 판매자의 다음 지급을 자동으로 보류합니다.
- 쿠폰 발급에 동시성 제어를 넣어, 10장짜리 쿠폰에 30명이 동시에 요청해도 10명만 성공하는 테스트로 확인했습니다.
- 리팩토링: 정산 수집을 별도 서비스로 분리해 구매 확정 이벤트를 **Kafka**로 받고, 중복과 실패 메시지를 안전하게 처리합니다.

`Java 21` `Spring Boot 4.1` `Spring Batch` `PostgreSQL` `Kafka` `MSA`

### [ErrDeck](https://github.com/dekim2018/ErrDeck) - 장애 순간에도 쓰러지지 않는 에러 모니터링 플랫폼

- 수집, 처리, 조회를 부하 성격별 프로세스 3개로 나누고, 길이 상한이 있는 대기열로 끊었습니다.
- 초당 500건 30분 지속 부하에서 **받음 900,000 = 저장 900,000**, 장애 실험 6종에서 **유실 0, 중복 0**
- 직접 만든 Spring Boot Starter SDK와 Vue SDK로 FanPaLive와 CoPage를 감시합니다.

`Java 25` `Spring Boot 4.1` `ClickHouse` `PostgreSQL` `Redis Streams` `Prometheus`

### [CoPage](https://github.com/dekim2018/CoPage) - 여러 사람이 동시에 고치는 블록 문서

- 동시 편집 충돌을 라이브러리 없이 **서버 주도 OT**를 Java로 직접 구현해 풀었습니다.
- 변환 규칙을 무작위 시험 **100만 쌍**으로 검증하고, 노드를 `kill -9` 해도 확정된 편집 **유실 0건**
- 문서 하나를 노드 하나가 맡는 구조로 상태를 가진 서버를 여러 대로 늘렸습니다.

`Java 25` `Spring Boot 4.2` `WebSocket` `PostgreSQL` `Redis` `Vue 3`

### [FanPaLive](https://github.com/dekim2018/FanPaLive) - 팬이 직접 편파중계하는 스포츠 라이브 플랫폼

- 브라우저만으로 PC 화면 공유와 모바일 카메라 방송을 송출합니다(WebRTC WHIP/WHEP).
- 후원 결제의 중복 적립을 행 잠금, 유니크 제약, 멱등 키 세 겹으로 막고, 결과를 모르는 결제는 `UNKNOWN` 으로 남겨 나중에 확정합니다.
- Gateway와 서비스 4개로 나눈 MSA를 2GB 서버 한 대에 올리도록 메모리 예산을 짰습니다.

`Java 25` `Spring Boot 4.1` `Spring Cloud Gateway` `PostgreSQL` `Redis` `Vue 3`

<br>

## 일하는 방식

- **같은 증상이 두 번 나오면 구조 문제로 봅니다.** 회사에서 세 번 재발한 결제 상태 오표시를 원본 기준으로 주기 대조하는 스케줄러로 바꿔, 사람이 고치던 일을 시스템이 스스로 복구하게 했습니다.
- **설계를 먼저 글로 남깁니다.** 프로젝트마다 결정 기록(ADR)에 고른 방법과 버린 대안을 함께 적습니다.
- **숫자로 확인합니다.** 부하 실험과 장애 실험을 스크립트로 만들어 두고, 목표를 못 지킨 결과와 원인도 그대로 기록합니다.
- **AI와 함께 구현하고, 검증은 제가 합니다.** 이슈 하나를 작은 커밋 여러 개로 나눠 진행하기 때문에 구현 초기에는 하루 커밋이 많은 편입니다.

<br>

## 기술

**실무 주력** <sub>회사에서 약 3년</sub>

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Spring%20Scheduler-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Scheduler" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

**프로젝트 경험** <sub>팀 프로젝트와 개인 프로젝트</sub>

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="JPA" />
  <img src="https://img.shields.io/badge/Spring%20Batch-6DB33F?style=flat-square&logo=spring&logoColor=white" alt="Spring Batch" />
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
</p>

**학습 중** <sub>과정과 개인 프로젝트에서 사용</sub>

<p>
  <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logoColor=white" alt="AWS" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

<br>

## GitHub 활동

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=dekim2018&show_icons=true&hide_border=true&title_color=1F4D3A&icon_color=5F9A3C&text_color=1B2420&bg_color=FFFFFF&rank_icon=github" alt="GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dekim2018&layout=compact&hide_border=true&title_color=1F4D3A&text_color=1B2420&bg_color=FFFFFF&langs_count=6" alt="Top Languages" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dekim2018/dekim2018/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dekim2018/dekim2018/output/github-snake.svg" />
    <img alt="잔디를 먹는 뱀 애니메이션" src="https://raw.githubusercontent.com/dekim2018/dekim2018/output/github-snake.svg" />
  </picture>
</p>

![footer](https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:B8E04A,100:1F4D3A)

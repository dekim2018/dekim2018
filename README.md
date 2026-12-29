## 안녕하세요, 백엔드 개발자 김다은입니다

**결제와 정산 서비스 4개를 설계부터 운영까지 맡으며, 같은 문제가 두 번 생기면 구조로 해결해 온 3년차 Java, Spring Boot 백엔드 개발자입니다.**

- 2021.04 ~ 2024.02, 약 3년 동안 결제와 정산 서비스 4개를 백엔드 중심으로 개발하고 운영했습니다.
- 지금은 팀 프로젝트로 만든 이커머스의 정산 도메인을 포크해 리팩토링하고 있습니다.
- 개인 프로젝트 3개로 동시 편집, 장애 격리, 폭주 트래픽 같은 문제를 직접 실험하고 수치로 확인했습니다.

연락처: kimda0719@gmail.com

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

| 구분 | 기술 |
| --- | --- |
| 실무 주력 | Java, Spring Boot, Spring Scheduler, MongoDB, Linux, Nginx, JavaScript, Vue.js, Git |
| 프로젝트 경험 | PostgreSQL, JPA, Spring Batch, Kafka |
| 학습 중 | Redis, Docker, Elasticsearch, AWS, GitHub Actions |

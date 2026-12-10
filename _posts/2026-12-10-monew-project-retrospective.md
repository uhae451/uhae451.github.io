---
title: "[회고록] 팀 프로젝트 개인 회고: 알림, 라운지, ECS 배포"
date: 2026-12-10 15:00:00 +0900
categories: [Retrospective, Project]
tags: [retrospective, spring-boot, notification, aop, ecs, fargate, tailscale, github-actions]
description: "모뉴 팀 프로젝트(11/20~12/10)에서 알림, 라운지, ECS 배포를 맡으며 겪은 문제와 해결 과정, 배운 점을 정리한 개인 회고"
---

3주 동안 5명이 함께 만든 **모뉴(Monew)** 프로젝트가 끝났다.
이 글은 내가 맡은 알림, 라운지, 배포 작업을 중심으로 무엇을 만들었고, 어디서 막혔고, 어떻게 풀었는지 정리한 개인 회고다.

![모뉴 메인 화면](/assets/img/2026-12-10/monew-main.png){: width="700" }
_배포된 모뉴 기사 목록 화면_
 
---

## 1. 프로젝트 개요

**모뉴**는 사용자가 등록한 관심사(키워드)를 기준으로 여러 언론사의 뉴스를 모아 보여 주는 뉴스 통합 서비스다.

- **기간**: 2026.11.20 ~ 2026.12.10 (3주, 중간 발표 11/30)
- **인원**: 백엔드 5명
- **핵심 기능**
  - 사용자 / 관심사 등록과 구독
  - 뉴스 수집 배치와 기사 목록, 기사 댓글과 좋아요
  - 사용자 활동 내역 (MongoDB)
  - 알림
  - 기사 백업과 복구 (S3)
  - (고도화) 키워드 라운지 커뮤니티, 관심사 추천 등

---

## 2. 담당한 작업

| 구분 | 내용 | PR |
|---|---|---|
| 알림 | 댓글 좋아요 / 관심사 새 기사 알림, 조회와 확인 API, 읽은 알림 7일 후 삭제 배치 | [#34](https://github.com/uhae451/sb15-monew-team02/pull/34) |
| 알림 개선 | 읽음/안읽음 표시, 알림 클릭 시 관련 기사로 이동 | [#49](https://github.com/uhae451/sb15-monew-team02/pull/49) |
| 알림 개선 | 활동 내역 댓글, 좋아요 알림 클릭 시 기사 팝업 표시 | [#56](https://github.com/uhae451/sb15-monew-team02/pull/56) |
| 알림 | 대댓글 작성 시 부모 댓글 작성자에게 알림 | [#69](https://github.com/uhae451/sb15-monew-team02/pull/69) |
| 라운지 | 키워드 라운지(커뮤니티) 기능 전체 | [#85](https://github.com/uhae451/sb15-monew-team02/pull/85) |
| 라운지 | 글, 댓글 수정과 댓글 줄바꿈 | [#98](https://github.com/uhae451/sb15-monew-team02/pull/98) |
| 라운지 | 추천 카드로 만든 관심사 라운지 연동, 뒤로가기 버튼 | [#102](https://github.com/uhae451/sb15-monew-team02/pull/102) |
| 배포 | GitHub Actions CI/CD 추가 | [#42](https://github.com/uhae451/sb15-monew-team02/pull/42) |
| 배포 | 배포 후 DuckDNS 주소 자동 갱신 | [#106](https://github.com/uhae451/sb15-monew-team02/pull/106) |

처음 분배받은 파트는 **알림**, **기사 백업/복구**, **배포(AWS ECS)** 였다. 다만 백업/복구 코드는 대부분 팀원이 작성했고, 나는 복구 모달의 날짜 선택 부분 정도만 손댔다.
고도화 기간에는 **키워드 라운지**를 기획부터 구현까지 맡았다.

### 알림

- 댓글에 좋아요가 달리거나, 대댓글이 달리거나, 구독한 관심사에 새 기사가 등록되면 알림을 만든다.
- 처음 명세는 "확인하면 목록에서 사라짐"이었는데, 사용하기 불편해서 **읽음/안읽음을 표시**하는 방식으로 바꿨다.
- 알림을 누르면 읽음 처리와 함께 이동한다. 관심사 알림은 해당 관심사로 필터된 기사 목록으로, 댓글 관련 알림은 **페이지 이동 없이 기사 팝업**을 띄운다.
- 확인한 지 7일이 지난 알림은 **매일 새벽 3시 배치**로 지운다.

![알림 패널](/assets/img/2026-12-10/notification-panel.png){: width="360" }
_읽음/안읽음이 함께 보이는 알림 패널_

### 키워드 라운지

관심사에 등록한 **키워드마다 라운지(게시판)** 가 열리고, 사용자가 **기사 하나를 인용해 글을 쓰고** 댓글, 좋아요, 투표로 이야기를 나누는 커뮤니티 기능이다.

- 관심사 등록, 키워드 수정 시 키워드별 라운지 자동 생성 (이미 있으면 재사용)
- 글쓰기: 기사 1개 인용, 그 기사의 키워드 라운지 최대 3곳에 게시
- 투표: 선택지 2~5개, 기간 하루/3일/일주일, 1인 1표, 1·2위 차이가 10%p 이내면 "의견 갈림" 표시
- 라운지 홈: 내 라운지 칩(새 글 빨간 점), 전체 라운지 검색 패널, 요즘 핫한 라운지, 기간별 인기 글

![라운지 홈](/assets/img/2026-12-10/lounge-home.png){: width="700" }
_라운지 홈: 내 라운지, 전체 인기 글, 요즘 핫한 라운지_

![투표 글 상세](/assets/img/2026-12-10/lounge-poll.png){: width="520" }
_1·2위 차이가 10%p 이내라 "의견 갈림"이 표시된 투표 글_

![라운지 ERD](/assets/img/2026-12-10/erd-lounge.png){: width="720" }
_라운지 관련 테이블 ERD_

### 배포

- AWS **ECS Fargate**에 앱을 올리고, 비용 때문에 RDS 대신 **팀원 PC의 DB를 Tailscale VPN으로 연결**했다. DB와 Tailscale 쪽 설정은 팀원이, AWS 쪽은 내가 맡았다.
- GitHub Actions로 `main`에 머지되면 이미지 빌드, ECR 푸시, ECS 배포까지 자동으로 되게 했다.
- 배포마다 바뀌는 IP 문제를 **DuckDNS 자동 갱신**으로 해결했다.

---

## 3. 기술적 성과

### 기술 스택

| 분류 | 기술 |
|---|---|
| Language / Framework | Java 17, Spring Boot, Spring Data JPA, Spring Batch, Spring AOP |
| DB | PostgreSQL, MongoDB |
| Test | JUnit 5, Mockito, H2, (PostgreSQL 통합 테스트) |
| Infra | AWS ECS Fargate, ECR, Secrets Manager, IAM(OIDC), Tailscale, DuckDNS |
| CI/CD | GitHub Actions |
| Front (제공 코드 수정) | React, TypeScript, Vite |

### 구현하면서 쓴 방법

- **이벤트 리스너로 알림 생성**: 댓글 쪽에서 이미 발행하던 `CommentLikedEvent`를 `@TransactionalEventListener(AFTER_COMMIT)` + `REQUIRES_NEW`로 받았다. 좋아요가 커밋된 뒤에만 알림을 만들고, 알림 저장이 실패해도 좋아요 자체는 롤백되지 않는다.
- **AOP로 다른 도메인과 연결**: 기사 수집, 관심사 등록은 다른 팀원의 코드다. 그 코드를 고치지 않고 `@AfterReturning` Aspect로 감싸서 새 기사 알림과 라운지 생성을 붙였다.
- **새 기사 알림 집계**: 기사 하나마다 알림을 보내면 알림이 폭주하니까, 한 번의 수집이 끝날 때 관심사별로 새 기사 수를 모아 "OO와 관련된 기사가 N건 등록되었습니다." 한 건으로 보낸다.
- **커서 기반 페이지네이션**: 알림 목록은 `createdAt` 커서로 다음 페이지를 조회한다.
- **Spring Batch 정리 작업**: 읽은 지 7일 지난 알림을 지우는 Job을 매일 새벽 3시에 실행하고, 같은 날 중복 실행을 막았다. 설정값으로 끌 수 있다.
- **회원 탈퇴 시 라운지 데이터 정리**: 팀에서 쓰던 `UserHardDeletedEvent` 패턴에 맞춰 라운지 리스너를 추가했다. 기사 삭제는 DB `ON DELETE CASCADE`로 처리해서 기사 서비스 코드를 고치지 않았다.
 
---

## 4. 문제점 및 해결 과정

### 4-1. RDS 없이 ECS에서 팀원 PC의 DB에 연결하기

**Situation**
과제 조건은 "ECS로 배포"였다. 그런데 DB까지 RDS에 올리면 3주 프로젝트치고 비용이 부담됐다. 팀에서는 앱만 ECS에 올리고, DB는 팀원 PC에서 돌리기로 했다.

**Task**
Fargate 태스크 안의 앱이 **코드 수정 없이** 팀원 PC의 PostgreSQL, MongoDB에 접속하게 만들어야 했다.

**Action**
태스크 하나에 컨테이너 3개를 넣었다.

| 컨테이너 | 역할 |
|---|---|
| `monew-app` | Spring Boot 앱 |
| `tailscale` | Secrets Manager에 저장한 키로 VPN 연결 (userspace 모드, SOCKS5 프록시 제공) |
| `db-proxy` | 앱이 `localhost`로 보내는 DB 요청을 VPN 너머 팀원 PC로 전달 |

물론 한 번에 되지 않았다. 12월 1일에 겪은 순서대로 적으면 이렇다.

1. **태스크 정의 "생성" 버튼이 아무 반응이 없었다.** 에러 메시지도 없었다. 다시 보니 환경 변수 이름(`TS_AUTHKEY`, `TS_SOCKS5_SERVER`) 오타, db-proxy 명령어를 줄바꿈 대신 쉼표로 구분해야 하는 형식 문제였다.
2. **17:17 Secrets Manager AccessDenied**: 태스크 실행 역할에 Secrets Manager 읽기 권한이 없었다. 권한을 추가했다.
3. **17:28 tailscale 컨테이너 exit 1 → 17:40 배포 서킷 브레이커 발동**: 필수 컨테이너가 계속 죽으니 ECS가 배포 자체를 롤백했다.
4. **17:43 로그에서 `invalid key` 확인**: 저장해 둔 Tailscale 인증 키가 잘못돼 있었다. 팀원에게 새 키를 받아 Secrets Manager 값을 바꿨다.
5. **18:16 배포 성공**, 18:19 보안 그룹에 8080 포트를 열어 외부 접속까지 확인했다.

![tailscale 실패 로그](/assets/img/2026-12-10/tailscale-invalid-key.png){: width="700" }
_실패: invalid key로 tailscale 인증 실패_

![tailscale 성공 로그](/assets/img/2026-12-10/tailscale-success.png){: width="700" }
_성공: 새 키로 machineAuthorized=true_

**Result**
DB 비용 없이 ECS 배포를 마쳤고, 앱 코드는 한 줄도 바꾸지 않았다.
에러 메시지가 없을 때는 **로그를 컨테이너 단위로** 보는 게 가장 빨랐다. 콘솔 입력보다 JSON으로 태스크 정의를 관리하는 게 실수가 적다는 것도 배웠다.
자세한 과정은 [RDS 없이 ECS에 배포하고 팀원 PC의 DB 연결하기](/posts/ecs-fargate-tailscale-local-db/) 글에 따로 정리했다.

#### 그래서 얼마나 아꼈나

배포는 12월 1일부터 약 10일 동안 운영했다. 아래는 오늘(12/10) 기준 AWS 콘솔의 서비스별 비용이다.

![AWS 비용 및 사용량 분석](/assets/img/2026-12-10/aws-cost-explorer.png){: width="500" }
_12/1 ~ 12/10 서비스별 비용 합계 (금액이 거의 없는 서비스와 12/3 이후 날짜 열은 잘라냄)_

실제로 나간 돈은 **세금 포함 $8.46**, 세금을 빼면 $7.69다. 대부분은 ECS(Fargate) $5.55와 공인 IP 같은 VPC 비용 $0.98이고, DB 비용은 사실상 없다.

같은 기간 동안 DB까지 AWS 관리형 서비스로 띄웠다면 얼마가 더 들었을지, 서울 리전 온디맨드 가격(AWS Price List 기준)으로 계산해 봤다. 비용이 집계된 12/1 ~ 12/9, 9일 기준이다.

| 항목 | 사양 | 단가 | 9일 예상 비용 |
|---|---|---|---|
| RDS for PostgreSQL | db.t4g.micro, Single-AZ, gp3 20 GB | $0.025/h, 스토리지 $0.131/GB·월 | 약 $6.2 |
| Amazon DocumentDB (MongoDB 호환) | db.t3.medium (가장 작은 사양) | $0.119/h | 약 $25.7 + 스토리지·I/O |
| **DB 추가 비용 합계** | | | **약 $31.9** |

| | 9일 비용 (세금 제외) |
|---|---|
| DB까지 AWS에 올렸을 때 (예상) | 약 $39.6 |
| 실제 구성 (DB는 팀원 PC) | $7.69 |
| **절감액** | **약 $31.9 (약 80%)** |

DB를 AWS에 올리지 않아서 **같은 기간 비용을 약 5분의 1로** 줄였다. 한 달로 늘려 보면 DB 비용만 월 $100이 넘는다. 특히 MongoDB를 AWS 안에서 쓰려면 DocumentDB가 필요한데, 가장 작은 인스턴스도 RDS보다 4배 넘게 비쌌다.

> MongoDB Atlas 무료 티어를 쓰거나 프리 티어가 남은 계정이라면 DB 비용을 더 줄일 수도 있었다. 위 표는 "AWS 관리형 DB를 정가로 썼을 때" 기준이다. 대신 팀원 PC가 꺼지면 서비스도 멈추는 위험을 감수한 선택이었다.
{: .prompt-info }

---

### 4-2. 추천으로 만든 관심사에는 라운지가 생기지 않던 문제

**Situation**
라운지는 관심사 코드를 건드리지 않으려고 `InterestService.register`, `updateKeywords`에 AOP(`@AfterReturning`)를 걸어 만들었다.
그런데 배포 서버에서 "환경", "기후" 같은 키워드를 라운지에서 검색하면 **0개**가 나왔다.

**Task**
어떤 경로로 관심사가 생겨도 라운지가 열리게 해야 했다. 단, 이번에도 다른 팀원의 코드는 고치지 않기로 했다.

**Action**
원인을 따라가 보니 팀원이 만든 **온톨로지 추천 카드 수락**(`InterestRecommendationService.acceptRecommendation`)이 `InterestService`를 거치지 않고 `InterestRepository`로 관심사를 직접 저장하고 있었다. 포인트컷에 걸리지 않으니 Aspect가 실행되지 않았던 것이다. 서버를 재시작하면 시작 시 초기화 로직이 라운지를 만들어서, 처음에는 원인을 찾기 더 헷갈렸다.

- `LoungeCreationAspect`에 `acceptRecommendation` 지점을 추가했다.
- 수락 응답에 담긴 키워드(새 관심사의 키워드, 또는 기존 관심사에 합쳐진 뒤의 전체 키워드)로 라운지를 만든다.
- 수락이 실패하면 라운지를 만들지 않고, 라운지 생성이 실패해도 수락 결과에는 영향이 없게 했다 (로그만 남김).
- `LoungeRecommendationAspectTest`를 추가해서, 나중에 추천 쪽 메서드 이름이나 반환 타입이 바뀌면 테스트가 깨져 연동이 끊긴 걸 바로 알 수 있게 했다.

![추천 수락 포인트컷](/assets/img/2026-12-10/lounge-recommend-aspect.png){: width="620" }
_LoungeCreationAspect에 추가한 acceptRecommendation 포인트컷_

**Result**
추천 카드로 만든 관심사도 바로 라운지가 열렸다 ([PR #102](https://github.com/uhae451/sb15-monew-team02/pull/102)).
AOP는 다른 코드를 건드리지 않아서 편하지만, **"그 메서드를 거친다"는 가정이 깨지면 조용히 동작하지 않는다**는 걸 배웠다. 그래서 연동 지점마다 테스트로 계약을 묶어 두는 게 중요하다.

### 4-3. 배포할 때마다 바뀌는 접속 주소

**Situation**
ALB 없이 Fargate 태스크의 공인 IP로 접속하고 있었는데, 막바지에 기능이 계속 추가되면서 재배포가 잦아졌다. 배포할 때마다 IP가 바뀌어 팀원들에게 새 주소를 공유해야 했다.

**Task**
추가 비용 없이 항상 같은 주소로 접속할 수 있게 해야 했다. ALB는 띄워 두는 것만으로 월 비용이 나와서 제외했다.

**Action**
- 무료 DNS인 DuckDNS에 `monew-lounge.duckdns.org`를 만들었다.
- GitHub Actions 배포 워크플로 마지막에 단계를 추가했다. 서비스 안정화를 기다린 뒤 실행 중인 태스크 → ENI → 공인 IP를 조회해 DuckDNS를 갱신하고, 응답이 `OK`가 아니면 실패 처리한다.
- OIDC로 연결된 IAM 역할에 `ecs:ListTasks`, `ecs:DescribeTasks`, `ec2:DescribeNetworkInterfaces` 권한을 추가하고, 토큰은 GitHub Secrets에 넣었다.

![GitHub Actions 배포 성공](/assets/img/2026-12-10/actions-duckdns.png){: width="640" }
_배포 마지막 단계에서 DuckDNS 갱신 OK_

**Result**
배포가 끝나면 주소가 자동으로 새 IP를 가리키게 됐고, 팀원들은 같은 주소 하나로만 접속하면 됐다 ([PR #106](https://github.com/uhae451/sb15-monew-team02/pull/106)). 추가 비용은 없다.
과정은 [ECS Fargate 재배포마다 바뀌는 IP, ALB 없이 DuckDNS로 고정 주소 만들기](/posts/ecs-fargate-duckdns-fixed-domain/) 글에 정리했다.
 
---

## 5. 협업 및 피드백

- **남의 코드는 최대한 건드리지 않기**: 기사 수집(새 기사 알림), 관심사(라운지 생성), 추천(라운지 연동)은 모두 다른 팀원의 코드였다. 직접 고치는 대신 이벤트와 AOP로 붙였고, PR 본문에 "이 메서드의 이름이나 반환값을 바꾸면 알림이 멈춘다"처럼 **연동 영향**을 따로 적어 두었다.
- **대댓글 알림**: 댓글 이벤트에 부모 댓글 정보가 없었다. 팀원의 이벤트 클래스를 바꾸는 대신 리스너에서 댓글 저장소로 부모 댓글을 조회하는 방식을 택했다 ([PR #69](https://github.com/uhae451/sb15-monew-team02/pull/69)).
- **받은 리뷰**: 라운지 수정 PR에서 "html 파일의 .js, .css 파일명만 바꿔 주시면 될 것 같습니다"라는 변경 요청을 받았다. 프론트를 다시 빌드하면 번들 파일명이 바뀌는데 `index.html`이 예전 이름을 가리키고 있었다. 이후로는 빌드 결과물을 올릴 때 `index.html`과 파일명을 같이 확인했다 ([리뷰 링크](https://github.com/uhae451/sb15-monew-team02/pull/98#pullrequestreview-6231933834)).
- **역할 분담한 배포**: DB와 Tailscale은 팀원 PC 쪽에서, AWS는 내가 맡았다. 키 교체처럼 양쪽이 맞물리는 작업은 메신저로 바로바로 주고받으며 해결했다.
- **리뷰어로서**: 다른 팀원의 PR도 꾸준히 리뷰하고 승인했다. [느낀 점 한두 줄 직접 작성: 예) 리뷰하면서 다른 도메인 구조를 이해하게 되어 AOP 연결 지점을 찾기 쉬웠다]
 
---

## 6. 코드 품질 및 최적화

- **TDD**: 알림은 테스트를 먼저 작성하고 실패를 확인한 다음 구현하는 순서로 진행했다. 커밋도 `Test:` → `Feat:` 순서로 남겼다. 알림 테스트는 단위(Mockito), 컨트롤러, H2 통합(좋아요 커밋/롤백, 수집 Aspect, 삭제 배치 Job)까지 90개 가량이다.
- **공통 코드 수정 최소화**: 라운지는 공통 `ErrorCode`를 새로 추가하지 않고 기존 코드를 재사용했다. 공용 파일 충돌을 줄이기 위해서였다.
- **연동 지점은 테스트로 고정**: `NewArticleNotificationAspectTest`, `LoungeRecommendationAspectTest`처럼 다른 도메인 메서드에 의존하는 부분은 테스트로 묶어서, 시그니처가 바뀌면 바로 알 수 있게 했다.
- **알림 폭주 방지**: 새 기사 알림을 기사 단위가 아니라 수집 1회 + 관심사 단위로 집계해 보낸다.
- **집계 쿼리 대신 이벤트 시점 계산**: "요즘 핫한 라운지" 점수(새 글×3 + 댓글×2 + 좋아요×1)를 조회할 때마다 계산하지 않고, 글과 댓글, 좋아요가 생길 때 누적한다.
- **테이블을 늘리지 않은 선택**: 내 라운지의 새 글 빨간 점은 방문 기록 테이블 대신 브라우저 localStorage의 방문 시간으로 처리했다.
 
---

## 7. 향후 개선 사항 및 제안

- **DB 이전**: 팀원 PC가 꺼지면 서비스도 멈춘다. 실제 운영이라면 RDS 같은 관리형 DB로 옮겨야 한다.
- **고정 주소와 HTTPS**: DuckDNS는 임시방편이다. ALB(또는 Elastic IP)와 인증서로 고정 주소, HTTPS를 갖추고 싶다.
- **AOP 의존 줄이기**: 관심사 생성 경로가 늘어날 때마다 포인트컷을 추가해야 했다. 관심사 쪽에서 `InterestCreatedEvent` 같은 도메인 이벤트를 발행하면 라운지는 이벤트만 받으면 된다. 다음 프로젝트에서는 처음부터 팀 차원에서 이벤트 규칙을 정하고 싶다.
- **라운지 알림 확장**: 내 라운지에 새 글이 올라오면 알림을 받는 기능은 설계까지 하지 못했다.
- **태스크 정의를 코드로 관리**: 콘솔 입력 실수로 시간을 많이 썼다. 태스크 정의 JSON을 저장소에서 관리하고 배포 때 함께 반영하는 방식이 좋겠다.

---

## 마치며

[직접 작성: 3주를 돌아본 소감 3~5줄. 예) 처음 맡은 알림에서 시작해 라운지 기획, 배포까지 하게 된 과정, 가장 힘들었던 순간(12/1 배포), 팀원들에게 고마운 점, 다음에 다르게 해 보고 싶은 것]

- GitHub: [uhae451/sb15-monew-team02](https://github.com/uhae451/sb15-monew-team02)
- 시연 영상: [시연 영상 링크]
 

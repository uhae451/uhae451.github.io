---
title: "[AWS] push 한 번에 일어나는 일: GitHub Actions → ECR → ECS Fargate → Tailscale DB → DuckDNS"
date: 2026-12-10 22:00:00 +0900
categories: [AWS]
tags: [aws, ecs, fargate, ecr, github-actions, oidc, tailscale, gost, duckdns, ci-cd]
description: "모뉴 프로젝트에서 main에 머지한 순간부터 사용자가 접속하기까지, 배포 구조 전체를 10단계로 정리"
---

프로젝트 기간 동안 배포 쪽 글을 두 개 썼다.

- [RDS 없이 ECS Fargate에서 팀원 PC DB에 붙어보기 (Tailscale + gost 삽질기)](/posts/ecs-fargate-tailscale-local-db/)
- [ECS Fargate 재배포마다 바뀌는 IP, ALB 없이 DuckDNS로 고정 주소 만들기](/posts/ecs-fargate-duckdns-fixed-domain/)

둘 다 그때그때 막힌 문제를 푼 기록이라, main에 머지하면 무슨 일이 일어나는지 처음부터 끝까지 설명하려니 한 번에 정리가 안 됐다.
그래서 이번에는 트러블슈팅은 빼고, push 한 번에 일어나는 일을 처음부터 끝까지 순서대로 적어 봤다.

## 전체 그림

![모뉴 배포 아키텍처 전체 그림](/assets/img/2026-12-10-monew-deploy-architecture/overview.png)
_숫자는 아래 1~10단계 번호와 같다. (0단계는 개념 설명이라 그림에는 없다.)_

main에 머지하면 GitHub Actions가 이미지를 만들어 ECR에 올리고, ECS 서비스가 새 Fargate 태스크로 갈아 끼운다. 태스크는 Tailscale로 팀원 PC의 DB에 붙고, 마지막에 DuckDNS 주소를 새 IP로 바꾼다.

글에 나오는 실제 이름은 이렇다.

| 항목 | 이름 |
|---|---|
| ECS 클러스터 | `monew` |
| ECS 서비스 | `monew-app-task-service-rxf2pcte` |
| 태스크 정의 | `monew-app-task` |
| ECR 리포지토리 | `monew-app` |
| GitHub Actions용 IAM 역할 | `github-actions-aws` |
| Tailscale 인증 키 (Secrets Manager) | `monew-tailscale` |
| 접속 주소 | `monew-lounge.duckdns.org:8080` |

## 0단계. 왜 이미지를 만드나

ECS는 jar나 소스코드를 바로 실행하지 못하고 Docker 이미지만 실행한다.
이미지는 Java 17, 빌드된 jar, 실행 명령을 한 번에 묶어 둔 것이라 어디서 돌려도 똑같이 뜬다.
만드는 방법은 리포 루트의 `Dockerfile`에 적혀 있다.

## 1단계. main에 push → GitHub Actions 시작

PR이 main에 머지되면 GitHub이 빈 리눅스 VM(러너)을 하나 띄워서 `deploy.yml`에 적힌 단계를 위에서부터 실행한다.
사람이 손대는 건 여기까지다.

## 2단계. 코드 체크아웃

러너는 빈 컴퓨터라서 리포 코드부터 내려받는다.

## 3단계. AWS 출입증 받기 (OIDC)

러너가 AWS를 건드리려면 권한이 필요하다. Access Key를 시크릿에 넣어 두는 방법도 있지만 여기서는 OIDC를 썼다.

1. GitHub이 러너에게 "uhae451/sb15-monew-team02 리포의 워크플로"라는 서명된 토큰을 준다.
2. 러너가 그 토큰을 들고 AWS에 `github-actions-aws` 역할을 쓰겠다고 요청한다.
3. AWS 쪽에는 "GitHub 토큰은 믿되, 우리 리포 것만"이라고 미리 설정해 뒀다. 확인이 끝나면 1시간짜리 임시 키를 내준다.

저장해 둔 키가 없으니 키가 새어 나갈 걱정도 없다.

## 4단계. ECR 로그인

ECR은 AWS 안에 있는 비공개 Docker 이미지 저장소다.
같은 AWS 안이라 ECS가 이미지를 빨리 가져가고, IAM 권한으로 접근도 막을 수 있어서 Docker Hub 대신 이걸 썼다.
3단계에서 받은 임시 키로 ECR 비밀번호를 받아 러너의 docker가 로그인한다.

## 5단계. 이미지 빌드 & ECR 푸시

`Dockerfile`대로 Gradle 빌드를 하고, 나온 jar로 이미지를 만든다. 태그는 커밋 해시로 붙여서 ECR `monew-app`에 올린다.
태그만 봐도 지금 어느 커밋이 떠 있는지 알 수 있고, 문제가 생기면 이전 태그로 돌리면 된다.

## 6단계. 태스크 정의 새 개정 등록

태스크 정의는 어떤 이미지를, CPU와 메모리를 얼마나 주고, 어떤 시크릿을 넣어서, 어떤 컨테이너와 같이 띄울지 적어 둔 설계도다.
워크플로는 기존 설계도에서 monew-app 컨테이너의 이미지 주소만 새 태그로 바꿔 `monew-app-task:N+1`로 등록한다.

처음에 헷갈렸던 게, 이렇게 등록만 해서는 아무 일도 안 일어난다. 설계도가 한 장 늘어난 것뿐이다.

![태스크 정의 개정과 서비스 업데이트](/assets/img/2026-12-10-monew-deploy-architecture/revision.png)
_설계도를 새로 등록(⑥)하는 것과, 서비스가 그 설계도를 쓰게 하는 것(⑦)은 별개다._

## 7단계. 서비스 업데이트 → 태스크 교체

서비스는 "설계도 N번으로 태스크를 항상 1개 띄워 둬라"를 지키는 역할이다.
번호를 고정해서 들고 있기 때문에 새 개정이 생겨도 알아서 바꾸지 않는다.

그래서 워크플로가 서비스 업데이트로 "이제 N+1 써"라고 알려 줘야 한다.
그러면 서비스가 새 이미지로 Fargate에 새 태스크를 먼저 띄우고, 정상이면 옛 태스크를 내린다.
새 태스크가 계속 죽으면 서킷 브레이커가 배포를 멈춘다.

콘솔에서 손으로 배포할 때도 똑같이 **서비스 > 서비스 업데이트 > 새 개정 선택**까지 해야 실제로 바뀐다.

## 8단계. 태스크 안에서 DB 연결

이 구조에서 제일 특이한 부분이다. RDS 대신 팀원 PC의 Docker에 띄운 PostgreSQL과 MongoDB를 쓰고, Tailscale 사설망으로 이어 붙였다.
(이렇게 한 이유와 삽질 과정은 [Tailscale 글](/posts/ecs-fargate-tailscale-local-db/)에 있다.)

태스크 하나에 컨테이너가 3개 있고, 셋은 같은 `localhost`를 쓴다.

| 컨테이너 | 역할 |
|---|---|
| `monew-app` | 스프링 부트 앱. DB 주소로 `localhost:15432`만 안다. |
| `db_proxy` (gost) | 주소를 바꿔 주는 역할. 15432로 온 요청을 팀원 PC의 5432로 넘긴다. |
| `tailscale` | 사설망에 들어간 뒤 `127.0.0.1:1055`에 SOCKS5 출구를 연다. |

사설망으로 나가는 길은 1055 하나뿐이고, db-proxy가 요청을 그 길로 보내 준다고 보면 된다.

![태스크 안에서 팀원 PC DB까지 가는 경로](/assets/img/2026-12-10-monew-deploy-architecture/task.png)

순서대로 보면 다음과 같다.

1. **[ECS]** Secrets Manager의 `monew-tailscale`에서 Tailscale 인증 키를 꺼내 tailscale 컨테이너에 환경 변수로 넣어 준다.
2. **[tailscale]** 그 키로 Tailscale에 로그인해 사설망에 들어가고, 팀원 PC와 암호화 터널을 만든다.
3. **[tailscale]** Fargate에서는 다른 컨테이너가 이 터널을 바로 쓸 수 없어서, `127.0.0.1:1055`에 출구(SOCKS5)를 연다.
4. **[monew-app]** `localhost:15432`로 DB에 연결한다. 앱은 1055도, 팀원 PC 주소도 모른다.
5. **[db-proxy]** 15432로 온 요청을 "1055를 거쳐 팀원 PC의 5432로" 바꿔 넘긴다. Mongo도 같은 방식으로 17017 → 27017이다.
6. **[tailscale]** 1055로 들어온 요청을 터널에 실어 팀원 PC로 보낸다.
7. **[팀원 PC의 tailscale]** 받은 요청을 PC 안의 PostgreSQL(또는 MongoDB)에 전달한다.
8. **[팀원 PC의 DB]** 쿼리를 처리하고 응답한다.
9. 응답은 같은 길을 거꾸로 따라 monew-app까지 돌아온다.

실제 태스크 정의에는 이렇게 들어가 있다. tailscale 컨테이너는 `TS_SOCKS5_SERVER`로 1055 출구를 열고, 인증 키는 `secrets`로 Secrets Manager에서 받아 온다.

![tailscale 컨테이너 설정 JSON](/assets/img/2026-12-10-monew-deploy-architecture/tailscale-container.png)
_`TS_USERSPACE=true`는 Fargate처럼 네트워크 장치를 직접 만들 수 없는 환경에서 Tailscale을 돌리기 위한 설정이다._

db-proxy는 gost 이미지 하나면 된다. `-L`은 "이 포트로 받아서 저기로 보내라", `-F`는 "보낼 때 1055를 거쳐라"라는 뜻이다.

![db_proxy 컨테이너 설정 JSON](/assets/img/2026-12-10-monew-deploy-architecture/db-proxy-container.png)
_`-L`로 15432 → 팀원 PC:5432, 17017 → 팀원 PC:27017을 매핑하고, `-F`로 1055 출구를 지정했다._

굳이 이렇게 한 건 돈 때문이다. RDS에 Mongo용 DocumentDB까지 붙이면 매달 비용이 나온다. 그렇다고 팀원 PC의 DB 포트를 인터넷에 그냥 열어 두기는 불안했다.
사설망으로 묶어 두니 DB 비용은 0원이고, DB 포트도 같은 tailnet 안에서만 닿는다.

## 9단계. DuckDNS 갱신

Fargate 태스크는 새로 뜰 때마다 공인 IP가 바뀐다. 고정 주소를 주는 ALB는 비용이 들어서 안 썼다.
대신 워크플로 마지막에 새 IP를 찾아서 DuckDNS에 알려 준다.
(설정 과정은 [DuckDNS 글](/posts/ecs-fargate-duckdns-fixed-domain/)에 있다.)

![러너가 새 IP를 찾아 DuckDNS를 갱신하는 순서](/assets/img/2026-12-10-monew-deploy-architecture/duckdns.png)

1. **[러너 → AWS]** 새 태스크 → 네트워크 카드(ENI) → 공인 IP 순서로 꺼낸다.
2. **[러너 → DuckDNS]** `https://www.duckdns.org/update?domains=monew-lounge&token=<토큰>&ip=<새 IP>`로 요청한다. 도메인과 토큰은 GitHub 시크릿 `DUCKDNS_DOMAIN`, `DUCKDNS_TOKEN`에서 꺼내고, 토큰이 "이 도메인 주인이 맞다"는 증명이다.
3. **[DuckDNS]** 토큰이 맞으면 도메인이 새 IP를 가리키게 바꾸고 `OK`, 틀리면 `KO`를 돌려준다.
4. **[러너]** `OK`가 아니면 워크플로를 실패 처리한다. 그래서 Actions가 초록불이면 DuckDNS 갱신까지 끝난 것이다.

DNS 캐시 때문에 새 IP가 잡히기까지 몇십 초에서 몇 분은 걸린다.

## 10단계. 사용자 접속

사용자가 `monew-lounge.duckdns.org:8080`으로 들어오면 이렇게 흘러간다.

1. DuckDNS가 지금 떠 있는 태스크의 공인 IP를 알려 준다.
2. 보안 그룹은 8080만 열어 뒀기 때문에, 그 포트로 들어온 요청만 monew-app까지 간다.
3. monew-app은 8단계 경로로 팀원 PC의 DB를 조회해서 응답한다.

## 마무리

ECR, 태스크 정의, 서비스가 각자 하는 일이 달라서 처음에는 많이 헷갈렸다.
특히 태스크 정의를 등록하는 것과 서비스를 업데이트하는 게 따로라는 걸 이해하는 데 시간이 좀 걸렸다.

RDS랑 ALB를 안 쓰려고 Tailscale, DuckDNS 같은 우회로를 붙이다 보니 구조가 좀 복잡해졌지만, 덕분에 각 단계가 왜 필요한지는 확실히 알게 됐다.
실제 서비스라면 RDS와 ALB를 쓰는 게 맞겠지만, 한 달짜리 팀 프로젝트에서 돈 안 들이고 ECS 배포 조건을 맞추기에는 충분했다.

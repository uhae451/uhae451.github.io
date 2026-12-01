---
title: "[트러블슈팅] RDS 없이 ECS Fargate에서 팀원 PC DB에 붙어보기 (Tailscale + gost 삽질기)"
date: 2026-12-01 19:00:00 +0900
categories: [Troubleshooting, AWS]
tags: [aws, ecs, fargate, tailscale, gost, secrets-manager, spring-boot, postgresql, mongodb]
description: "RDS 대신 팀원 PC의 DB를 Tailscale 사이드카와 gost 프록시로 ECS Fargate에 연결하면서 겪은 삽질 기록"
---

중급 프로젝트를 시작한 뒤 가장 먼저 한 일은 파트 분배였다.
초급 프로젝트에서도 대시보드와 배포를 맡았는데, 중급 프로젝트에서도 배포 파트를 맡게 되었다.
초급 프로젝트에서는 Railway를 사용해 비교적 간단하게 배포했지만, 중급부터는 AWS로 배포를 하기 시작했다.

## 배경: 왜 RDS를 쓰지 않았나

배포 조건은 "ECS로 배포할 것"이었다. 보통이면 앱은 ECS, DB는 RDS로 가면 끝이지만 문제가 있었다.

- 우리는 취준생이라 돈이 없다.
- Postgres만이 아니라 **Mongo도** 필요하다. AWS에서 Mongo를 쓰려면 DocumentDB인데, 제일 작은 것도 한 달에 몇만 원 단위로 나온다. RDS Postgres까지 합치면 학생 팀이 한 달 내기엔 부담스럽다.
- 데모 기간은 한 달 정도고, 트래픽은 사실상 심사위원이랑 우리뿐이다.

그래서 팀에서 정한 방법은 **ECS에는 앱만 올리고, DB는 팀원 PC의 Docker에서 돌리고, 둘을 Tailscale(VPN)로 잇는 것**이었다. DB 비용은 0원이다.

## 역할 분담

- **팀원**: 자기 PC에 Postgres/Mongo 띄우기, Tailscale 설정, 그리고 ECS가 tailnet에 들어올 수 있는 **auth key 발급**
- **나**: 그 키와 DB 주소를 받아서 **AWS 쪽 전부** (Secrets Manager, ECS 태스크 정의, 서비스, 보안 그룹, 배포)

이 글은 내가 맡은 AWS 쪽 이야기다. 팀원에게 받은 건 딱 두 개, **auth key** 하나와 **팀원 PC의 tailnet IP**(`<TAILNET_DB_IP>`, DB는 5432/27017 포트)였다.

## 전체 흐름

전체적으로는 Tailscale에서 AWS ECS가 사용할 출입증을 만들고, AWS ECS에서 그 출입증을 등록하는 과정이다.
AWS가 Tailscale에 접근 권한을 요청하는 것이 아니라, Tailscale 관리자가 AWS ECS에 접근 권한을 부여하는 방식이다.

다른 팀원이 서버 PC에서 Tailscale 설정을 마친 뒤에 작업을 시작했다.

## 작업 순서

### 1. 인증키 저장

AWS Secrets Manager 콘솔에 접속해서 **새 보안 암호 저장 > 다른 유형의 보안 암호**를 선택한다.
키/값 페어에 보안 암호 키 `TS_AUTHKEY`를 등록하고, 보안 암호 값에는 Tailscale에서 받은 키 값을 등록한다.

![Secrets Manager에서 다른 유형의 보안 암호로 TS_AUTHKEY 등록](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%207.39.41.png)

이때 사용한 `TS_AUTHKEY`는 임의 값이어도 상관없지만, 이후 Tailscale 컨테이너를 생성할 때 그대로 사용하게 된다.
이렇게 생성한 보안 암호의 ARN을 복사해 둔다. ARN은 AWS 내부에서 특정 리소스를 식별하는 고유한 주소다.

### 2. ECS에 인증키를 읽을 권한 부여

**AWS > IAM > 역할 > ecsTaskExecutionRole > 권한 추가**로 들어간다.
(새로운 정책을 만들어도 상관없지만, 새로 만들경우 AmazonECSTaskExecutionRolePolicy 정책을 추가한다.)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "앞에서 생성한 보안 암호의 전체 ARN"
    }
  ]
}
```

접근 대상은 방금 생성한 보안 암호의 ARN으로 제한한다.


이렇게 해야 ECS가 실행될 때 Secrets Manager에서 인증키를 가져올 수 있다.

![ecsTaskExecutionRole에 추가한 Secrets Manager 읽기 정책](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%207.55.37.png)

### 3. AWS ECS 설정

**ECS > 태스크 정의 > 기존 앱 태스크 > 새 개정 생성**
(기존에 앱을 등록하던 방식 그대로 앱을 Task로 등록한 뒤, 새 개정을 생성한다.)

총 3개의 컨테이너를 생성한다.

1. 기존 앱 컨테이너
2. Tailscale 컨테이너 (VPN 연결 담당)
3. DB Proxy 컨테이너 (Spring의 DB 요청 전달 담당)

#### 3-1. Tailscale 컨테이너 설정

| 입력 항목 | 설정값 |
|---|---|
| 이름 | tailscale |
| 이미지 URI | tailscale/tailscale:latest |
| 필수 컨테이너 | 예 |
| 포트 매핑 | 추가하지 않음 |

환경 변수(Environment variables) 항목에는 다음 값을 입력한다.

| Key | Value |
|---|---|
| TS_HOSTNAME | monew-ecs |
| TS_USERSPACE | true |
| TS_SOCKS5_SERVER | 127.0.0.1:1055 |

그리고 인증키는 일반 환경 변수가 아닌 **ValueFrom** 유형으로 등록한다.

| Key | Value type | Value |
|---|---|---|
| TS_AUTHKEY | ValueFrom | 앞에서 복사한 Secrets Manager ARN |

![Tailscale 컨테이너 환경 변수 설정](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.16.09.png)

태스크가 실행되면 Tailscale 컨테이너가 인증키를 이용해 자동으로 개인 Tailscale 네트워크에 등록된다.

#### 3-2. DB Proxy 컨테이너 설정

Fargate에서는 일반적인 VPN 네트워크 인터페이스를 사용하는 데 제약이 있어서, DB 통신을 Tailscale로 전달하는 용도로 둔 컨테이너다.

| 입력 항목 | 설정값 |
|---|---|
| 이름 | db-proxy |
| 이미지 URI | gogost/gost:latest |
| 필수 컨테이너 | 예 |
| 포트 매핑 | 추가하지 않음 |

추가로 컨테이너의 명령(도커 구성 > 명령)에 다음 실행 인수를 지정한다.

```text
-L,tcp://127.0.0.1:15432/x.x.x.x:5432,-L,tcp://127.0.0.1:17017/x.x.x.x:27017,-F,socks5://127.0.0.1:1055
```

`x.x.x.x`에는 실제 Tailscale IP를 넣는다.
5432는 Postgres, 27017은 Mongo 포트이므로 사용하는 DB만 등록하면 된다.
gost는 Spring Boot의 DB 통신을 Tailscale로 전달해 주는 역할을 한다.

![db-proxy 컨테이너의 도커 명령 설정](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.17.32.png)

#### 3-3. 기존 Spring 컨테이너 수정

DB 접속 정보를 Tailscale에서 사용하는 username과 password로 변경하고, URL은 아래처럼 바꾼다.

```text
jdbc:postgresql://127.0.0.1:15432/db_name
```

`db_name`에는 만들어 둔 DB 이름을 입력한다.

#### 요청 흐름

1. Spring이 `127.0.0.1:15432`로 DB 요청을 보낸다.
2. DB Proxy(gost)가 이를 `127.0.0.1:1055`(Tailscale의 SOCKS5)로 전달한다.
3. Tailscale 컨테이너가 개인 서버(`x.x.x.x`)와 통신한다.

이렇게 만든 Task를 클러스터 서비스에 등록하면 된다.
해당 태스크에는 컨테이너 3개가 들어 있으며, 배포에 성공하면 개인 PC에서도 DB 접근 로그를 확인할 수 있다.

## 트러블슈팅

### 1. 배포하자마자 태스크가 바로 멈췄다

Secrets Manager 값을 읽지 못해서 에러가 발생했다.
ECS가 Secrets Manager에서 키를 꺼내 오려면 권한이 필요한데 그게 없었다.
생성한 태스크의 태스크 실행 역할은 `ecsTaskExecutionRole`로 되어 있었는데, 해당 권한 내용이 빠져 있는 것을 확인하고 추가해서 해결했다.

### 2. Tailscale 컨테이너가 죽었는데 exit code 1만 나왔다

로그를 보려고 했더니 아무것도 없었다. 확인해 보니 Tailscale 컨테이너는 로그 수집이 꺼진 상태여서 죽은 이유가 나오지 않았던 것이다.

![컨테이너 로그 수집 사용 체크](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.33.49.png)

### 3. 로그를 켜 보니 Tailscale 키가 유효하지 않았다

로그를 켜고 나서야 원인을 확인할 수 있었다. Tailscale 키가 유효하지 않다는 에러였다.

![Tailscale 컨테이너 로그의 invalid key 에러](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.35.18.png)

담당 서버 팀원과 확인해 봤지만 유효기간은 넉넉했고 오타 같은 문제도 없었다.
문제는 Tailscale 컨테이너에 등록한 `TS_AUTHKEY`의 값이었다. ARN 뒤에, Secrets Manager에 등록한 보안 암호 키를 `:TS_AUTHKEY::` 형태로 추가해야 했다.
해당 환경 변수를 수정한 뒤 정상적으로 서비스가 배포되었다.

![valueFrom ARN 뒤에 :TS_AUTHKEY:: 추가](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.38.11.png)

### 4. 배포는 성공했는데 퍼블릭 IP로 접속하니 아무 화면도 나오지 않았다

원인은 보안 그룹 인바운드 설정이었다.
이 서비스는 기본 VPC에서 생성되는 default 보안 그룹을 사용했는데, default 보안 그룹의 인바운드 규칙은 "모든 트래픽, 모든 프로토콜, 모든 포트 범위" 하나뿐이었다.
여기에 **사용자 지정 TCP, TCP 프로토콜, 8080 포트, 소스 0.0.0.0/0** 규칙을 추가하자 퍼블릭 IP로 정상 접속되는 것을 확인했다.

![default 보안 그룹 인바운드 규칙에 8080 포트 추가](/assets/img/2026-12-01-ecs-fargate-tailscale-local-db/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202026-12-01%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%208.43.40.png)

## 마무리

이후 모든 서비스가 정상적으로 동작했고, 팀원의 DB 서버에도 로그와 데이터가 저장되는 것까지 확인했다.

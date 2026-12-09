---
title: "[트러블슈팅] ECS Fargate 재배포마다 바뀌는 IP, ALB 없이 DuckDNS로 고정 주소 만들기"
date: 2026-12-09 21:00:00 +0900
categories: [Troubleshooting, AWS]
tags: [aws, ecs, fargate, duckdns, github-actions, iam, ci-cd, dns]
description: "Fargate 태스크의 공인 IP가 배포마다 바뀌는 문제를, 무료 DuckDNS와 GitHub Actions 자동 갱신으로 해결한 기록"
---

중급 프로젝트를 AWS에 배포한 뒤, 프로젝트 막바지에 새로운 기능들을 계속 도입하면서 재배포가 잦아졌다.
문제는 GitHub Actions로 재배포가 될 때마다 ECS Fargate 태스크의 공인 IP가 매번 바뀐다는 것이었다. 배포할 때마다 바뀐 IP를 팀원들에게 다시 공유해야 하는 번거로움이 있었다.

## 배경: 왜 ALB가 아니라 DuckDNS인가

고정 IP(Elastic IP)나 ALB를 붙이면 언제든 하나의 주소로 접속할 수 있어 편하다.
하지만 ALB는 띄워 두는 것만으로도 한 달에 몇만 원 단위의 비용이 나오고, 중급 프로젝트에서 그만큼 쓰기는 부담스러웠다.
그래서 **무료 DNS 서비스**를 쓰기로 했고, 그중에 찾은 것이 **DuckDNS**다.

전체 흐름은 다음과 같다.

1. DuckDNS에서 도메인을 만들고 토큰을 GitHub Secrets에 저장한다.
2. 배포 워크플로 마지막에 "새 태스크의 공인 IP를 찾아 DuckDNS에 갱신"하는 단계를 추가한다.
3. 그 단계가 AWS에서 IP를 조회할 수 있도록 GitHub Actions용 IAM 역할에 권한을 추가한다.

## 작업 순서

### 1. DuckDNS 도메인 생성과 토큰 등록

[https://www.duckdns.org/domains](https://www.duckdns.org/domains)에 접속해 GitHub 계정으로 로그인한다.
로그인 후 **add domain**에 원하는 서브 도메인을 입력해 생성한다. 당연히 다른 사람이 쓰고 있는 이름과는 중복될 수 없다.

생성이 완료되면 화면 가운데에 계정 정보가 나오는데, 여기서 **token** 값을 복사해 둔다.

![DuckDNS 계정 정보의 token과 생성한 도메인 목록](/assets/img/2026-12-09/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-12-09%20%EC%98%A4%ED%9B%84%209.18.47.png)
_토큰은 이 도메인의 IP를 바꿀 수 있는 키이므로 외부에 노출되지 않게 주의한다._

복사한 토큰은 배포 중인 GitHub 저장소에 등록한다.
**Repository > Settings > Secrets and variables > Actions > New repository secret**으로 들어가 두 개의 값을 만든다.

| Name | Secret |
|---|---|
| DUCKDNS_DOMAIN | 등록한 서브 도메인 (`.duckdns.org` 앞부분) |
| DUCKDNS_TOKEN | 복사해 온 토큰 값 |

### 2. 배포 워크플로에 DuckDNS 갱신 단계 추가

CI/CD 배포 yml 파일의 마지막에 아래 단계를 추가한다.
서비스가 안정화될 때까지 기다리는 단계(`wait-for-service-stability`) **뒤에** 두어야 새로 뜬 태스크의 IP를 가져올 수 있다.

```yaml
- name: DuckDNS 주소를 새 공인 IP로 갱신
  env:
    DUCKDNS_DOMAIN: ${{ secrets.DUCKDNS_DOMAIN }}
    DUCKDNS_TOKEN: ${{ secrets.DUCKDNS_TOKEN }}
  run: |
    TASK_ARN=$(aws ecs list-tasks --cluster $ECS_CLUSTER --service-name $ECS_SERVICE \
      --desired-status RUNNING --query 'taskArns[0]' --output text)
    ENI_ID=$(aws ecs describe-tasks --cluster $ECS_CLUSTER --tasks $TASK_ARN \
      --query "tasks[0].attachments[0].details[?name=='networkInterfaceId'].value" --output text)
    PUBLIC_IP=$(aws ec2 describe-network-interfaces --network-interface-ids $ENI_ID \
      --query 'NetworkInterfaces[0].Association.PublicIp' --output text)
    echo "task=$TASK_ARN eni=$ENI_ID ip=$PUBLIC_IP"
    RESULT=$(curl -fsS "https://www.duckdns.org/update?domains=${DUCKDNS_DOMAIN}&token=${DUCKDNS_TOKEN}&ip=${PUBLIC_IP}")
    echo "DuckDNS 응답: $RESULT"
    [ "$RESULT" = "OK" ] || exit 1
```

하는 일을 순서대로 보면 다음과 같다.

1. 서비스에서 실행 중인 태스크를 찾는다. (`ecs list-tasks`)
2. 그 태스크에 붙은 네트워크 인터페이스(ENI) ID를 꺼낸다. (`ecs describe-tasks`)
3. ENI에서 공인 IP를 조회한다. (`ec2 describe-network-interfaces`)
4. DuckDNS 업데이트 API로 도메인의 IP를 바꾼다. 응답이 `OK`가 아니면 단계를 실패 처리한다.

`$ECS_CLUSTER`, `$ECS_SERVICE`는 워크플로 상단 `env`에 이미 정의해 둔 클러스터/서비스 이름이다.

### 3. GitHub Actions 역할에 IAM 권한 추가

위 단계에서 쓰는 `aws ecs`, `aws ec2` 명령은 기존 배포 권한에는 없던 조회 권한이 필요하다.
AWS 콘솔에서 GitHub Actions가 사용하는 역할에 권한을 추가한다.

**IAM > 역할 > (GitHub Actions용 역할) > 권한 추가 > 인라인 정책 생성**으로 들어가 JSON 편집기에 아래 정책을 입력한다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecs:ListTasks",
        "ecs:DescribeTasks",
        "ec2:DescribeNetworkInterfaces"
      ],
      "Resource": "*"
    }
  ]
}
```

![github-actions-aws 역할에 인라인 정책 생성](/assets/img/2026-12-09/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-12-09%20%EC%98%A4%ED%9B%84%209.34.34.png)
_GitHub Actions용 역할(github-actions-aws)에 조회 권한 3개를 인라인 정책으로 추가_

정책 이름은 원하는 대로 지으면 된다.

### 4. 완료

이제 준비는 모두 끝났다. GitHub Actions로 AWS에 재배포가 일어날 때마다, 새로 바뀐 IP가 DuckDNS 도메인에 자동으로 매핑된다.

## 주의할 점

DuckDNS에 IP가 갱신되는 경우는 **오직 GitHub Actions를 통한 재배포**뿐이다.
AWS 콘솔에서 서비스를 직접 재기동하거나, 서비스가 죽어서 태스크가 다시 뜬 경우에는 IP가 바뀌어도 매핑이 갱신되지 않는다.
그럴 때는 DuckDNS에 직접 접속해 **current ip**를 새 IP로 수정해야 한다.

# Snip

긴 URL을 6자 코드로 줄이고 클릭 수를 세는 웹 서비스입니다. 컨테이너 3개(Nginx, FastAPI, MySQL)로 나눠 Amazon ECS(Fargate)에 배포했습니다.

![링크 목록과 클릭 수](docs/images/demo-list.png)

## Overview

URL 단축은 화면은 단순하지만 백엔드에서 정해야 할 것이 분명한 주제라서 골랐습니다. 동시에 요청이 와도 코드가 겹치지 않게 하기, 브라우저 캐시 때문에 클릭이 빠지지 않게 하기, 로컬(Docker Compose)과 클라우드(ECS)에서 같은 이미지를 쓰기, 이 세 가지에 직접 답하는 것이 목표였습니다.

| | |
| --- | --- |
| 기간 | 2026.11 |
| 팀 | 개인 (최신 IT 실무 중간고사 대체 과제, 주제: ECS 배포) |
| 결과 | ECS Fargate 배포, pytest 13개, 동시 생성 20건 중복 0 |

| 클릭 통계 | ECS에서 실행 중인 태스크 |
| --- | --- |
| ![통계 대화상자](docs/images/demo-stats.png) | ![ECS 태스크 목록](docs/images/ecs-tasks.png) |

## Features

- **단축**: 긴 URL을 6자 코드로 줄입니다. `http`, `https`가 아닌 주소(`javascript:`, `ftp://`)는 422로 거절합니다.
- **리다이렉트와 클릭 집계**: `/코드`로 들어오면 원래 주소로 보내고 클릭을 셉니다.
- **통계**: 링크별 일별 클릭 수를 빈 날짜까지 채워서 보여줍니다.
- **요청 제한**: Nginx에서 요청 수를 제한하고, 걸리면 429를 돌려줍니다.

## Tech Stack

| 영역 | 사용 기술 |
| --- | --- |
| Backend | Python, FastAPI, PyMySQL (ORM 없이 SQL 직접 작성) |
| DB | MySQL 8.4 |
| Frontend | 정적 HTML·JS, Nginx (화면 제공, API 프록시, 요청 제한) |
| Infra | Docker Compose (로컬), Amazon ECS Fargate (배포) |

## Getting Started

```bash
cp .env.example .env               # DB 비밀번호를 바꿉니다
docker compose up --build -d --wait
```

http://localhost:8080 에서 접속합니다. 백엔드 테스트는 DB 없이 돕니다.

```bash
cd backend
pip install -r requirements-dev.txt
pytest -q                          # 13 passed
```

ECS 배포 절차는 [deploy/README.md](deploy/README.md)에 있습니다.

## Architecture

```mermaid
flowchart LR
  U[브라우저] -->|HTTP 80| F
  subgraph T[ECS Fargate 태스크 1개 · 컨테이너끼리 127.0.0.1]
    F[frontend<br/>Nginx] -->|/api/, /코드 · 8000| B[backend<br/>FastAPI]
    B -->|3306| D[(db<br/>MySQL 8.4)]
  end
```

밖으로 열린 포트는 Nginx의 80번 하나입니다. 백엔드 주소는 환경변수로 넣어서, Compose에서는 `backend`, ECS에서는 `127.0.0.1`을 씁니다. 그래서 같은 이미지를 두 환경에서 그대로 씁니다.

## Design Decisions

**1. 코드 중복은 "조회 후 삽입"이 아니라 DB의 UNIQUE 제약으로 막았습니다.**
먼저 조회하고 없으면 넣는 방식은, 동시 요청 둘이 모두 "없음"을 보고 같은 코드를 넣을 수 있습니다. 조회 없이 바로 넣고, UNIQUE 위반(1062)이 나면 새 코드로 최대 5번 다시 시도합니다. 또 MySQL 기본 콜레이션은 대소문자를 구분하지 않아서 `aB12cd`와 `Ab12CD`가 같은 코드가 되므로, `code` 컬럼을 `ascii_bin`으로 만들었습니다. 5번 연속 충돌하면 생성이 실패하지만, 6자 코드 공간에서는 사실상 일어나지 않습니다.

**2. 클릭을 빠짐없이 세려고 301 대신 302를 씁니다.**
301은 브라우저가 캐시해서 두 번째 클릭부터는 서버에 오지 않습니다. 302와 `Cache-Control: no-store`로 매번 서버를 거치게 했습니다. 대신 매 클릭이 서버와 DB를 한 번씩 거칩니다.

**3. 과제 요구에 맞춰 컨테이너 3개를 한 태스크에 넣었습니다.**
한 태스크 안의 컨테이너는 네트워크를 공유해서 `127.0.0.1`로 통신할 수 있고 구성이 단순합니다. 대가도 분명합니다. DB가 태스크 안에 있어 태스크가 다시 뜨면 데이터가 사라지고, 퍼블릭 IP도 바뀝니다. 실서비스라면 RDS와 ALB로 나눠야 합니다.

## Testing

- pytest 13개: URL 검증, 코드 생성, 통계의 빈 날짜 채우기.
- 배포 후 직접 확인한 것: 동시 생성 20건이 서로 다른 코드 20개, 잘못된 주소 422, 외부에서 80번만 응답하고 8000·3306은 접속 불가, 이미지 크기 frontend 73.7MB·backend 254MB(멀티스테이지 빌드).

## Troubleshooting

첫 ECS 태스크가 컨테이너가 뜨기도 전에 `ResourceInitializationError`로 멈췄습니다. 앱 로그에는 아무것도 없었고, 태스크의 중지 사유에서 원인을 찾았습니다. 태스크 정의에 `awslogs-create-group`을 넣었는데 실행 역할에 `logs:CreateLogGroup` 권한이 없었습니다. 로그 설정을 뺀 개정 2로 다시 띄워 컨테이너 3개가 모두 올라왔고, 그 대신 이 배포에는 CloudWatch 로그가 없습니다. ECS가 Dockerfile의 `HEALTHCHECK`를 읽지 않는다는 것도 이때 알게 되어 태스크 정의에 `healthCheck`를 따로 적었습니다.

## Documentation

- [결정 기록](docs/decisions.md) · [ECS 배포 절차](deploy/README.md)

# 김영원 | Backend Engineer

직접 만드는 서비스와 운영 인프라, 문제를 풀며 내린 판단을 코드와 글로 남깁니다.

> 시스템이 바뀌어도, 사용자가 받아야 할 가치가 이어지는 것을 가장 중요하게 생각합니다.

[Portfolio](https://youngwon.me) · [Blog](https://blog.youngwon.me) · [DevHub](https://devhub.youngwon.me) · [이메일](mailto:yw7148@naver.com)

## 대표 작업

| 서비스 · 작업 | 이런 내용을 볼 수 있어요 | 공개 소스 |
| --- | --- | --- |
| [Portfolio](https://youngwon.me) | 백엔드 개발 경력과 운영 중인 서비스, 대표 기술 글을 소개합니다. | [Next.js 앱](https://github.com/yw7148/youngwon-frontend/tree/main/apps/portfolio) · [Kotlin/Spring API](https://github.com/yw7148/portfolio) |
| [Blog](https://blog.youngwon.me) | 트랜잭션 경계, 멱등성, 데이터 이전에서 내린 설계 결정과 검증 과정을 기록합니다. | [Astro 앱](https://github.com/yw7148/blog.youngwon.me) · [Markdown 원고](https://github.com/yw7148/blog.youngwon.me-content/tree/main/posts) |
| [DevHub](https://devhub.youngwon.me) | 공개 작업 메모에서 변경한 이유와 검증 결과를 읽고 관련 PR이나 글을 볼 수 있습니다. | [React 앱](https://github.com/yw7148/youngwon-frontend/tree/main/apps/devhub) |
| API 계약 및 SDK | Portfolio는 OpenAPI에서 Kotlin 서버 인터페이스를 생성하고, DevHub는 명세와 SDK에서 생성한 코드로 REST 호출 21개를 대조했습니다. | [Portfolio OpenAPI](https://github.com/yw7148/portfolio/blob/main/src/main/openapi/portfolio-api.yaml) · [DevHub SDK 검증](https://github.com/yw7148/youngwon-frontend/pull/58) |
| 배포·운영 인프라 | k3s·Argo CD로 서비스를 배포하고 Terraform으로 OCI 컴퓨팅과 데이터베이스를 관리합니다. | [GitOps 설정](https://github.com/yw7148/server) · [Terraform 코드](https://github.com/yw7148/terraform) |

## 함께 만들고 학습한 프로젝트

- **AI 이력서 관리 서비스:** 항해 AI 해커톤 우승 프로젝트입니다. 이력서 업로드와 분석 기능을 만들었습니다. [백엔드](https://github.com/hanghae-plus-AI/AI-hackathon-3-BE) · [프론트엔드](https://github.com/hanghae-plus-AI/AI-hackathon-3-FE)
- **콘서트 예약 시스템(교육 프로젝트)** · 동시성 제어, Redis 대기열, DB 인덱싱과 부하 테스트를 실습했습니다. [저장소](https://github.com/YoungWonBackendStudy/HHPlus-Concert-Reservation) · [부하 테스트 기록](https://github.com/YoungWonBackendStudy/HHPlus-Concert-Reservation/blob/main/document/load-test.md)

## 글로 남기는 고민

문제의 완료 기준, 선택한 설계의 이유, 검증한 결과와 남은 한계를 글로 기록합니다.

- [트랜잭션을 나눴더니 이벤트는 데이터를 잃었다.](https://blog.youngwon.me/posts/transaction-boundaries-and-events/) · 트랜잭션 경계가 바뀌면 이벤트는 어떤 데이터를 볼 수 있을까?
- [멱등성만으로는 학습 기록을 지킬 수 없다](https://blog.youngwon.me/posts/api-idempotency-boundaries/) · 중복 요청과 새로운 학습 시도를 어떻게 구분할까?
- [실시간 랭킹은 정말 실시간이어야 할까](https://blog.youngwon.me/posts/realtime-ranking-with-snapshot/) · 정확성, 조회 비용, 사용자가 보는 일관성 사이에서 무엇을 선택할까?

## 간단한 이력

- **Socra AI (Riiid)** · Backend Engineer · 2025.01–현재
- **CJ제일제당** · IT개발 연구원 · 2022.01–2025.01

<details>
<summary>English</summary>

I'm Youngwon Kim, a backend engineer. This GitHub brings together the services I build, the infrastructure I operate, and the engineering decisions I document.

Portfolio introduces my backend work. Blog covers backend design and operations, and DevHub collects notes on what changed, why, and how I verified it. The project table links to each site and its public source code.

I care most about preserving the value users receive, even when the systems behind it change.

[Portfolio](https://youngwon.me) · [Blog (Korean)](https://blog.youngwon.me) · [DevHub](https://devhub.youngwon.me) · [Email](mailto:yw7148@naver.com)

</details>

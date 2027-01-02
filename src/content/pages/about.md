---
title: About
description: 백엔드·클라우드·AI 에이전트 엔지니어 남동진의 기술 블로그입니다.
---

안녕하세요. 백엔드 개발, 클라우드, AI 에이전트 엔지니어링을 다루는 **남동진**(Dongjin Nam)입니다.

이 블로그는 "어떻게 만들었다"보다 **왜 설계를 바꿨고, 어떤 실측 근거로 검증했는지**를 남기는 엔지니어링 로그로 운영합니다.

## 경력 요약

- **빌링 시스템 개발** (`2022.10 ~`)
  - 비용 조회 API, 정산 배치, 관리자 화면 개발 및 Kubernetes 운영
  - 대용량 비용 조회 성능 개선, MySQL→MongoDB 전환 정합성 검증, 시간 마감·빌링그룹별 청구 및 수납 상태 통합 설계
  - Reactor/R2DBC 안정성 개선, 결제 트랜잭션 교착 검증 및 배포 전 SQL 스키마 리뷰 프로세스 정착
- **물류·내비게이션 서비스 및 개발 플랫폼** (`2018.07 ~ 2022.09`)
  - 물류 중개 플랫폼 MSA 주문 서비스 개발 및 성능 개선
  - 내비게이션 빅데이터 분석 서비스(HBase · Phoenix · PySpark · Oozie) 및 검색 품질 개선 파이프라인 개발
  - 사내 DevOps 플랫폼(Keycloak SSO · Ansible) 구축 및 Java/Python 공통보안모듈 개발

## 주요 기술 스택

- **Current Stack**: Java 25, Spring Boot 4 (WebFlux · Batch · JPA · Security), Vue 3
- **Backend**: Java (8 · 11 · 17 · 25), Spring Boot / MVC / WebFlux / JPA / Batch / Security, Python 3 (PySpark · Django · Flask), SQL
- **Data & Infra**: MySQL, MongoDB, PostgreSQL, Elasticsearch, Kafka (애플리케이션 Pub/Sub 연동), Apache HBase / Phoenix / PySpark / Oozie, Kubernetes, OpenShift, Docker, Ansible, Apache Keycloak (SSO)
- **Frontend & DevOps**: Vue 3, React, Nginx, GitHub Actions, Jenkins, GitLab, Nexus, Kong
- **스터디 · 검토**: ClickHouse, Apache Flink, Redis (로컬 실험 후 미채택), Kotlin (학습)

## 주요 프로젝트

- **[dev-team-skills](https://github.com/DongJinNam/dev-team-skills)** — Claude Code, Codex, Antigravity, Cursor에서 기획부터 구현과 독립 보안 검토까지 여섯 역할로 나눠 진행하는 스킬 모음
- **[encar-collector](https://github.com/DongJinNam/encar-collector)** — 중고차 매물 API와 보험이력을 결합·정제해 1인 신조 조건 차량을 추출하고 pandas·Excel 리포트로 분석하는 Python 데이터 수집 파이프라인

[GitHub 프로필](https://github.com/DongJinNam)에서 다른 공개 프로젝트와 분야별 학습 기록을 볼 수 있습니다.

## Open Source Contributions (Merged)

- **[bucket4j/bucket4j#648](https://github.com/bucket4j/bucket4j/pull/648)** — 스케줄링 Future 취소 시 예약된 태스크도 함께 취소되도록 수정
- **[openrewrite/rewrite-spring#1298](https://github.com/openrewrite/rewrite-spring/pull/1298)** — 조건 없는 하위 레시피를 `doAfterVisit`에서 `getRecipeList()`로 이동
- **[openrewrite/rewrite-spring#1297](https://github.com/openrewrite/rewrite-spring/pull/1297)** — 매처 상수 네이밍(`UPPER_SNAKE`) 및 FQN 정리
- **[openrewrite/rewrite-spring#1296](https://github.com/openrewrite/rewrite-spring/pull/1296)** — 불필요한 `//noinspection` 주석 제거
- **[openrewrite/rewrite-spring#1294](https://github.com/openrewrite/rewrite-spring/pull/1294)** — 람다 블록을 단일 표현식으로 단순화

## Contact

- GitHub: [github.com/DongJinNam](https://github.com/DongJinNam)
- LinkedIn: [linkedin.com/in/dongjin-nam-046535115](https://www.linkedin.com/in/dongjin-nam-046535115)
- Email: [ehdwls6856@gmail.com](mailto:ehdwls6856@gmail.com)

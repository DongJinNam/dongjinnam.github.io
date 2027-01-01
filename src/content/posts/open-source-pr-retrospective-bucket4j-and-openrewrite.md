---
title: "Bucket4j와 OpenRewrite PR에서 배운 변경 범위 설명법"
author: Dongjin Nam
pubDatetime: 2027-01-01T10:11:00+09:00
featured: false
draft: false
tags:
  - open-source
  - java
  - spring
  - code-review
description: "스케줄 작업 취소와 Spring 레시피 정리 PR에서 동작의 경계, 변경 범위, 테스트 한계를 설명한 방법을 돌아봅니다."
---

Bucket4j의 지연 작업 취소와 OpenRewrite의 Spring 레시피 정리는 다른 종류의 작업이었다. Bucket4j에서는 호출자가 기다리기를 취소했을 때 예약된 작업이 어떻게 끝나는지 다뤘다. OpenRewrite에서는 작은 정리 작업을 나눠 제출하며 기존 변환 결과와 적용 조건을 살폈다. 이 글은 병합된 공개 PR의 설명, 변경 사항, 리뷰 기록을 바탕으로 썼다.

## Bucket4j에서 취소가 닿는 지점

호출자가 스케줄링 API의 future를 취소해도 지연 완료 작업은 예약된 시각까지 남아 있었다. 반환한 future의 취소를 스케줄러 작업과 연결하고, 비동기 분산 경로에서는 원격 예약 응답을 받기 전에 취소했다면 지연 작업을 만들지 않도록 했다. 이미 예약한 토큰의 소모와 리스너 동작은 기존 계약을 따랐다. [Bucket4j PR #648](https://github.com/bucket4j/bucket4j/pull/648)

```text
예약 응답 전에 취소 → 지연 작업을 만들지 않음
지연 작업을 등록한 뒤 취소 → 등록한 작업에 취소 전달
```

테스트에서는 예약 응답과 취소가 엇갈리거나, 스케줄러 등록 중 취소되거나, 스케줄러가 등록을 거절하는 경로를 다뤘다. 공개 회고 기준 로컬에서는 JDK 21로 코어 빌드를 검증했고 신규 사례 48개를 포함해 테스트 1,060개가 통과했다. 외부 백엔드 통합 테스트와 JDK 17 런타임은 당시 로컬 검증 범위에 포함되지 않았다. 유지보수자는 병합 후 로컬 경로에선 아직 future가 외부에 보이지 않아 선행 취소를 확인할 필요가 없다는 점을 후속 변경에 남겼다. 공개 PR에서 확인한 출시 버전은 8.23.0이다. [Bucket4j PR #648의 테스트와 후속 변경](https://github.com/bucket4j/bucket4j/pull/648)

## OpenRewrite에서 기계적 정리의 범위

OpenRewrite의 Spring 변경은 각각의 목적과 검토 조건을 추적할 수 있도록 나눴다. 아래는 공개 회고 기준으로 확인한 병합 이력이다.

| 변경 | PR에 남긴 적용 범위 | 공개 기록 |
| --- | --- | --- |
| 람다 본문 단순화 | 단일 문장 블록만 표현식으로 바꾸고, 오버로드가 있는 호출에서는 타입 추론과 대상 선택을 검토했다. | [PR #1294](https://github.com/openrewrite/rewrite-spring/pull/1294) |
| IDE 검사 억제 주석 제거 | 요청받은 프로덕션 소스의 독립 주석만 제거하고, 이미 없어진 항목과 범위 밖 테스트는 목록에 설명했다. | [PR #1296](https://github.com/openrewrite/rewrite-spring/pull/1296) |
| 매처와 타입 이름의 상수화 | 반복 생성되던 상태 없는 매처를 공유하되, 생성자 인자에 따라 패턴이 달라지는 매처는 인스턴스에 남겼다. | [PR #1297](https://github.com/openrewrite/rewrite-spring/pull/1297) |
| 하위 레시피 구성 명시 | 항상 실행하는 하위 레시피를 `getRecipeList()`로 옮겼다. 상위 변환이 중단될 때 함께 멈춰야 하는 변환은 기존 위치에 뒀다. | [PR #1298](https://github.com/openrewrite/rewrite-spring/pull/1298) |

람다 PR에는 당시 자동 레시피가 오버로드된 호출 아래의 일부 변경을 건너뛴다는 점을 적었다. 자동 적용 결과에 안 나온 변경도 해당 호출의 대상 타입과 인자를 검토할 수 있게 남겼다. 리뷰에서 유지보수자는 중첩된 경우도 자동화할 수 있도록 레시피 자체를 후속 조정하겠다고 답했다. [OpenRewrite PR #1294의 리뷰](https://github.com/openrewrite/rewrite-spring/pull/1294)

하위 레시피를 등록하는 위치가 바뀌면 상위 방문자가 중단된 파일에도 하위 레시피가 실행될 수 있다. 조건에 따라 함께 멈춰야 하는 변환까지 옮기면 일부 이름이나 타입만 바뀔 수 있었다. 반대로 의도적으로 분리한 테스트 확장 정리에서는, 상위 레시피 조건으로 제외됐던 파일도 하위 레시피 자체의 조건을 만족하면 처리할 수 있다고 PR에 명시했다. [OpenRewrite PR #1298의 적용 조건](https://github.com/openrewrite/rewrite-spring/pull/1298)

OpenRewrite PR 본문에는 `javac`로 구문을 확인했고 준비 환경에서는 Gradle 전체 빌드를 실행하지 못했다고 기록했다. 구문 검사만으로 타입 해석과 레시피 결과까지 확인할 수는 없다. 공개 PR을 쓸 때 검토자가 재확인할 수 있도록 실행한 검증과 남은 검증을 명시하는 이유다.

이 작업 뒤에는 PR에서 무엇을 바꿨는지와 함께 변경이 시작되는 조건과 의도적으로 손대지 않은 경우를 적는다. Bucket4j에서는 future가 호출자에게 노출되는 시점이, OpenRewrite에서는 상위 레시피가 중단되는 조건이 그 경계를 결정했다.

---
layout: post
title: 새 프로젝트의 첫 커밋에는 무엇이 있어야 할까
topic: Backend
date: 2026-12-24 18:00:00 +0900
---
주문 서비스를 만든다고 치자. 첫 커밋에 주문 테이블부터 있어야 할까?

[Spring Boot 멀티모듈 템플릿](https://github.com/raw-anvil/spring-boot-multi-module-harness)에서는 주문 API도 테이블도 비워 뒀다. 대신 첫 기능을 어디에 넣고, 어떤 명령으로 확인할지를 미리 정했다.

## 네 군데에 흩어지는 하나의 기능

주문 조회 하나에도 HTTP 요청을 받는 코드, 조회 순서를 정하는 코드, 주문 자체의 규칙, 데이터베이스에서 값을 읽는 코드가 있다. 각각 API, application, domain, storage-db 모듈이 맡는다. 네 곳 모두 같은 업무 패키지 이름을 쓰면 기능을 찾을 때는 그 이름 하나로 검색할 수 있다.

## 복사한 뒤 바꿀 것들

템플릿으로 저장소를 만들고 복제한 다음, JDK 25와 Git이 있는 환경에서 한 번 실행한다.

```sh
./gradlew initProject \\
  -PprojectName=order-service \\
  -PbasePackage=com.example.orders
```

모듈과 패키지, 테스트, 빌드 규칙, 실행 JAR 이름이 함께 바뀐다. 자동 커밋은 하지 않는다. 여기서 먼저 볼 것은 `git diff`다. 프로젝트 이름을 바꾼 변경과 주문 기능을 만든 변경을 따로 읽을 수 있는 마지막 순간이니까.

Docker를 준비하고 `./gradlew check`, `./gradlew verifyApp`, `./gradlew regressionTest`를 실행한다. 빈 프로젝트가 통과하는 걸 먼저 확인해 두면, 첫 기능을 넣은 뒤 실패했을 때 비교할 기준이 생긴다.

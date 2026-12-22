# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 프로젝트 개요

TIL(Today I Learned) 저장소. 자바 웹 서버 개발 관련 지식을 Markdown으로 정리한 개인 학습 노트 모음이다.
빌드/테스트/실행할 코드는 없으며, 모든 콘텐츠는 `.md` 파일이다.

## 디렉터리 구조

최상위 디렉터리는 주제(토픽) 단위로 나뉜다.

- `java/` — Java 일반, `java/jvm/<강의명>/` 아래에 JVM 강의 노트를 `N. 제목.md` 형식으로 번호를 붙여 정리
- `spring/`, `servlet/`, `jdbc/`, `junit/`, `gradle/`, `rxJava/` — Java 생태계 기술
- `mysql/` — MySQL/DB 관련
- `microservices/` — 도서 정리, `N. 챕터명.md` 형식
- `oop/`, `oauth/`, `infrastructure/`, `data/hive/` — 기타 주제
- `tech-interview/` — 기술 면접 대비 정리 (`tech-interview/rdbms/` 처럼 하위 주제로 세분화)
- `sql-test/` — 프로그래머스 SQL 문제 풀이 정리, 문제 유형별 하위 폴더(`SELECT/`, `SUM-MAX-MIN/` 등)에 문제당 파일 하나

새 노트는 가장 알맞은 기존 디렉터리에 추가하고, 맞는 곳이 없을 때만 새 토픽 디렉터리를 만든다.

## 작성 규칙

- 본문은 **한국어**로 작성하고, 기술 용어는 영문을 그대로 쓰거나 병기한다. 예: `# 격리 수준 (Isolation Level)`
- 파일명은 주로 영문 kebab-case(`completable-future.md`, `isolation_level.md`)를 쓰지만, 기존 디렉터리의 관례(번호 붙은 강의/챕터 노트, 한글 파일명 등)를 따른다.
- 문서는 `# 제목` 하나로 시작하고 `##`, `###`, `####`로 계층을 나눈다.
- 설명은 짧은 bullet(`-`) 위주의 개조식 문장으로 쓴다. (`~한다.`, `~이다.` 체)
- 코드는 언어를 명시한 fenced code block(```` ```java ````, ```` ```sql ````)으로 작성하고, 인라인 식별자는 백틱으로 감싼다.
- `tech-interview/` 노트는 `## 핵심 개념 정리` → `## 예상 질문` 처럼 면접 대비 구조를 따른다.

### `sql-test/` 노트

- 프로그래머스의 문제 분류별로 폴더를 나눈다. 폴더명은 분류 이름에서 쉼표와 공백을 `-`로 바꾼다. 예: `SELECT/`, `SUM-MAX-MIN/`, `GROUP-BY/`, `IS-NULL/`, `JOIN/`, `String-Date/`
- 파일명은 분류를 빼고 `문제-요약.md` 형식으로 쓴다. 예: `SELECT/강원도-생산공장-조회.md`
- 같은 폴더의 노트는 `[제목](파일명.md)`, 다른 폴더의 노트는 `[제목](../폴더/파일명.md)`로 링크한다.
- 제목은 `# SQL 노트: 문제 제목 (핵심 문법)`으로 쓰고, 바로 아래에 문제 링크를 적는다.
- `문제 요약` → `정답` → `자주 틀리는 포인트` → `방법 비교` → `핵심 문법` → `Oracle이라면` 순서로 구성한다. 풀이가 하나면 `방법 비교`는 생략한다.
- 풀이는 MySQL 기준으로 작성한다.
- 정답에는 코테나 실무에서 실제로 쓸 만한 풀이만 싣는다. 보통 1~3개이며 개수를 맞추려고 채우지 않는다. 그 밖의 방법은 알아둘 가치가 있을 때만 한 줄로 언급한다.
- 커밋 메시지는 `[sql-test] 문제 제목 문제 풀이 정리`로 쓴다.

## 커밋 메시지

`[토픽] 내용` 형식을 사용한다. 토픽은 디렉터리명 또는 세부 주제다.

```
[mysql] isolation level
[jvm] Garbage Collection 내용 정리
[data/hive] HiveQL 내용 추가
```

오타 수정 등 단순 변경은 `[mysql] fix typo in group_concat` 처럼 쓴다. 메인 브랜치는 `master`.

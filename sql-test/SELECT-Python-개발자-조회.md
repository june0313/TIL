# SQL 노트: Python 개발자 찾기 (여러 컬럼에서 같은 값 찾기)
https://school.programmers.co.kr/learn/courses/30/lessons/276013

## 문제 요약

DEVELOPER_INFOS 테이블에서 Python 스킬을 가진 개발자의 ID, 이메일, 이름, 성을 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | UNIQUE | NULL 허용 | 설명 |
| --- | --- | --- | --- | --- |
| ID | VARCHAR(N) | O | X | 개발자 ID |
| FIRST_NAME | VARCHAR(N) | X | O | 이름 |
| LAST_NAME | VARCHAR(N) | X | O | 성 |
| EMAIL | VARCHAR(N) | O | X | 이메일 |
| SKILL_1 | VARCHAR(N) | X | O | 첫 번째 스킬 |
| SKILL_2 | VARCHAR(N) | X | O | 두 번째 스킬 |
| SKILL_3 | VARCHAR(N) | X | O | 세 번째 스킬 |

풀이에 필요한 두 가지 조건은 다음과 같다.

1. `SKILL_1`, `SKILL_2`, `SKILL_3` 중 하나라도 `'Python'`
2. `ORDER BY ID ASC`

예시 데이터의 기대 결과는 다음과 같다.

| ID | EMAIL | FIRST_NAME | LAST_NAME |
| --- | --- | --- | --- |
| D162 | cade_cunningham@grepp.co | Cade | Cunningham |
| D165 | jerami_edwards@grepp.co | Jerami | Edwards |

## 정답 2가지 (쉬운 순서)

두 가지는 의미가 같다.

### 1) OR — 가장 직관적

```sql
SELECT ID, EMAIL, FIRST_NAME, LAST_NAME
FROM DEVELOPER_INFOS
WHERE SKILL_1 = 'Python'
   OR SKILL_2 = 'Python'
   OR SKILL_3 = 'Python'
ORDER BY ID ASC;
```

다른 `AND` 조건이 추가되면 `OR` 전체를 괄호로 묶는다.

### 2) 값 IN (컬럼들) — 짧게 쓰기

```sql
SELECT ID, EMAIL, FIRST_NAME, LAST_NAME
FROM DEVELOPER_INFOS
WHERE 'Python' IN (SKILL_1, SKILL_2, SKILL_3)
ORDER BY ID ASC;
```

`IN`의 왼쪽에 값, 오른쪽에 컬럼 목록을 쓴다. 찾는 값을 한 번만 쓰므로 오타 위험이 적고 괄호도 필요 없다.

### 자주 틀리는 포인트

- 출력 순서는 `ID, EMAIL, FIRST_NAME, LAST_NAME`이다. 테이블의 컬럼 순서와 다르다.
- `SKILL_1 OR SKILL_2 OR SKILL_3 = 'Python'`은 틀린 조건이다. 비교가 `SKILL_3`에만 적용되므로 컬럼마다 `= 'Python'`을 쓴다.
- `CONCAT(SKILL_1, SKILL_2, SKILL_3) LIKE '%Python%'`은 스킬이 하나라도 NULL이면 결과가 NULL이 되어 조회되지 않는다.

## 두 가지 방법 비교

| 방법 | 코테 속도 | 컬럼이 늘어날 때 | 한 줄 평 |
| --- | --- | --- | --- |
| OR | 보통 | 조건 반복 | 누구나 바로 이해함 |
| 값 IN (컬럼들) | 가장 빠름 | 목록에 추가 | 간결해서 추천 |

## 핵심 문법 정리

### IN의 두 가지 사용법

| 상황 | 표현 |
| --- | --- |
| 한 컬럼이 여러 값 중 하나 | `MCDP_CD IN ('CS', 'GS')` |
| 여러 컬럼 중 하나가 특정 값 | `'Python' IN (SKILL_1, SKILL_2, SKILL_3)` |

### NULL이 섞여 있을 때

- `IN`은 목록에 NULL이 있어도 일치하는 값이 있으면 참이다. 이 문제에서는 NULL을 따로 처리할 필요가 없다.
- "Python 스킬이 **없는** 개발자"를 `'Python' NOT IN (SKILL_1, SKILL_2, SKILL_3)`으로 찾으면, 스킬이 하나라도 NULL인 개발자가 모두 빠진다. 이때는 NULL을 빈 문자열로 바꿔서 비교한다.

```sql
WHERE 'Python' NOT IN (IFNULL(SKILL_1, ''), IFNULL(SKILL_2, ''), IFNULL(SKILL_3, ''))
```

### 테이블 설계 관점

`SKILL_1`, `SKILL_2`, `SKILL_3`처럼 같은 종류의 값을 여러 컬럼에 나눠 담으면, 스킬이 4개인 개발자를 저장할 수 없고 조건도 컬럼 수만큼 반복해야 한다. 실무에서는 (개발자 ID, 스킬)을 한 행씩 저장하는 별도 테이블로 분리하는 편이 좋다.

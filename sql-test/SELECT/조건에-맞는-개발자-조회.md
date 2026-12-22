# SQL 노트: 조건에 맞는 개발자 찾기 (비트 연산 & + DISTINCT)
https://school.programmers.co.kr/learn/courses/30/lessons/276034

## 문제 요약

Python이나 C# 스킬을 가진 개발자의 ID, 이메일, 이름, 성을 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

### SKILLCODES (스킬 코드)

| 컬럼 | 타입 | UNIQUE | NULL 허용 | 설명 |
| --- | --- | --- | --- | --- |
| NAME | VARCHAR(N) | O | X | 스킬 이름 |
| CATEGORY | VARCHAR(N) | X | X | 스킬 범주 |
| CODE | INTEGER | O | X | 스킬 코드 (2의 거듭제곱) |

### DEVELOPERS (개발자)

| 컬럼 | 타입 | UNIQUE | NULL 허용 | 설명 |
| --- | --- | --- | --- | --- |
| ID | VARCHAR(N) | O | X | 개발자 ID |
| FIRST_NAME | VARCHAR(N) | X | O | 이름 |
| LAST_NAME | VARCHAR(N) | X | O | 성 |
| EMAIL | VARCHAR(N) | O | X | 이메일 |
| SKILL_CODE | INTEGER | X | X | 가진 스킬의 CODE를 모두 더한 값 |

스킬 코드가 2의 거듭제곱이라 이진수의 각 자리가 스킬 하나를 뜻한다. 예를 들어 `SKILL_CODE`가 400이면 256 + 128 + 16이므로 Python, Java, JavaScript를 가진 개발자다.

예시 데이터의 기대 결과는 다음과 같다. Python은 256, C#은 1024다.

| ID | EMAIL | FIRST_NAME | LAST_NAME |
| --- | --- | --- | --- |
| D162 | cade_cunningham@grepp.co | Cade | Cunningham |
| D164 | kelly_grant@grepp.co | Kelly | Grant |
| D165 | jerami_edwards@grepp.co | Jerami | Edwards |

## 정답 2가지

### 1) JOIN + DISTINCT — 비트 연산으로 조인

```sql
SELECT DISTINCT D.ID, D.EMAIL, D.FIRST_NAME, D.LAST_NAME
FROM DEVELOPERS D
JOIN SKILLCODES S ON D.SKILL_CODE & S.CODE = S.CODE
WHERE S.NAME IN ('Python', 'C#')
ORDER BY D.ID ASC;
```

개발자 한 명이 일치하는 스킬 수만큼 여러 행으로 늘어나므로 `DISTINCT`로 합친다.

### 2) 서브쿼리 — 찾을 스킬을 하나의 값으로 합치기

```sql
SELECT ID, EMAIL, FIRST_NAME, LAST_NAME
FROM DEVELOPERS
WHERE SKILL_CODE & (
    SELECT SUM(CODE)
    FROM SKILLCODES
    WHERE NAME IN ('Python', 'C#')
) > 0
ORDER BY ID ASC;
```

256 + 1024 = 1280과 한 번에 비교한다. 겹치는 자리가 하나라도 있으면 0보다 크다. 조인하지 않으므로 중복이 생기지 않는다.

### 자주 틀리는 포인트

- 1번에서 `DISTINCT`를 빼면 Python과 C#을 **둘 다** 가진 개발자가 두 번 나온다. 예시에는 이런 개발자가 없어서 알아채기 어렵다.
- `DISTINCT(D.ID), D.EMAIL`처럼 괄호를 써도 `D.ID`만 중복 제거되지 않는다. `DISTINCT`는 함수가 아니라 `SELECT`한 **모든 컬럼의 조합**에 적용된다. 오해하지 않도록 괄호 없이 쓴다.
- `SKILL_CODE = 256`으로 비교하면 Python **하나만** 가진 개발자만 나온다.
- 코드값 256, 1024를 직접 쓰기보다 `SKILLCODES`에서 이름으로 찾는다.

## 두 가지 방법 비교

| 방법 | 중복 행 | 스킬 정보 출력 | 한 줄 평 |
| --- | --- | --- | --- |
| JOIN + DISTINCT | `DISTINCT`로 제거해야 함 | 가능 | 스킬 이름도 함께 필요할 때 |
| 서브쿼리 SUM | 생기지 않음 | 불가 | 개발자 정보만 필요할 때 간결함 |

## 핵심 문법: 비트 연산 &

`&`는 양쪽 모두 1인 자리만 1로 남긴다.

| 식 | 이진수 | 결과 | 의미 |
| --- | --- | --- | --- |
| `400 & 256` | 110010000 & 100000000 | 256 | Python 있음 |
| `400 & 1024` | 00110010000 & 10000000000 | 0 | C# 없음 |

| 찾는 조건 | 표현 |
| --- | --- |
| A를 가짐 | `값 & A = A` 또는 `값 & A > 0` |
| A나 B를 가짐 | `값 & (A + B) > 0` |
| A와 B를 **모두** 가짐 | `값 & (A + B) = (A + B)` |
| A를 가지지 않음 | `값 & A = 0` |

- A가 2의 거듭제곱 하나면 `= A`와 `> 0`의 결과가 같다. 여러 코드를 합친 값이면 의미가 달라진다.
- MySQL에서는 `&`가 `=`, `>`보다 먼저 계산되므로 괄호가 없어도 된다. 헷갈리면 `(값 & A) = A`처럼 묶는다.
- `BIN(400)`은 이진수 문자열 `110010000`을 반환한다. 값을 눈으로 확인할 때 쓴다.

비트 연산 조건은 `SKILL_CODE`의 일반 인덱스로 범위를 좁힐 수 없다. 실무에서 스킬로 자주 검색한다면 (개발자 ID, 스킬 코드)를 한 행씩 저장하는 별도 테이블이 유리하다.

# SQL 노트: 흉부외과 또는 일반외과 의사 목록 출력하기 (IN + DATE_FORMAT)
https://school.programmers.co.kr/learn/courses/30/lessons/132203

## 문제 요약

DOCTOR 테이블에서 진료과가 흉부외과(CS)이거나 일반외과(GS)인 의사의 이름, 의사ID, 진료과코드, 고용일자를 출력한다. 고용일자 내림차순으로 정렬하고, 고용일자가 같으면 이름 오름차순으로 정렬한다. 고용일자는 `YYYY-MM-DD` 형식(예: `2020-03-01`)이어야 한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| DR_NAME | VARCHAR(20) | X | 의사 이름 |
| DR_ID | VARCHAR(10) | X | 의사ID |
| LCNS_NO | VARCHAR(30) | X | 면허번호 |
| HIRE_YMD | DATE | X | 고용일자 |
| MCDP_CD | VARCHAR(6) | O | 진료과코드 |
| TLNO | VARCHAR(50) | O | 전화번호 |

풀이에 필요한 세 가지 조건은 다음과 같다.

1. `MCDP_CD`가 `'CS'` 또는 `'GS'`
2. 출력 포맷은 `DATE_FORMAT(HIRE_YMD, '%Y-%m-%d')`
3. `ORDER BY HIRE_YMD DESC, DR_NAME ASC`

예시 데이터의 기대 결과는 다음과 같다.

| DR_NAME | DR_ID | MCDP_CD | HIRE_YMD |
| --- | --- | --- | --- |
| 니모 | DR20200012 | CS | 2020-03-01 |
| 뽀로로 | DR20170123 | GS | 2017-03-01 |
| 벨 | DR20100039 | GS | 2010-07-01 |
| 자스민 | DR20100032 | GS | 2010-03-01 |
| 패티 | DR20090001 | CS | 2009-07-01 |
| 루피 | DR20090029 | CS | 2009-03-01 |

## 정답 4가지 (쉬운 순서)

네 가지 모두 같은 결과를 낸다. 차이는 "CS 또는 GS" 조건을 거는 방법뿐이다.

### 1) IN — 가장 직관적, 실무 권장

```sql
SELECT DR_NAME, DR_ID, MCDP_CD,
       DATE_FORMAT(HIRE_YMD, '%Y-%m-%d') AS HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD IN ('CS', 'GS')
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```

같은 컬럼을 여러 값과 비교할 때 쓴다. 짧고, 값이 늘어나도 목록에 추가만 하면 된다.

### 2) OR — 조건을 풀어서 쓰기

```sql
SELECT DR_NAME, DR_ID, MCDP_CD,
       DATE_FORMAT(HIRE_YMD, '%Y-%m-%d') AS HIRE_YMD
FROM DOCTOR
WHERE (MCDP_CD = 'CS' OR MCDP_CD = 'GS')
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```

`IN`과 의미가 같다. 이 문제에서는 괄호가 없어도 되지만, `AND` 조건이 추가되면 괄호가 필수이므로 습관적으로 묶는다.

### 3) UNION ALL — 쿼리를 나눠서 합치기

```sql
SELECT DR_NAME, DR_ID, MCDP_CD,
       DATE_FORMAT(HIRE_YMD, '%Y-%m-%d') AS HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD = 'CS'
UNION ALL
SELECT DR_NAME, DR_ID, MCDP_CD,
       DATE_FORMAT(HIRE_YMD, '%Y-%m-%d') AS HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD = 'GS'
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```

마지막 `ORDER BY`는 합친 결과 전체에 적용된다. 두 조건이 겹치지 않으므로 중복 제거를 하는 `UNION` 대신 `UNION ALL`을 쓴다. 이 문제에는 과하지만, 서로 다른 컬럼을 `OR`로 묶어 인덱스를 타기 어려울 때 쓰는 방법이다.

### 4) REGEXP — 정규식으로 비교

```sql
SELECT DR_NAME, DR_ID, MCDP_CD,
       DATE_FORMAT(HIRE_YMD, '%Y-%m-%d') AS HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD REGEXP '^(CS|GS)$'
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```

`^`와 `$`로 전체 일치를 강제한다. 정확한 값을 비교할 때는 `IN`이 낫고, 정규식은 패턴이 필요할 때만 쓴다.

### 자주 틀리는 포인트

- `MCDP_CD = 'CS' OR 'GS'`는 틀린 조건이다. `(MCDP_CD = 'CS') OR ('GS')`로 해석되고 MySQL에서 문자열 `'GS'`는 숫자 0(거짓)으로 변환되므로, 에러 없이 CS만 조회된다.
- `MCDP_CD = 'CS' AND MCDP_CD = 'GS'`는 항상 0건이다. "흉부외과와 일반외과 의사"라는 표현이라도 한 행의 값은 하나이므로 `OR`다.
- `AND`는 `OR`보다 먼저 계산된다. `A OR B AND C`는 `A OR (B AND C)`이므로 섞어 쓸 때는 괄호로 묶는다.
- `LIKE '%S'`로 줄여 쓰면 안 된다. 예시 데이터의 `OS`까지 조회된다.
- `DATE_FORMAT`을 빼면 환경에 따라 `2020-03-01 00:00:00`처럼 나와 오답이 될 수 있다.

## 네 가지 방법 비교

| 방법 | 코테 속도 | 인덱스 사용 | 값이 늘어날 때 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| IN | 가장 빠름 | O | 목록에 추가 | 코테·실무 기본값 |
| OR | 빠름 | O | 조건 반복 | 괄호 누락 주의 |
| UNION ALL | 느림 | O | 쿼리 반복 | 서로 다른 컬럼의 OR에 유용 |
| REGEXP | 보통 | X | 패턴에 추가 | 패턴 매칭이 필요할 때만 |

코테와 실무 모두 1번이 가장 무난하다. 인덱스 사용은 `MCDP_CD`에 인덱스가 있을 때를 가정한 것이고, 조회 비율이 높으면 옵티마이저가 풀 스캔을 선택할 수도 있다.

## 핵심 문법: IN과 NULL

| 표현 | 의미 | NULL인 행 |
| --- | --- | --- |
| `IN ('CS', 'GS')` | 둘 중 하나와 같음 | 제외 |
| `NOT IN ('CS', 'GS')` | 둘 다 아님 | 제외 |
| `NOT IN ('CS', NULL)` | 항상 0건 | 제외 |

- `MCDP_CD`는 NULL을 허용하므로 `NOT IN ('CS', 'GS')`로 조회하면 진료과가 없는 의사가 빠진다. 포함하려면 `OR MCDP_CD IS NULL`을 추가한다.
- `NOT IN` 목록에 NULL이 있으면 `MCDP_CD <> NULL` 비교가 포함되어 조건이 절대 참이 되지 않는다. `NOT IN (서브쿼리)`에서 특히 주의하고, `NOT EXISTS`를 대안으로 쓴다.

### Oracle이라면

`DATE_FORMAT` 대신 `TO_CHAR(HIRE_YMD, 'YYYY-MM-DD')`를 쓴다. `IN`, `OR`, `UNION ALL`은 그대로 쓸 수 있고, 정규식은 `REGEXP_LIKE(MCDP_CD, '^(CS|GS)$')`로 쓴다.

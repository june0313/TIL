# SQL 노트: 12세 이하인 여자 환자 목록 출력하기 (NULL 치환 + 다중 정렬)
https://school.programmers.co.kr/learn/courses/30/lessons/132201

## 문제 요약

PATIENT 테이블에서 12세 이하인 여자 환자의 이름, 환자번호, 성별코드, 나이, 전화번호를 출력한다. 전화번호가 없으면 `'NONE'`으로 출력한다. 나이 내림차순으로 정렬하고, 나이가 같으면 환자 이름 오름차순으로 정렬한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| PT_NO | VARCHAR(10) | X | 환자번호 |
| PT_NAME | VARCHAR(20) | X | 환자 이름 |
| GEND_CD | VARCHAR(1) | X | 성별코드 (`W`: 여자, `M`: 남자) |
| AGE | INTEGER | X | 나이 |
| TLNO | VARCHAR(50) | O | 전화번호 |

풀이에 필요한 네 가지 조건은 다음과 같다.

1. `AGE <= 12` (이하이므로 12세 포함)
2. `GEND_CD = 'W'`
3. `TLNO`가 NULL이면 `'NONE'`으로 치환
4. `ORDER BY AGE DESC, PT_NAME ASC`

예시 데이터의 기대 결과는 다음과 같다.

| PT_NAME | PT_NO | GEND_CD | AGE | TLNO |
| --- | --- | --- | --- | --- |
| 한나 | PT22000009 | W | 12 | 01032323117 |
| 안나 | PT22000018 | W | 11 | NONE |
| 바라 | PT22000019 | W | 10 | 01079068799 |
| 뽀뽀 | PT22000006 | W | 8 | NONE |

## 정답 4가지 (쉬운 순서)

네 가지 모두 같은 결과를 낸다. 차이는 NULL을 치환하는 방법뿐이고, `WHERE`와 `ORDER BY`는 똑같다.

### 1) IFNULL() — 가장 직관적

```sql
SELECT PT_NAME, PT_NO, GEND_CD, AGE,
       IFNULL(TLNO, 'NONE') AS TLNO
FROM PATIENT
WHERE AGE <= 12
  AND GEND_CD = 'W'
ORDER BY AGE DESC, PT_NAME ASC;
```

첫 번째 인자가 NULL이면 두 번째 인자를 반환한다. 코테에서 가장 빨리 쓸 수 있지만 Oracle, PostgreSQL에는 없는 함수다.

### 2) COALESCE() — 표준 SQL, 실무 권장

```sql
SELECT PT_NAME, PT_NO, GEND_CD, AGE,
       COALESCE(TLNO, 'NONE') AS TLNO
FROM PATIENT
WHERE AGE <= 12
  AND GEND_CD = 'W'
ORDER BY AGE DESC, PT_NAME ASC;
```

인자를 왼쪽부터 보면서 NULL이 아닌 첫 번째 값을 반환한다. 표준 SQL이라 DB가 바뀌어도 그대로 쓸 수 있고, 인자를 3개 이상 넣을 수 있다.

### 3) IF() — 조건식으로 분기

```sql
SELECT PT_NAME, PT_NO, GEND_CD, AGE,
       IF(TLNO IS NULL, 'NONE', TLNO) AS TLNO
FROM PATIENT
WHERE AGE <= 12
  AND GEND_CD = 'W'
ORDER BY AGE DESC, PT_NAME ASC;
```

`IF(조건, 참일 때, 거짓일 때)` 형태다. NULL 외의 조건에도 쓸 수 있지만 MySQL 의존 문법이다.

### 4) CASE WHEN — 표준 SQL, 가장 범용적

```sql
SELECT PT_NAME, PT_NO, GEND_CD, AGE,
       CASE WHEN TLNO IS NULL THEN 'NONE'
            ELSE TLNO
       END AS TLNO
FROM PATIENT
WHERE AGE <= 12
  AND GEND_CD = 'W'
ORDER BY AGE DESC, PT_NAME ASC;
```

길지만 분기가 여러 개일 때도 쓸 수 있다. `CASE TLNO WHEN NULL THEN ...`은 내부적으로 `TLNO = NULL` 비교라서 절대 참이 되지 않는다. 반드시 `WHEN TLNO IS NULL`로 쓴다.

### 자주 틀리는 포인트

- NULL은 `= NULL`로 비교할 수 없다. 결과가 TRUE도 FALSE도 아닌 NULL(UNKNOWN)이 되므로 `IS NULL` / `IS NOT NULL`을 쓴다.
- `ORDER BY AGE, PT_NAME DESC`는 나이 오름차순, 이름 내림차순이다. `DESC`는 바로 앞의 컬럼에만 적용되므로 컬럼마다 따로 지정한다.
- "12세 이하"는 `<= 12`다. `< 12`로 쓰면 12세인 한나가 빠진다.
- 별칭(`AS TLNO`)을 빼면 결과 컬럼명이 `IFNULL(TLNO, 'NONE')`이 된다. 기대 결과와 컬럼명을 맞추려면 별칭을 붙인다.
- NULL과 빈 문자열(`''`)은 다르다. 위 네 가지 방법은 모두 NULL만 치환한다.

## 네 가지 방법 비교

| 방법 | 코테 속도 | 표준 SQL | 인자/분기 확장 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| IFNULL | 가장 빠름 | X | X (인자 2개 고정) | 코테 기본값 |
| COALESCE | 빠름 | O | O (인자 여러 개) | 실무·면접 권장 |
| IF | 보통 | X | 중첩해야 함 | 간단한 조건 분기용 |
| CASE WHEN | 느림 | O | O (분기 여러 개) | 복잡한 조건에 적합 |

코테에서는 1번을 쓰고, 면접이나 리뷰에서 이식성을 물으면 2번으로 설명하는 것이 가장 무난하다.

성능을 묻는다면 치환 함수는 `SELECT` 절에만 있어서 `WHERE`의 인덱스 사용을 막지 않는다. 이 쿼리에는 동등 조건을 앞에, 범위 조건을 뒤에 둔 `(GEND_CD, AGE)` 복합 인덱스가 적합하다.

## 핵심 NULL 처리 함수 (MySQL)

| 함수 | 용도 | 예 |
| --- | --- | --- |
| IFNULL(a, b) | a가 NULL이면 b | `IFNULL(NULL, 'NONE')` → NONE |
| COALESCE(a, b, ...) | NULL이 아닌 첫 번째 값 | `COALESCE(NULL, NULL, 'C')` → C |
| NULLIF(a, b) | a와 b가 같으면 NULL, 다르면 a | `NULLIF('', '')` → NULL |
| ISNULL(a) | NULL이면 1, 아니면 0 | `ISNULL(NULL)` → 1 |

빈 문자열까지 `'NONE'`으로 바꾸려면 `COALESCE(NULLIF(TLNO, ''), 'NONE')`처럼 조합한다.

### NULL이 섞였을 때의 동작

- 산술 연산: `NULL + 1`은 NULL이다.
- 문자열 연결: MySQL의 `CONCAT('a', NULL)`은 NULL이다.
- 집계: `COUNT(*)`는 모든 행을 세고, `COUNT(TLNO)`는 NULL인 행을 제외한다.
- 정렬: MySQL은 NULL을 가장 작은 값으로 취급해서 `ASC`면 맨 앞, `DESC`면 맨 뒤에 온다.

### Oracle이라면

`IFNULL` 대신 `NVL(TLNO, 'NONE')`을 쓴다. `COALESCE`와 `CASE WHEN`은 그대로 쓸 수 있다. Oracle은 MySQL과 달리 빈 문자열(`''`)을 NULL로 취급하고, 정렬할 때 NULL을 가장 큰 값으로 취급해서 `ASC`면 맨 뒤에 온다.

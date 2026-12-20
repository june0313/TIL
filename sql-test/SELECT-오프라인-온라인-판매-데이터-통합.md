# SQL 노트: 오프라인/온라인 판매 데이터 통합하기 (UNION ALL + NULL 컬럼)
https://school.programmers.co.kr/learn/courses/30/lessons/131537

## 문제 요약

ONLINE_SALE과 OFFLINE_SALE 테이블에서 2022년 3월의 판매 데이터를 합쳐 판매일, 상품 ID, 회원 ID, 판매량을 출력한다. 오프라인 판매의 회원 ID는 NULL로 표시한다. 판매일, 상품 ID, 회원 ID 순으로 모두 오름차순 정렬한다. 프로그래머스 MySQL 기준이다.

### ONLINE_SALE (온라인 판매)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ONLINE_SALE_ID | INTEGER | X | 온라인 판매 ID |
| USER_ID | INTEGER | X | 회원 ID |
| PRODUCT_ID | INTEGER | X | 상품 ID |
| SALES_AMOUNT | INTEGER | X | 판매량 |
| SALES_DATE | DATE | X | 판매일 |

### OFFLINE_SALE (오프라인 판매)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| OFFLINE_SALE_ID | INTEGER | X | 오프라인 판매 ID |
| PRODUCT_ID | INTEGER | X | 상품 ID |
| SALES_AMOUNT | INTEGER | X | 판매량 |
| SALES_DATE | DATE | X | 판매일 |

OFFLINE_SALE에는 `USER_ID`가 없다.

풀이에 필요한 네 가지 조건은 다음과 같다.

1. 두 테이블의 행을 위아래로 합치기: `UNION ALL`
2. 오프라인의 회원 ID 자리 채우기: `NULL AS USER_ID`
3. **양쪽 모두** 2022년 3월 조건 걸기
4. 합친 결과 전체를 `ORDER BY SALES_DATE, PRODUCT_ID, USER_ID`

예시 데이터의 기대 결과는 다음과 같다.

| SALES_DATE | PRODUCT_ID | USER_ID | SALES_AMOUNT |
| --- | --- | --- | --- |
| 2022-03-01 | 1 | NULL | 2 |
| 2022-03-01 | 3 | NULL | 3 |
| 2022-03-01 | 4 | NULL | 1 |
| 2022-03-01 | 4 | 4 | 1 |
| 2022-03-02 | 2 | 2 | 2 |
| 2022-03-02 | 3 | 6 | 3 |
| 2022-03-03 | 2 | NULL | 1 |
| 2022-03-03 | 5 | 5 | 1 |

## 정답 2가지

두 가지 모두 같은 결과를 낸다. 차이는 3월 조건을 거는 위치뿐이다.

### 1) 각 SELECT에 WHERE — 기본

```sql
SELECT DATE_FORMAT(SALES_DATE, '%Y-%m-%d') AS SALES_DATE,
       PRODUCT_ID, USER_ID, SALES_AMOUNT
FROM ONLINE_SALE
WHERE SALES_DATE >= '2022-03-01'
  AND SALES_DATE <  '2022-04-01'
UNION ALL
SELECT DATE_FORMAT(SALES_DATE, '%Y-%m-%d') AS SALES_DATE,
       PRODUCT_ID, NULL AS USER_ID, SALES_AMOUNT
FROM OFFLINE_SALE
WHERE SALES_DATE >= '2022-03-01'
  AND SALES_DATE <  '2022-04-01'
ORDER BY SALES_DATE ASC, PRODUCT_ID ASC, USER_ID ASC;
```

마지막 `ORDER BY`는 두 번째 `SELECT`가 아니라 합친 결과 전체에 적용된다.

### 2) 서브쿼리로 감싸고 WHERE — 조건을 한 번만 쓰기

```sql
SELECT DATE_FORMAT(SALES_DATE, '%Y-%m-%d') AS SALES_DATE,
       PRODUCT_ID, USER_ID, SALES_AMOUNT
FROM (
    SELECT SALES_DATE, PRODUCT_ID, USER_ID, SALES_AMOUNT
    FROM ONLINE_SALE
    UNION ALL
    SELECT SALES_DATE, PRODUCT_ID, NULL AS USER_ID, SALES_AMOUNT
    FROM OFFLINE_SALE
) S
WHERE SALES_DATE >= '2022-03-01'
  AND SALES_DATE <  '2022-04-01'
ORDER BY SALES_DATE ASC, PRODUCT_ID ASC, USER_ID ASC;
```

먼저 합친 뒤 바깥에서 거른다. MySQL에서는 서브쿼리 뒤의 별칭(`S`)이 필수다.

### 자주 틀리는 포인트

- `WHERE`는 각 `SELECT`에 따로 적용된다. 맨 뒤에 한 번만 쓰면 마지막 `SELECT`에만 적용되어, 다른 쪽은 에러 없이 전체 기간이 조회된다.
- `DATE_FORMAT`을 빼면 환경에 따라 `2022-03-01 00:00:00`처럼 나와 오답이 될 수 있다. 쓸 때는 양쪽에 모두 쓴다.
- `NULL`을 `'NULL'`로 쓰면 문자열이 된다. 따옴표 없이 쓴다.
- 컬럼은 이름이 아니라 위치로 합쳐진다. 두 `SELECT`의 컬럼 순서를 똑같이 맞춘다.
- `JOIN`으로는 풀 수 없다. `JOIN`은 옆으로 붙이고, `UNION`은 아래로 쌓는다.

## 두 가지 방법 비교

| 방법 | 조건 작성 | 성능 | 한 줄 평 |
| --- | --- | --- | --- |
| 각 SELECT에 WHERE | 두 번 | 필요한 행만 읽고 합침 | 코테·실무 기본값 |
| 서브쿼리 + WHERE | 한 번 | 전체를 합친 뒤 걸러 느릴 수 있음 | 합친 결과를 `GROUP BY`할 때 유용 |

MySQL 8.0.29부터는 옵티마이저가 바깥 조건을 서브쿼리 안쪽으로 옮겨 주기도 한다.

## 핵심 문법 정리

### IFNULL과 NULL AS

| 상황 | 방법 | 방향 |
| --- | --- | --- |
| 컬럼은 있는데 값이 NULL일 수 있음 | `IFNULL(TLNO, 'NONE')` | NULL → 다른 값 |
| 컬럼이 없어서 자리를 채워야 함 | `NULL AS USER_ID` | 없음 → NULL |

OFFLINE_SALE에는 `USER_ID` 컬럼 자체가 없으므로 `IFNULL(USER_ID, ...)`을 쓰면 에러가 난다. `NULL AS USER_ID`는 함수가 아니라 고정값에 이름을 붙인 것이다.

### UNION 컬럼 규칙

| 항목 | 일치해야 하나? | 설명 |
| --- | --- | --- |
| 개수 | O | 다르면 에러 |
| 순서 | 직접 맞춰야 함 | 위치 기준으로 합쳐짐 |
| 타입 | 호환되어야 함 | MySQL은 자동 변환 |
| 이름 | X | 결과 컬럼명은 첫 번째 `SELECT`를 따름 |

### UNION과 UNION ALL

| 종류 | 중복 행 | 속도 |
| --- | --- | --- |
| `UNION` | 제거 | 중복 제거 작업 때문에 느림 |
| `UNION ALL` | 유지 | 빠름 |

판매 데이터는 우연히 값이 같더라도 서로 다른 판매이므로 지우면 안 된다. 중복 제거가 꼭 필요할 때만 `UNION`을 쓴다.

### 정렬할 때 NULL의 위치

| DB | `ASC` | `DESC` |
| --- | --- | --- |
| MySQL | 맨 앞 | 맨 뒤 |
| Oracle | 맨 뒤 | 맨 앞 |

예시에서 2022-03-01의 상품 4는 회원 ID가 NULL인 행이 먼저 나온다. MySQL의 `ASC` 기본 동작과 같으므로 따로 처리할 필요가 없다.

### Oracle이라면

`DATE_FORMAT` 대신 `TO_CHAR(SALES_DATE, 'YYYY-MM-DD')`를 쓰고, 날짜 리터럴은 `DATE '2022-03-01'`로 쓴다. 예시처럼 NULL을 먼저 나오게 하려면 `USER_ID ASC NULLS FIRST`로 정렬한다.

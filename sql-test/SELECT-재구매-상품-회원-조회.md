# SQL 노트: 재구매가 일어난 상품과 회원 리스트 구하기 (GROUP BY 여러 컬럼 + HAVING)
https://school.programmers.co.kr/learn/courses/30/lessons/131536

## 문제 요약

ONLINE_SALE 테이블에서 같은 회원이 같은 상품을 재구매한 데이터를 찾아 회원 ID와 상품 ID를 출력한다. 회원 ID 오름차순으로 정렬하고, 회원 ID가 같으면 상품 ID 내림차순으로 정렬한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ONLINE_SALE_ID | INTEGER | X | 온라인 상품 판매 ID |
| USER_ID | INTEGER | X | 회원 ID |
| PRODUCT_ID | INTEGER | X | 상품 ID |
| SALES_AMOUNT | INTEGER | X | 판매량 |
| SALES_DATE | DATE | X | 판매일 |

같은 날짜, 회원 ID, 상품 ID 조합의 판매 데이터는 하나만 존재한다. 따라서 (회원, 상품) 조합의 행이 2개 이상이면 서로 다른 날에 다시 구매했다는 뜻이다.

풀이에 필요한 세 가지 조건은 다음과 같다.

1. (회원, 상품) 조합으로 묶기: `GROUP BY USER_ID, PRODUCT_ID`
2. 2번 이상 구매한 조합만 남기기: `HAVING COUNT(*) > 1`
3. `ORDER BY USER_ID ASC, PRODUCT_ID DESC`

예시 데이터의 기대 결과는 다음과 같다.

| USER_ID | PRODUCT_ID |
| --- | --- |
| 1 | 4 |
| 1 | 3 |
| 2 | 4 |

## 정답

```sql
SELECT USER_ID, PRODUCT_ID
FROM ONLINE_SALE
GROUP BY USER_ID, PRODUCT_ID
HAVING COUNT(*) > 1
ORDER BY USER_ID ASC, PRODUCT_ID DESC;
```

`COUNT(*) > 1`은 `COUNT(*) >= 2`와 같다.

### 자주 틀리는 포인트

- `GROUP BY USER_ID`만 쓰면 서로 다른 상품을 하나씩 산 회원까지 재구매로 센다. "같은 회원이 같은 상품을"이므로 두 컬럼으로 묶는다.
- `WHERE COUNT(*) > 1`은 에러다. `WHERE`는 그룹으로 묶기 전에 실행되므로 집계 함수를 쓸 수 없다.
- `SUM(SALES_AMOUNT) > 1`은 틀린 조건이다. 한 번에 2개를 산 것은 재구매가 아니다. 판매량이 아니라 구매 횟수(행 수)를 센다.
- `ORDER BY USER_ID, PRODUCT_ID`로 쓰면 상품 ID가 오름차순이 된다. `DESC`는 컬럼마다 따로 지정한다.

## 핵심 문법 정리

### 여러 컬럼으로 GROUP BY

`GROUP BY A, B`는 A와 B의 값이 **모두 같은** 행끼리 묶는다. 예시 데이터는 다음과 같이 묶인다.

| USER_ID | PRODUCT_ID | COUNT(*) | 재구매 |
| --- | --- | --- | --- |
| 1 | 3 | 2 | O |
| 1 | 4 | 2 | O |
| 2 | 4 | 2 | O |
| 3 | 5 | 1 | X |

### 중복 데이터를 찾는 기본 패턴

```sql
SELECT 컬럼
FROM 테이블
GROUP BY 컬럼
HAVING COUNT(*) > 1;
```

재구매, 중복 가입, 중복 이메일처럼 "2번 이상 나타난 값"을 찾는 문제는 모두 이 형태로 풀린다.

### SELECT 실행 순서

`FROM` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `ORDER BY` → `LIMIT`

- `WHERE`는 행을 거르고, `HAVING`은 그룹을 거른다.
- 논리적인 순서이며, 실제 실행 방식은 옵티마이저가 정한다.

### COUNT의 종류

| 표현 | 세는 대상 |
| --- | --- |
| `COUNT(*)` | 모든 행 |
| `COUNT(컬럼)` | 컬럼이 NULL이 아닌 행 |
| `COUNT(DISTINCT 컬럼)` | NULL을 제외한 서로 다른 값의 개수 |

같은 날 여러 번 산 데이터가 있을 수 있고 "다른 날에 다시 구매"한 것만 세야 한다면 `COUNT(DISTINCT SALES_DATE) > 1`을 쓴다. 이 문제는 하루에 하나만 존재하므로 `COUNT(*)`로 충분하다.

### Oracle이라면

정답 쿼리를 그대로 쓸 수 있다.

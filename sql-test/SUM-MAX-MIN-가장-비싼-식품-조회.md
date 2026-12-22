# SQL 노트: 가격이 제일 비싼 식품의 정보 출력하기 (MAX 서브쿼리)
https://school.programmers.co.kr/learn/courses/30/lessons/131115

## 문제 요약

FOOD_PRODUCT 테이블에서 가격이 가장 비싼 식품의 ID, 이름, 코드, 분류, 가격을 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| PRODUCT_ID | VARCHAR(10) | X | 식품 ID |
| PRODUCT_NAME | VARCHAR(50) | X | 식품 이름 |
| PRODUCT_CD | VARCHAR(10) | O | 식품 코드 |
| CATEGORY | VARCHAR(10) | O | 식품 분류 |
| PRICE | NUMBER | O | 식품 가격 |

예시 데이터의 기대 결과는 다음과 같다.

| PRODUCT_ID | PRODUCT_NAME | PRODUCT_CD | CATEGORY | PRICE |
| --- | --- | --- | --- | --- |
| P0020 | 맛있는산초유 | CD_OL00010 | 식용유 | 6500 |

## 정답 2가지

### 1) MAX 서브쿼리

```sql
SELECT PRODUCT_ID, PRODUCT_NAME, PRODUCT_CD, CATEGORY, PRICE
FROM FOOD_PRODUCT
WHERE PRICE = (SELECT MAX(PRICE) FROM FOOD_PRODUCT);
```

서브쿼리가 최고 가격 6500을 먼저 구하고, 바깥 쿼리가 그 가격인 행을 찾는다.

### 2) ORDER BY + LIMIT

```sql
SELECT PRODUCT_ID, PRODUCT_NAME, PRODUCT_CD, CATEGORY, PRICE
FROM FOOD_PRODUCT
ORDER BY PRICE DESC
LIMIT 1;
```

가격 내림차순으로 정렬해 맨 위 한 행만 가져온다.

### 자주 틀리는 포인트

- `SELECT PRODUCT_ID, PRODUCT_NAME, MAX(PRICE) FROM FOOD_PRODUCT`처럼 쓰면 안 된다. `MAX(PRICE)`는 6500이 맞지만, 나머지 컬럼은 그 가격의 행에서 가져온다는 보장이 없다. MySQL의 `ONLY_FULL_GROUP_BY` 모드에서는 에러가 나고, 꺼져 있으면 아무 행의 값이나 섞여 나온다.
- 최고 가격이 같은 식품이 여러 개면 두 풀이의 결과가 달라진다. 1번은 모두 출력하고, 2번은 하나만 출력한다.

## 두 가지 방법 비교

| 방법 | 최고가가 여러 개일 때 | 어울리는 경우 |
| --- | --- | --- |
| MAX 서브쿼리 | 모두 출력 | 최댓값인 행을 빠짐없이 찾을 때 |
| ORDER BY + LIMIT | 하나만 출력 | 상위 N개처럼 개수가 정해져 있을 때 |

## 핵심 문법: 집계 함수와 다른 컬럼

`MAX`, `MIN`, `SUM` 같은 집계 함수는 여러 행을 값 하나로 합친다. 합쳐진 결과에는 "어느 행"이라는 정보가 남지 않으므로, 그 행의 다른 컬럼을 함께 꺼낼 수 없다.

| 하고 싶은 것 | 방법 |
| --- | --- |
| 최고 가격만 | `SELECT MAX(PRICE) FROM FOOD_PRODUCT` |
| 최고 가격인 행의 정보 | 서브쿼리로 최고 가격을 구한 뒤 `WHERE`로 비교 |
| 분류별 최고 가격인 행의 정보 | `WHERE (CATEGORY, PRICE) IN (SELECT CATEGORY, MAX(PRICE) ... GROUP BY CATEGORY)` |

## Oracle이라면

1번 풀이는 그대로 쓸 수 있다. Oracle에는 `LIMIT`이 없으므로 2번은 `FETCH FIRST`(12c부터)를 쓴다.

```sql
SELECT PRODUCT_ID, PRODUCT_NAME, PRODUCT_CD, CATEGORY, PRICE
FROM FOOD_PRODUCT
ORDER BY PRICE DESC NULLS LAST
FETCH FIRST 1 ROWS ONLY;
```

Oracle은 NULL을 가장 큰 값으로 취급해서 `DESC`로 정렬하면 NULL이 맨 앞에 온다. `PRICE`는 NULL을 허용하므로 `NULLS LAST`를 붙인다. MySQL은 반대로 NULL을 가장 작은 값으로 취급해서 `DESC`면 맨 뒤에 온다. `MAX`는 두 DBMS 모두 NULL을 무시한다.

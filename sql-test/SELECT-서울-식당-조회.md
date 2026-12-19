# SQL 노트: 서울에 위치한 식당 목록 출력하기 (JOIN + GROUP BY + ROUND)
https://school.programmers.co.kr/learn/courses/30/lessons/131118

## 문제 요약

서울에 위치한 식당의 식당 ID, 식당 이름, 음식 종류, 즐겨찾기수, 주소, 리뷰 평균 점수를 출력한다. 평균 점수는 소수점 세 번째 자리에서 반올림한다. 평균 점수 내림차순으로 정렬하고, 평균 점수가 같으면 즐겨찾기수 내림차순으로 정렬한다. 프로그래머스 MySQL 기준이다.

### REST_INFO (식당)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| REST_ID | VARCHAR(5) | X | 식당 ID |
| REST_NAME | VARCHAR(50) | X | 식당 이름 |
| FOOD_TYPE | VARCHAR(20) | O | 음식 종류 |
| VIEWS | NUMBER | O | 조회수 |
| FAVORITES | NUMBER | O | 즐겨찾기수 |
| PARKING_LOT | VARCHAR(1) | O | 주차장 유무 |
| ADDRESS | VARCHAR(100) | O | 주소 |
| TEL | VARCHAR(100) | O | 전화번호 |

### REST_REVIEW (리뷰)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| REVIEW_ID | VARCHAR(10) | X | 리뷰 ID |
| REST_ID | VARCHAR(10) | O | 식당 ID |
| MEMBER_ID | VARCHAR(100) | O | 회원 ID |
| REVIEW_SCORE | NUMBER | O | 점수 |
| REVIEW_TEXT | VARCHAR(1000) | O | 리뷰 내용 |
| REVIEW_DATE | DATE | O | 리뷰 작성일 |

풀이에 필요한 네 가지 조건은 다음과 같다.

1. `REST_ID`로 두 테이블 조인
2. `ADDRESS`가 `서울`로 시작
3. 식당별 평균 점수: `GROUP BY REST_ID` + `ROUND(AVG(REVIEW_SCORE), 2)`
4. `ORDER BY SCORE DESC, FAVORITES DESC`

예시 데이터의 기대 결과는 다음과 같다. 나머지 두 식당은 경기도에 있어서 제외된다.

| REST_ID | REST_NAME | FOOD_TYPE | FAVORITES | ADDRESS | SCORE |
| --- | --- | --- | --- | --- | --- |
| 00035 | 삼촌식당 | 일식 | 80 | 서울특별시 강서구 가로공원로76가길 | 4.50 |

## 정답

```sql
SELECT RI.REST_ID, RI.REST_NAME, RI.FOOD_TYPE, RI.FAVORITES, RI.ADDRESS,
       ROUND(AVG(RR.REVIEW_SCORE), 2) AS SCORE
FROM REST_INFO RI
JOIN REST_REVIEW RR ON RI.REST_ID = RR.REST_ID
WHERE RI.ADDRESS LIKE '서울%'
GROUP BY RI.REST_ID
ORDER BY SCORE DESC, RI.FAVORITES DESC;
```

조인한 결과에서 서울 식당만 거르고, 식당별로 묶어 평균을 구한 뒤 정렬한다.

### 자주 틀리는 포인트

- 서울 조건을 빠뜨리면 경기도 식당까지 조회된다. 제목에 있는 조건도 `WHERE`에 옮겼는지 확인한다.
- `LIKE '서울특별시%'`로 쓰면 `서울시`로 적힌 주소가 빠진다. 표기가 섞여 있을 수 있으므로 `'서울%'`로 쓴다.
- "세 번째 자리**에서** 반올림"은 둘째 자리까지 남긴다는 뜻이므로 `ROUND(값, 2)`다. `ROUND(값, 3)`이 아니다.
- `AVG(ROUND(...))`가 아니라 `ROUND(AVG(...))`다. 평균을 먼저 구하고 그 결과를 반올림한다.
- `GROUP BY`를 빠뜨리면 식당별 평균이 아니라 전체 평균을 구하려는 쿼리가 되어, 에러가 나거나 1행만 조회된다.

## 핵심 문법 정리

### 반올림과 관련 함수

| 함수 | 용도 | 예 |
| --- | --- | --- |
| ROUND(값, 자릿수) | 반올림 | `ROUND(1234.567, 2)` → 1234.57 |
| ROUND(값) | 정수로 반올림 | `ROUND(1234.567)` → 1235 |
| CEIL(값) | 올림 | `CEIL(1.2)` → 2 |
| FLOOR(값) | 내림 | `FLOOR(1.8)` → 1 |
| TRUNCATE(값, 자릿수) | 버림 | `TRUNCATE(1234.567, 2)` → 1234.56 |

자릿수는 남길 소수 자릿수다. 음수를 쓰면 정수 부분을 반올림한다. 예: `ROUND(1234.567, -2)` → 1200

### WHERE와 HAVING

| 구분 | 적용 시점 | 조건 대상 | 예 |
| --- | --- | --- | --- |
| `WHERE` | 그룹으로 묶기 전 | 원래 행의 컬럼 | `ADDRESS LIKE '서울%'` |
| `HAVING` | 그룹으로 묶은 후 | 집계 결과 | `AVG(REVIEW_SCORE) >= 4` |

주소는 원래 행의 컬럼이므로 `WHERE`에 건다. 먼저 걸러야 묶고 집계할 행도 줄어든다.

### GROUP BY에 없는 컬럼을 SELECT에 써도 될까?

- 원칙적으로 `SELECT`에는 `GROUP BY`에 쓴 컬럼과 집계 함수만 올 수 있다.
- MySQL은 기본 키로 묶으면 나머지 컬럼도 하나로 정해진다고 보고 허용한다(함수적 종속). `REST_ID`가 `REST_INFO`의 기본 키라면 `REST_NAME`, `ADDRESS` 등을 그대로 쓸 수 있다.
- 기본 키가 아니고 `ONLY_FULL_GROUP_BY` 모드가 켜져 있으면 에러가 난다. 이때는 집계하지 않은 컬럼을 `GROUP BY`에 모두 적는다.

### AVG와 NULL

- `AVG()`는 NULL을 제외하고 계산한다. 점수가 5, 4, NULL이면 평균은 3이 아니라 4.5다.
- `INNER JOIN`이므로 리뷰가 하나도 없는 식당은 결과에서 빠진다. 포함하려면 `LEFT JOIN`을 쓴다.

### Oracle이라면

`ROUND`와 `LIKE`는 그대로 쓸 수 있다. `GROUP BY`에는 집계하지 않은 컬럼을 모두 적어야 한다.

```sql
GROUP BY RI.REST_ID, RI.REST_NAME, RI.FOOD_TYPE, RI.FAVORITES, RI.ADDRESS
```

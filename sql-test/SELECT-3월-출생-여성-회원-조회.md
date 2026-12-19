# SQL 노트: 3월에 태어난 여성 회원 목록 출력하기 (월 추출 + IS NOT NULL)
https://school.programmers.co.kr/learn/courses/30/lessons/131120

## 문제 요약

MEMBER_PROFILE 테이블에서 생일이 3월인 여성 회원의 ID, 이름, 성별, 생년월일을 출력한다. 전화번호가 NULL인 회원은 제외하고, 회원 ID 오름차순으로 정렬한다. 생년월일은 `YYYY-MM-DD` 형식(예: `1993-03-16`)이어야 한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| MEMBER_ID | VARCHAR(100) | X | 회원 ID |
| MEMBER_NAME | VARCHAR(50) | X | 회원 이름 |
| TLNO | VARCHAR(50) | O | 전화번호 |
| GENDER | VARCHAR(1) | O | 성별 (`W`: 여자, `M`: 남자) |
| DATE_OF_BIRTH | DATE | O | 생년월일 |

풀이에 필요한 다섯 가지 조건은 다음과 같다.

1. 태어난 월이 3월 (연도는 무관)
2. `GENDER = 'W'`
3. `TLNO IS NOT NULL`
4. 출력 포맷은 `DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d')`
5. `ORDER BY MEMBER_ID ASC`

예시 데이터의 기대 결과는 다음과 같다. 윤서연(1994-03-19)도 3월생 여성이지만 전화번호가 NULL이라 제외된다.

| MEMBER_ID | MEMBER_NAME | GENDER | DATE_OF_BIRTH |
| --- | --- | --- | --- |
| seoyeons@naver.com | 박서연 | W | 1993-03-16 |

## 정답 4가지 (쉬운 순서)

네 가지 모두 같은 결과를 낸다. 차이는 "3월" 조건을 거는 방법뿐이다.

### 1) MONTH() — 가장 직관적

```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER,
       DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE MONTH(DATE_OF_BIRTH) = 3
  AND GENDER = 'W'
  AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

날짜에서 월을 숫자로 꺼낸다. 짧고 의도가 분명해서 코테에서 가장 무난하다.

### 2) EXTRACT() — 표준 SQL

```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER,
       DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE EXTRACT(MONTH FROM DATE_OF_BIRTH) = 3
  AND GENDER = 'W'
  AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

`MONTH()`와 결과가 같다. MySQL, Oracle, PostgreSQL에서 모두 쓸 수 있다.

### 3) DATE_FORMAT() — 문자열로 바꿔서 비교

```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER,
       DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE DATE_FORMAT(DATE_OF_BIRTH, '%m') = '03'
  AND GENDER = 'W'
  AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

`%m`은 두 자리 문자열이므로 `'3'`이 아니라 `'03'`과 비교해야 한다. 월과 일을 함께 비교할 때(`'%m-%d'`) 유용하다.

### 4) LIKE — 문자열 패턴으로 비교

```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER,
       DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE DATE_OF_BIRTH LIKE '%-03-%'
  AND GENDER = 'W'
  AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

MySQL이 DATE를 `'1993-03-16'` 문자열로 암묵 변환해서 동작한다. DB마다 동작이 달라 실무에서는 피하는 편이다.

### 자주 틀리는 포인트

- `TLNO != NULL`은 에러 없이 항상 0건이다. NULL 비교는 반드시 `IS NOT NULL`로 쓴다.
- `LIKE '%03%'`은 2003년생이나 3일생까지 조회된다. 양쪽에 `-`를 붙여 `'%-03-%'`로 월 위치를 고정한다.
- `DATE_FORMAT(DATE_OF_BIRTH, '%m') = '3'`은 문자열 `'03'`과 `'3'`의 비교라서 0건이다.
- `%M`은 월 이름(March)이다. 숫자 월은 소문자 `%m`을 쓴다.
- 전화번호가 NULL인 행을 "제외"하는 문제이므로 `IFNULL`로 치환하면 안 된다.

## 네 가지 방법 비교

| 방법 | 코테 속도 | 비교 값 | 표준 SQL | 한 줄 평 |
| --- | --- | --- | --- | --- |
| MONTH() | 가장 빠름 | 숫자 3 | X | 코테 기본값 |
| EXTRACT() | 빠름 | 숫자 3 | O | 이식성이 필요할 때 |
| DATE_FORMAT() | 보통 | 문자열 '03' | X | 월-일 비교에 유용 |
| LIKE | 빠름 | 패턴 '%-03-%' | X | 패턴 실수 주의 |

코테에서는 1번을 쓰는 것이 가장 무난하다.

### 인덱스를 쓸 수 있을까?

- 네 가지 모두 `DATE_OF_BIRTH`의 일반 인덱스로 범위를 좁힐 수 없다.
- "2021년"은 `>= '2021-01-01' AND < '2022-01-01'`이라는 연속된 범위로 바꿀 수 있지만, "매년 3월"은 연도마다 흩어져 있어 하나의 범위로 바꿀 수 없다.
- 자주 조회한다면 월을 저장하는 생성 컬럼(Generated Column)에 인덱스를 걸거나, MySQL 8.0.13 이상의 함수 기반 인덱스를 쓴다.

```sql
CREATE INDEX IDX_BIRTH_MONTH ON MEMBER_PROFILE ((MONTH(DATE_OF_BIRTH)));
```

## 핵심 문법: 치환과 제외 구분하기

| 문제 표현 | 처리 위치 | 문법 |
| --- | --- | --- |
| NULL이면 'NONE'으로 출력 | `SELECT` | `IFNULL(TLNO, 'NONE')` |
| NULL인 행은 제외 | `WHERE` | `TLNO IS NOT NULL` |
| NULL인 행만 조회 | `WHERE` | `TLNO IS NULL` |

`GENDER`와 `DATE_OF_BIRTH`도 NULL을 허용하지만 별도 조건은 필요 없다. NULL과의 비교는 참이 되지 않으므로 `GENDER = 'W'`와 `MONTH(DATE_OF_BIRTH) = 3`에서 자동으로 제외된다.

### Oracle이라면

`MONTH()`가 없으므로 `EXTRACT(MONTH FROM DATE_OF_BIRTH) = 3` 또는 `TO_CHAR(DATE_OF_BIRTH, 'MM') = '03'`을 쓴다. 출력 포맷은 `TO_CHAR(DATE_OF_BIRTH, 'YYYY-MM-DD')`로 맞춘다.

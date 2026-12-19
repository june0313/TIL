# SQL 노트: 2021년 인문 도서 조회 (날짜 조건 + DATE_FORMAT)
https://school.programmers.co.kr/learn/courses/30/lessons/144853

## 문제 요약

BOOK 테이블에서 2021년에 출판된 '인문' 도서의 BOOK_ID와 PUBLISHED_DATE를 출판일 오름차순으로 출력한다. 출판일은 반드시 `YYYY-MM-DD` 형식(예: `2021-03-15`)이어야 정답 처리된다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | 설명 |
| --- | --- | --- |
| BOOK_ID | INTEGER | 도서 ID |
| CATEGORY | VARCHAR(N) | 카테고리 (경제, 인문, 소설, 생활, 기술) |
| AUTHOR_ID | INTEGER | 저자 ID |
| PRICE | INTEGER | 판매가 (원) |
| PUBLISHED_DATE | DATE | 출판일 |

풀이에 필요한 세 가지 조건은 다음과 같다.

1. `CATEGORY = '인문'`
2. 출판 연도가 2021년
3. `ORDER BY PUBLISHED_DATE ASC` + 출력 포맷은 `DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d')`

## 정답 4가지 (쉬운 순서)

네 가지 모두 정답 처리된다. 차이는 연도 조건을 거는 방법뿐이고, SELECT 절의 `DATE_FORMAT`과 `ORDER BY`는 똑같다.

### 1) YEAR() 함수 — 가장 직관적

```sql
SELECT BOOK_ID,
       DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE CATEGORY = '인문'
  AND YEAR(PUBLISHED_DATE) = 2021
ORDER BY PUBLISHED_DATE;
```

코테에서 가장 빨리 쓰고 실수가 적다. 단점은 컬럼에 함수를 씌워서 인덱스를 못 탄다는 점이다.

### 2) LIKE — 문자열처럼 비교

```sql
SELECT BOOK_ID,
       DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE CATEGORY = '인문'
  AND PUBLISHED_DATE LIKE '2021%'
ORDER BY PUBLISHED_DATE;
```

MySQL이 DATE를 '2021-03-15' 문자열로 암묵 변환해서 동작한다. 짧지만 DB마다 동작이 달라 실무에서는 피하는 편이다.

### 3) BETWEEN — 범위 지정

```sql
SELECT BOOK_ID,
       DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE CATEGORY = '인문'
  AND PUBLISHED_DATE BETWEEN '2021-01-01' AND '2021-12-31'
ORDER BY PUBLISHED_DATE;
```

이 문제는 컬럼 타입이 DATE라서 정답이다. 함정: 컬럼이 DATETIME이면 '2021-12-31'은 '2021-12-31 00:00:00'으로 해석되어, 12월 31일 오전 0시 이후 데이터가 빠진다.

### 4) 반열린 구간 (>= AND <) — 실무 권장

```sql
SELECT BOOK_ID,
       DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE CATEGORY = '인문'
  AND PUBLISHED_DATE >= '2021-01-01'
  AND PUBLISHED_DATE <  '2022-01-01'
ORDER BY PUBLISHED_DATE;
```

컬럼을 가공하지 않아서 인덱스를 쓸 수 있고, DATE와 DATETIME 어느 쪽이든 정확하다. 면접에서 "성능까지 고려하면?"이라는 질문에 이 답을 내면 된다.

### 자주 틀리는 포인트

- `DATE_FORMAT`을 빼면 환경에 따라 `2021-03-15 00:00:00`처럼 나와 오답이 될 수 있다.
- `%Y`는 4자리 연도, `%y`는 2자리다. `%M`은 월 이름(March)이라 `%m`과 헷갈리면 안 된다.
- `ORDER BY PUBLISHED_DATE`에서 별칭과 원본 컬럼 이름이 같다. MySQL은 별칭(문자열)을 먼저 쓰지만 `YYYY-MM-DD` 문자열 정렬은 날짜 정렬과 순서가 같아서 결과는 동일하다.

## 네 가지 방법 비교

정답 SQL은 하나가 아니다. 채점은 결과 행과 포맷만 보므로 조건을 어떻게 쓰든 결과가 같으면 정답이다.

| 방법 | 코테 속도 | 인덱스 사용 | DATETIME에서도 안전 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| YEAR() = 2021 | 가장 빠름 | X | O | 코테 기본값 |
| LIKE '2021%' | 빠름 | X | O | 짧지만 MySQL 의존 |
| BETWEEN | 보통 | O | X (12/31 시간 누락) | DATE 컬럼에서만 안전 |
| >= AND < | 보통 | O | O | 실무·면접 권장 |

코테에서는 1번을 쓰고, 면접이나 리뷰에서 성능을 물으면 4번으로 설명하는 것이 가장 무난하다.

## 핵심 날짜 함수 (MySQL)

프로그래머스 SQL 문제의 날짜 문제는 대부분 아래 함수로 풀린다.

### DATE_FORMAT 포맷 기호

| 기호 | 의미 | 예 (2021-03-05 09:07:02) |
| --- | --- | --- |
| %Y | 연도 4자리 | 2021 |
| %y | 연도 2자리 | 21 |
| %m | 월 2자리 | 03 |
| %c | 월 (0 없이) | 3 |
| %d | 일 2자리 | 05 |
| %e | 일 (0 없이) | 5 |
| %H | 시 24시간제 | 09 |
| %i | 분 | 07 |
| %s | 초 | 02 |

자주 쓰는 조합은 `'%Y-%m-%d'`(날짜)와 `'%Y-%m-%d %H:%i:%s'`(날짜+시간)이다. 분은 `%M`이 아니라 `%i`라는 점을 주의한다.

### 그 밖의 함수

| 함수 | 용도 | 예 |
| --- | --- | --- |
| YEAR / MONTH / DAY / HOUR | 날짜에서 숫자 하나 꺼내기 | `MONTH(PUBLISHED_DATE) = 3` |
| DATEDIFF(a, b) | a − b 일수 | `DATEDIFF('2021-03-15', '2021-03-01')` → 14 |
| DATE(x) | DATETIME에서 날짜만 남기기 | `DATE('2021-03-15 10:00:00')` → 2021-03-15 |

### Oracle이라면

`TO_CHAR(PUBLISHED_DATE, 'YYYY-MM-DD')`로 포맷하고 `EXTRACT(YEAR FROM PUBLISHED_DATE) = 2021`로 연도를 걸러낸다. 프로그래머스에서는 언어를 Oracle로 바꾸면 이 문법을 써야 한다.
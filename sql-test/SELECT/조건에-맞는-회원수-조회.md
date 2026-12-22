# SQL 노트: 조건에 맞는 회원수 구하기 (COUNT + 범위 조건)
https://school.programmers.co.kr/learn/courses/30/lessons/131535

## 문제 요약

USER_INFO 테이블에서 2021년에 가입한 회원 중 나이가 20세 이상 29세 이하인 회원이 몇 명인지 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| USER_ID | INTEGER | X | 회원 ID |
| GENDER | TINYINT(1) | O | 성별 (0: 남자, 1: 여자) |
| AGE | INTEGER | O | 나이 |
| JOINED | DATE | X | 가입일 |

풀이에 필요한 세 가지 조건은 다음과 같다.

1. 가입 연도가 2021년
2. 나이가 20 이상 29 이하 (양 끝 포함)
3. 조건에 맞는 행 수를 `USERS`라는 이름으로 출력: `COUNT(*) AS USERS`

예시 데이터의 기대 결과는 다음과 같다. 회원 1, 3, 5가 해당한다.

| USERS |
| --- |
| 3 |

## 정답 2가지 (쉬운 순서)

두 가지 모두 같은 결과를 낸다. 차이는 연도 조건을 거는 방법뿐이다.

### 1) YEAR() — 가장 직관적

```sql
SELECT COUNT(*) AS USERS
FROM USER_INFO
WHERE YEAR(JOINED) = 2021
  AND AGE BETWEEN 20 AND 29;
```

짧고 실수가 적다. 컬럼에 함수를 씌우므로 `JOINED`의 인덱스로 범위를 좁힐 수 없다.

### 2) 반열린 구간 (>= AND <) — 실무 권장

```sql
SELECT COUNT(*) AS USERS
FROM USER_INFO
WHERE JOINED >= '2021-01-01'
  AND JOINED <  '2022-01-01'
  AND AGE >= 20
  AND AGE <= 29;
```

컬럼을 가공하지 않아 인덱스를 쓸 수 있고, DATETIME 컬럼에서도 정확하다. `AGE >= 20 AND AGE <= 29`는 `AGE BETWEEN 20 AND 29`와 같다.

### 자주 틀리는 포인트

- 문자열과 날짜는 작은따옴표(`'`)로 감싼다. MySQL은 기본 설정에서 큰따옴표(`"`)도 문자열로 보지만, 표준 SQL과 Oracle에서는 컬럼명 같은 식별자로 해석되어 에러가 난다.
- 별칭 `AS USERS`를 빼면 결과 컬럼명이 `COUNT(*)`가 된다.
- `SELECT USER_ID`로 회원 목록을 출력하는 문제가 아니라, 회원 **수**를 출력하는 문제다.

## 두 가지 방법 비교

| 방법 | 코테 속도 | 인덱스 사용 | 한 줄 평 |
| --- | --- | --- | --- |
| YEAR() = 2021 | 가장 빠름 | X | 코테 기본값 |
| >= AND < | 보통 | O | 실무·면접 권장 |

## 핵심 문법 정리

### BETWEEN을 써도 되는 경우

`BETWEEN A AND B`는 A와 B를 **모두 포함**한다.

| 컬럼 타입 | BETWEEN | 이유 |
| --- | --- | --- |
| 정수 (나이, 수량) | 안전 | 29와 30 사이에 값이 없음 |
| DATE | 안전 | 하루 단위라 사이에 값이 없음 |
| DATETIME | 주의 | 끝값이 0시로 해석되어 마지막 날의 데이터가 빠짐 |

### 조건과 NULL

예시의 회원 2는 2021년에 가입했지만 `AGE`가 NULL이라 세지 않는다. NULL과의 비교는 참이 되지 않으므로 `AGE IS NOT NULL`을 따로 쓸 필요가 없다.

### GROUP BY 없는 집계

`GROUP BY` 없이 집계 함수를 쓰면 조건에 맞는 전체 행을 한 그룹으로 보고 1행을 출력한다. 조건에 맞는 행이 없어도 `COUNT(*)`는 0을 출력하고, `SUM`, `AVG`, `MAX`, `MIN`은 NULL을 출력한다.

### Oracle이라면

`YEAR()`가 없으므로 `EXTRACT(YEAR FROM JOINED) = 2021`을 쓴다. 날짜 리터럴은 `DATE '2021-01-01'`로 쓴다.

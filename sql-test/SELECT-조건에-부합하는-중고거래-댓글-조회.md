# SQL 노트: 조건에 부합하는 중고거래 댓글 조회하기 (INNER JOIN + 월 범위 조건)
https://school.programmers.co.kr/learn/courses/30/lessons/164673

## 문제 요약

2022년 10월에 작성된 게시글의 제목, 게시글 ID, 댓글 ID, 댓글 작성자 ID, 댓글 내용, 댓글 작성일을 출력한다. 댓글 작성일 오름차순으로 정렬하고, 작성일이 같으면 게시글 제목 오름차순으로 정렬한다. 작성일은 `YYYY-MM-DD` 형식(예: `2022-10-02`)이어야 한다. 프로그래머스 MySQL 기준이다.

### USED_GOODS_BOARD (게시글)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| BOARD_ID | VARCHAR(5) | X | 게시글 ID |
| WRITER_ID | VARCHAR(50) | X | 게시글 작성자 ID |
| TITLE | VARCHAR(100) | X | 게시글 제목 |
| CONTENTS | VARCHAR(1000) | X | 게시글 내용 |
| PRICE | NUMBER | X | 가격 |
| CREATED_DATE | DATE | X | 게시글 작성일 |
| STATUS | VARCHAR(10) | X | 거래 상태 |
| VIEWS | NUMBER | X | 조회수 |

### USED_GOODS_REPLY (댓글)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| REPLY_ID | VARCHAR(10) | X | 댓글 ID |
| BOARD_ID | VARCHAR(5) | X | 댓글이 달린 게시글 ID |
| WRITER_ID | VARCHAR(50) | X | 댓글 작성자 ID |
| CONTENTS | VARCHAR(1000) | O | 댓글 내용 |
| CREATED_DATE | DATE | X | 댓글 작성일 |

`BOARD_ID`, `WRITER_ID`, `CONTENTS`, `CREATED_DATE`가 양쪽 테이블에 모두 있다. 어느 테이블의 컬럼인지 구분하는 것이 이 문제의 핵심이다.

| 용도 | 사용할 컬럼 |
| --- | --- |
| 조인 | `B.BOARD_ID = R.BOARD_ID` |
| 2022년 10월 조건 | `B.CREATED_DATE` (게시글) |
| 출력 | `B.TITLE`, `B.BOARD_ID`, `R.REPLY_ID`, `R.WRITER_ID`, `R.CONTENTS`, `R.CREATED_DATE` |
| 정렬 | `R.CREATED_DATE ASC`, `B.TITLE ASC` |

예시 데이터의 기대 결과는 다음과 같다.

| TITLE | BOARD_ID | REPLY_ID | WRITER_ID | CONTENTS | CREATED_DATE |
| --- | --- | --- | --- | --- | --- |
| 반려견 배변패드 팝니다 | B0001 | R000000001 | s2s2123 | 구매하겠습니다. 쪽지 드립니다. | 2022-10-02 |
| 국내산 볶음참깨 | B0002 | R000000002 | hoho1112 | 쪽지 주세요. | 2022-10-03 |

## 정답

```sql
SELECT B.TITLE, B.BOARD_ID, R.REPLY_ID, R.WRITER_ID, R.CONTENTS,
       DATE_FORMAT(R.CREATED_DATE, '%Y-%m-%d') AS CREATED_DATE
FROM USED_GOODS_BOARD B
JOIN USED_GOODS_REPLY R ON B.BOARD_ID = R.BOARD_ID
WHERE B.CREATED_DATE >= '2022-10-01'
  AND B.CREATED_DATE <  '2022-11-01'
ORDER BY R.CREATED_DATE ASC, B.TITLE ASC;
```

`JOIN`은 `INNER JOIN`과 같다. 조인 조건은 `ON`에, 필터 조건은 `WHERE`에 나눠 쓴다. `FROM A, B WHERE ...` 형태의 콤마 조인은 조인 조건을 빠뜨려도 에러 없이 모든 조합이 조회되므로 쓰지 않는다.

양쪽 조인 컬럼명이 같으면 `ON B.BOARD_ID = R.BOARD_ID`를 `USING (BOARD_ID)`로 줄여 쓸 수 있다.

### 자주 틀리는 포인트

- 2022년 10월 조건은 댓글이 아니라 **게시글** 작성일에 건다. `R.CREATED_DATE`에 걸면 10월 게시글에 11월에 달린 댓글이 빠지고, 9월 게시글에 10월에 달린 댓글이 포함된다. 예시 데이터로는 결과가 같아서 실수를 알아채기 어렵다.
- 출력하는 `WRITER_ID`, `CONTENTS`, `CREATED_DATE`는 모두 **댓글** 쪽이다.
- 양쪽에 있는 컬럼을 별칭 없이 `WHERE`나 `SELECT`에 쓰면 `Column 'CREATED_DATE' in where clause is ambiguous` 같은 에러가 난다.
- `LEFT JOIN`을 쓰면 댓글이 없는 게시글까지 댓글 컬럼이 NULL인 채로 조회된다. 예시에서는 B0003, B0004, B0005가 추가되어 오답이다.
- `MONTH(B.CREATED_DATE) = 10`만 쓰면 다른 해의 10월도 포함된다. 연도 조건도 함께 건다.

## 핵심 문법 정리

### "2022년 10월" 조건을 거는 방법

| 방법 | 인덱스 사용 | 비고 |
| --- | --- | --- |
| `>= '2022-10-01' AND < '2022-11-01'` | O | DATETIME에서도 안전, 권장 |
| `BETWEEN '2022-10-01' AND '2022-10-31'` | O | DATE 컬럼에서만 안전 |
| `DATE_FORMAT(CREATED_DATE, '%Y-%m') = '2022-10'` | X | 짧고 직관적 |
| `YEAR(CREATED_DATE) = 2022 AND MONTH(CREATED_DATE) = 10` | X | 조건 두 개 필요 |
| `CREATED_DATE LIKE '2022-10%'` | X | MySQL 암묵 변환에 의존 |

"매년 3월"과 달리 "2022년 10월"은 연속된 범위이므로 범위 조건으로 바꿔 인덱스를 쓸 수 있다.

### INNER JOIN과 LEFT JOIN

| 종류 | 조회되는 행 | 쓰는 경우 |
| --- | --- | --- |
| `INNER JOIN` | 양쪽에 모두 있는 행 | 댓글이 있는 게시글만 필요할 때 |
| `LEFT JOIN` | 왼쪽 전체 + 짝이 없으면 NULL | 댓글이 없는 게시글도 필요할 때 |

게시글 하나에 댓글이 3개면 조인 결과도 3행이다. 게시글 제목이 반복되어 나오는 것은 정상이다.

### Oracle이라면

`DATE_FORMAT` 대신 `TO_CHAR(R.CREATED_DATE, 'YYYY-MM-DD')`를 쓰고, 날짜 리터럴은 `DATE '2022-10-01'`로 쓴다. Oracle은 테이블 별칭에 `AS`를 쓸 수 없으므로 `USED_GOODS_BOARD B`처럼 적는다.

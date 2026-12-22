# SQL 노트: 특정 세대의 대장균 찾기 (셀프 조인 두 번 + 재귀 CTE)
https://school.programmers.co.kr/learn/courses/30/lessons/301650

## 문제 요약

3세대 대장균의 ID를 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

예시 데이터를 세대별로 나누면 다음과 같다. 기대 결과는 6, 7이다.

| 세대 | 개체 (부모) |
| --- | --- |
| 1 | 1 (NULL), 2 (NULL) |
| 2 | 3 (1), 4 (2), 5 (2) |
| 3 | 6 (4), 7 (3) |
| 4 | 8 (6) |

## 정답 2가지

### 1) 셀프 조인 두 번 — 조부모까지 올라가기

```sql
SELECT C.ID
FROM ECOLI_DATA C
JOIN ECOLI_DATA P ON C.PARENT_ID = P.ID
JOIN ECOLI_DATA PP ON P.PARENT_ID = PP.ID
WHERE PP.PARENT_ID IS NULL
ORDER BY C.ID ASC;
```

자식(`C`) → 부모(`P`) → 조부모(`PP`)를 한 행에 붙인다. 조부모의 `PARENT_ID`가 NULL이면 조부모가 1세대이므로 자식은 3세대다.

### 2) 재귀 CTE — 1세대부터 내려가며 세대 번호 매기기

```sql
WITH RECURSIVE GENERATIONS AS (
    -- 시작: 1세대
    SELECT ID, 1 AS GENERATION
    FROM ECOLI_DATA
    WHERE PARENT_ID IS NULL

    UNION ALL

    -- 반복: 앞에서 찾은 개체의 자식
    SELECT C.ID, G.GENERATION + 1
    FROM ECOLI_DATA C
    JOIN GENERATIONS G ON C.PARENT_ID = G.ID
)
SELECT ID
FROM GENERATIONS
WHERE GENERATION = 3
ORDER BY ID ASC;
```

### 자주 틀리는 포인트

- 1번에서 `WHERE PP.PARENT_ID IS NULL`을 빼면 조부모가 있는 모든 개체, 즉 **3세대 이상**이 나온다. 예시에서는 4세대인 ID 8도 포함된다.
- 1번에서 `LEFT JOIN`을 쓰면 안 된다. 부모나 조부모가 없는 1, 2세대도 `PP.PARENT_ID`가 NULL이 되어 결과에 섞인다.
- NULL은 `= NULL`이 아니라 `IS NULL`로 비교한다.
- 2번에서 `RECURSIVE`를 빼면 자기 자신을 참조할 수 없어 에러가 난다.

## 두 가지 방법 비교

| 방법 | 세대가 바뀌면 | 어울리는 경우 |
| --- | --- | --- |
| 셀프 조인 | `JOIN`을 세대 수에 맞춰 추가해야 함 | 깊이가 얕고 고정되어 있을 때 |
| 재귀 CTE | 숫자만 바꾸면 됨 | 깊이가 깊거나 정해지지 않았을 때, 세대 번호도 출력할 때 |

## 핵심 문법: 재귀 CTE

CTE는 `WITH 이름 AS (쿼리)`로 만드는, 이름 붙인 임시 결과다. `RECURSIVE`를 붙이면 자기 자신을 참조할 수 있다.

```sql
WITH RECURSIVE 이름 AS (
    시작 쿼리        -- 한 번만 실행
    UNION ALL
    반복 쿼리        -- 직전 단계에서 나온 행으로 다시 실행
)
SELECT ... FROM 이름;
```

예시 데이터에서는 다음 순서로 실행된다.

| 단계 | 새로 추가되는 행 | GENERATION |
| --- | --- | --- |
| 시작 | 1, 2 | 1 |
| 반복 1 | 3, 4, 5 | 2 |
| 반복 2 | 6, 7 | 3 |
| 반복 3 | 8 | 4 |
| 반복 4 | 없음 → 종료 | - |

- 반복 쿼리가 새 행을 만들지 못하면 끝난다.
- 조직도, 카테고리, 댓글과 대댓글처럼 부모 ID로 이어진 계층 데이터에 자주 쓴다.
- MySQL에서는 8.0부터 지원한다.

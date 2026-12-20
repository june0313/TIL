# SQL 노트: 멸종위기의 대장균 찾기 (재귀 CTE + 자식이 없는 행 찾기)
https://school.programmers.co.kr/learn/courses/30/lessons/301651

## 문제 요약

세대별로 자식이 없는 개체의 수(`COUNT`)와 세대(`GENERATION`)를 세대 오름차순으로 출력한다. 모든 세대에는 자식이 없는 개체가 적어도 하나 있다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

예시 데이터를 세대별로 나누면 다음과 같다. `COUNT`와 `GENERATION`이 기대 결과다.

| GENERATION | 개체 (부모) | 자식이 없는 개체 | COUNT |
| --- | --- | --- | --- |
| 1 | 1 (NULL), 2 (NULL) | 1 | 1 |
| 2 | 3 (2), 4 (2), 5 (2) | 3, 5 | 2 |
| 3 | 6 (4), 7 (4) | 7 | 1 |
| 4 | 8 (6) | 8 | 1 |

## 정답 2가지

두 풀이 모두 재귀 CTE로 세대 번호를 매긴 뒤, 자식이 없는 개체만 남겨 세대별로 센다. 자식이 없는 개체를 찾는 방법만 다르다.

### 1) LEFT JOIN + IS NULL

```sql
WITH RECURSIVE GENERATIONS AS (
    SELECT ID, 1 AS GENERATION
    FROM ECOLI_DATA
    WHERE PARENT_ID IS NULL

    UNION ALL

    SELECT C.ID, G.GENERATION + 1
    FROM ECOLI_DATA C
    JOIN GENERATIONS G ON C.PARENT_ID = G.ID
)
SELECT COUNT(*) AS COUNT, G.GENERATION
FROM GENERATIONS G
LEFT JOIN ECOLI_DATA C ON G.ID = C.PARENT_ID
WHERE C.ID IS NULL
GROUP BY G.GENERATION
ORDER BY G.GENERATION ASC;
```

자식을 붙여보고, 붙은 자식이 없는 행만 남긴다.

### 2) NOT EXISTS

CTE는 1번과 같고 마지막 `SELECT`만 다르다.

```sql
SELECT COUNT(*) AS COUNT, G.GENERATION
FROM GENERATIONS G
WHERE NOT EXISTS (
    SELECT 1
    FROM ECOLI_DATA C
    WHERE C.PARENT_ID = G.ID
)
GROUP BY G.GENERATION
ORDER BY G.GENERATION ASC;
```

"나를 부모로 둔 개체가 없다"를 그대로 옮긴 조건이다.

### 자주 틀리는 포인트

- `NOT IN (SELECT PARENT_ID FROM ECOLI_DATA)`로 쓰면 **한 행도 나오지 않는다**. 최초 개체의 `PARENT_ID`가 NULL이기 때문이다. `NOT IN`을 쓰려면 서브쿼리에 `WHERE PARENT_ID IS NOT NULL`을 넣는다.
- 1번에서 `COUNT(C.ID)`로 세면 모두 0이 된다. 남은 행은 `C.ID`가 전부 NULL이므로 `COUNT(*)`로 센다.
- 1번에서 `LEFT JOIN` 대신 `JOIN`을 쓰면 자식이 없는 개체가 먼저 사라져 결과가 비어 버린다.
- 자식이 없다는 조건을 재귀 쿼리 안에 넣으면 다음 세대로 내려갈 수 없다. 세대 번호를 모두 매긴 뒤 바깥에서 거른다.

## 두 가지 방법 비교

| 방법 | 자식이 여러 개일 때 | 한 줄 평 |
| --- | --- | --- |
| LEFT JOIN + IS NULL | 행이 늘어나지만 `IS NULL`로 모두 걸러짐 | `JOIN`에 익숙하면 떠올리기 쉬움 |
| NOT EXISTS | 행이 늘어나지 않음 | 조건의 의도가 그대로 드러남 |

## 핵심 문법: 짝이 없는 행 찾기

다른 테이블에 짝이 **없는** 행을 찾는 것을 안티 조인(Anti Join)이라고 한다. 주문한 적 없는 회원, 댓글이 없는 게시글을 찾을 때도 같은 패턴을 쓴다.

```sql
FROM A
LEFT JOIN B ON A.ID = B.A_ID
WHERE B.ID IS NULL
```

- `IS NULL`은 원래 NULL이 될 수 없는 컬럼(보통 `B`의 기본 키)으로 검사한다. NULL을 허용하는 컬럼으로 검사하면 짝이 있는데 값만 NULL인 행도 섞인다.

재귀 CTE의 동작 순서는 [특정 세대의 대장균 찾기](SELECT-특정-세대-대장균-조회.md) 노트에 정리했다.

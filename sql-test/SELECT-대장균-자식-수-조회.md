# SQL 노트: 대장균들의 자식의 수 구하기 (셀프 LEFT JOIN + COUNT)
https://school.programmers.co.kr/learn/courses/30/lessons/299305

## 문제 요약

ECOLI_DATA 테이블에서 대장균 개체의 ID와 자식의 수(`CHILD_COUNT`)를 ID 오름차순으로 출력한다. 자식이 없으면 0으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

풀이에 필요한 세 가지 조건은 다음과 같다.

1. 같은 테이블을 부모(`P`)와 자식(`C`) 역할로 나눠 연결: `P.ID = C.PARENT_ID`
2. 자식이 없는 개체도 0으로 출력: `LEFT JOIN` + `COUNT(C.ID)`
3. `ORDER BY ID ASC`

예시 데이터의 관계와 기대 결과는 다음과 같다.

| ID | PARENT_ID | 자식 | CHILD_COUNT |
| --- | --- | --- | --- |
| 1 | NULL | 3 | 1 |
| 2 | NULL | 4, 5 | 2 |
| 3 | 1 | 없음 | 0 |
| 4 | 2 | 6 | 1 |
| 5 | 2 | 없음 | 0 |
| 6 | 4 | 없음 | 0 |

실제로 출력하는 컬럼은 `ID`, `CHILD_COUNT` 두 개다.

## 정답 2가지

### 1) 셀프 LEFT JOIN — 가장 기본

```sql
SELECT P.ID, COUNT(C.ID) AS CHILD_COUNT
FROM ECOLI_DATA P
LEFT JOIN ECOLI_DATA C ON P.ID = C.PARENT_ID
GROUP BY P.ID
ORDER BY P.ID ASC;
```

부모를 기준으로 자식을 붙인 뒤 부모별로 센다. `LEFT JOIN`과 `LEFT OUTER JOIN`은 같다.

### 2) SELECT 절 서브쿼리 — 행마다 자식 세기

```sql
SELECT P.ID,
       (SELECT COUNT(*)
        FROM ECOLI_DATA C
        WHERE C.PARENT_ID = P.ID) AS CHILD_COUNT
FROM ECOLI_DATA P
ORDER BY P.ID ASC;
```

"각 개체마다 나를 부모로 가진 행을 센다"는 뜻이 그대로 드러난다. 일치하는 행이 없으면 `COUNT(*)`가 0을 반환하므로 NULL 처리가 필요 없다.

### 자주 틀리는 포인트

- 1번에서 `COUNT(*)`를 쓰면 자식이 없는 개체도 1로 나온다. `LEFT JOIN`은 짝이 없어도 부모 행을 1개 남기기 때문이다. 자식 쪽 컬럼인 `COUNT(C.ID)`로 세어야 NULL이 제외되어 0이 된다.
- `INNER JOIN`을 쓰면 자식이 없는 개체가 결과에서 아예 빠진다.
- `GROUP BY`를 썼다고 정렬된다고 가정하지 않는다. MySQL 8.0부터는 `GROUP BY`가 정렬을 해주지 않으므로 `ORDER BY`를 반드시 쓴다.
- `ON P.PARENT_ID = C.ID`로 쓰면 방향이 반대가 되어 자식이 아니라 부모를 센다.

## 두 가지 방법 비교

| 방법 | 자식 정보 여러 개 집계 | 인덱스 없을 때 | 한 줄 평 |
| --- | --- | --- | --- |
| LEFT JOIN + GROUP BY | 한 번에 가능 (`COUNT`, `MAX` 등) | 상대적으로 유리 | 코테·실무 기본값 |
| SELECT 절 서브쿼리 | 집계마다 서브쿼리 추가 | 행마다 반복 조회해서 느림 | 값 하나만 필요할 때 간결함 |

## 핵심 문법: 셀프 조인과 LEFT JOIN

조인만 한 중간 결과를 보면 `COUNT(C.ID)`를 써야 하는 이유가 보인다.

| P.ID | C.ID |
| --- | --- |
| 1 | 3 |
| 2 | 4 |
| 2 | 5 |
| 3 | NULL |
| 4 | 6 |
| 5 | NULL |
| 6 | NULL |

| 표현 | ID 2 | ID 3 |
| --- | --- | --- |
| `COUNT(*)` | 2 | **1** (잘못된 값) |
| `COUNT(C.ID)` | 2 | 0 |

"0건도 포함해서 세기"는 **`LEFT JOIN` + `COUNT(오른쪽 테이블의 컬럼)`** 이 기본 패턴이다. 이때 세는 컬럼은 ID처럼 원래 NULL이 없는 컬럼을 쓴다.

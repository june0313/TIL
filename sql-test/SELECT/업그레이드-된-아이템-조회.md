# SQL 노트: 업그레이드 된 아이템 구하기 (서브쿼리 IN + 부모-자식 JOIN)
https://school.programmers.co.kr/learn/courses/30/lessons/273711

## 문제 요약

희귀도가 `'RARE'`인 아이템들의 다음 업그레이드 아이템을 모두 찾아 아이템 ID, 아이템 이름, 희귀도를 아이템 ID 내림차순으로 출력한다. 프로그래머스 MySQL 기준이다.

### ITEM_INFO (아이템 정보)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ITEM_ID | INTEGER | X | 아이템 ID |
| ITEM_NAME | VARCHAR(N) | X | 아이템 이름 |
| RARITY | INTEGER | X | 희귀도 (문제에는 INTEGER로 적혀 있지만 실제 값은 `'RARE'` 같은 문자열) |
| PRICE | INTEGER | X | 가격 |

### ITEM_TREE (아이템 관계)

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ITEM_ID | INTEGER | X | 아이템 ID |
| PARENT_ITEM_ID | INTEGER | O | 부모 아이템 ID (루트 아이템은 NULL) |

`A → B`로 업그레이드되면 A가 부모, B가 자식이다. 아이템마다 부모는 하나뿐이지만, 한 부모가 여러 자식을 가질 수 있다.

문제를 세 단계로 나누면 다음과 같다.

1. `RARITY = 'RARE'`인 아이템을 찾는다. (부모)
2. ITEM_TREE에서 그 아이템을 `PARENT_ITEM_ID`로 가진 아이템을 찾는다. (자식)
3. 자식의 이름과 희귀도를 ITEM_INFO에서 조회한다.

예시 데이터의 기대 결과는 다음과 같다.

| ITEM_ID | ITEM_NAME | RARITY |
| --- | --- | --- |
| 4 | ITEM_E | RARE |
| 3 | ITEM_D | RARE |
| 2 | ITEM_C | LEGEND |
| 1 | ITEM_B | RARE |

ITEM_A(0)는 RARE지만 부모가 없는 루트라서, 업그레이드된 아이템이 아니므로 빠진다.

## 정답 2가지

### 1) 서브쿼리 IN — 단계별로 풀기

```sql
SELECT ITEM_ID, ITEM_NAME, RARITY
FROM ITEM_INFO
WHERE ITEM_ID IN (
    SELECT ITEM_ID
    FROM ITEM_TREE
    WHERE PARENT_ITEM_ID IN (
        SELECT ITEM_ID
        FROM ITEM_INFO
        WHERE RARITY = 'RARE'
    )
)
ORDER BY ITEM_ID DESC;
```

안쪽부터 읽으면 문제를 나눈 단계와 순서가 같다. RARE 아이템 → 그 자식의 ID → 자식의 정보 순이다.

### 2) JOIN — 부모와 자식을 한 번에 연결

```sql
SELECT C.ITEM_ID, C.ITEM_NAME, C.RARITY
FROM ITEM_TREE T
JOIN ITEM_INFO P ON T.PARENT_ITEM_ID = P.ITEM_ID
JOIN ITEM_INFO C ON T.ITEM_ID = C.ITEM_ID
WHERE P.RARITY = 'RARE'
ORDER BY C.ITEM_ID DESC;
```

ITEM_INFO를 부모(`P`)와 자식(`C`) 역할로 두 번 조인한다. 부모의 이름이나 희귀도까지 함께 출력해야 할 때는 이 방법을 쓴다.

### 자주 틀리는 포인트

- `RARITY = 'RARE'`는 **부모**에 거는 조건이다. 자식에 걸면 `LEGEND`인 ITEM_C가 빠진다.
- 출력하는 것은 RARE 아이템이 아니라 그 **다음 업그레이드** 아이템이다.
- "다음 업그레이드"는 바로 아래 자식만 뜻한다. 손자는 그 부모가 RARE일 때만 나온다. ITEM_D와 ITEM_E는 부모인 ITEM_B도 RARE라서 나온 것이다.
- 서브쿼리 결과가 여러 행이면 `=`가 아니라 `IN`을 쓴다. `=`를 쓰면 `Subquery returns more than 1 row` 에러가 난다.

## 두 가지 방법 비교

| 방법 | 읽기 쉬움 | 부모 정보 출력 | 중복 행 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| 서브쿼리 IN | 단계별로 읽힘 | 불가 | 생기지 않음 | 한쪽 테이블의 정보만 필요할 때 |
| JOIN | 별칭 역할을 알아야 함 | 가능 | 관계에 따라 생길 수 있음 | 양쪽 정보가 모두 필요할 때 |

이 문제는 아이템마다 부모가 하나뿐이라 `JOIN`을 써도 중복이 생기지 않는다. 부모가 여럿일 수 있다면 `DISTINCT`가 필요하다.

성능은 큰 차이가 없는 경우가 많다. MySQL은 5.6부터 `IN (서브쿼리)`를 세미 조인으로 바꿔 최적화한다.

## 핵심 문법 정리

### 부모-자식 관계 읽기

| 찾는 것 | 조건 |
| --- | --- |
| X의 자식 | `PARENT_ITEM_ID = X` |
| X의 부모 | `ITEM_ID = X`인 행의 `PARENT_ITEM_ID` |
| 루트 | `PARENT_ITEM_ID IS NULL` |

모든 단계의 자손이 필요하면 재귀 CTE(`WITH RECURSIVE`, MySQL 8.0 이상)를 쓴다.

### NOT IN과 NULL

"더 이상 업그레이드할 수 없는 아이템"처럼 자식이 없는 행을 찾을 때는 NULL을 조심한다.

```sql
SELECT ITEM_ID
FROM ITEM_INFO
WHERE ITEM_ID NOT IN (
    SELECT PARENT_ITEM_ID
    FROM ITEM_TREE
    WHERE PARENT_ITEM_ID IS NOT NULL
);
```

`IS NOT NULL`을 빼면 루트의 NULL이 목록에 섞여 결과가 항상 0건이 된다. `IN`은 목록에 NULL이 있어도 일치하는 값을 정상적으로 찾는다.

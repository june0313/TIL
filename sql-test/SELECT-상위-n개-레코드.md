# SQL 노트: 상위 n개 레코드 (ORDER BY + LIMIT)
https://school.programmers.co.kr/learn/courses/30/lessons/59405

## 문제 요약

ANIMAL_INS 테이블에서 동물 보호소에 가장 먼저 들어온 동물의 이름을 조회한다. 가장 먼저 들어온 동물은 한 마리만 있다고 보장된다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ANIMAL_ID | VARCHAR(N) | X | 동물 ID |
| ANIMAL_TYPE | VARCHAR(N) | X | 생물 종 |
| DATETIME | DATETIME | X | 보호 시작일 |
| INTAKE_CONDITION | VARCHAR(N) | X | 보호 시작 시 상태 |
| NAME | VARCHAR(N) | O | 이름 |
| SEX_UPON_INTAKE | VARCHAR(N) | X | 성별 및 중성화 여부 |

풀이에 필요한 두 가지 조건은 다음과 같다.

1. 보호 시작일이 빠른 순으로 정렬: `ORDER BY DATETIME ASC`
2. 첫 번째 행만 남기기: `LIMIT 1`

예시 데이터의 기대 결과는 다음과 같다.

| NAME |
| --- |
| Jack |

## 정답 2가지 (쉬운 순서)

### 1) ORDER BY + LIMIT — 가장 직관적

```sql
SELECT NAME
FROM ANIMAL_INS
ORDER BY DATETIME ASC
LIMIT 1;
```

정렬한 뒤 위에서 1행만 가져온다. `LIMIT n`으로 바꾸면 상위 n개를 조회할 수 있다.

### 2) MIN() 서브쿼리 — 동점까지 모두 조회

```sql
SELECT NAME
FROM ANIMAL_INS
WHERE DATETIME = (SELECT MIN(DATETIME) FROM ANIMAL_INS);
```

가장 빠른 시각을 먼저 구하고, 그 시각에 들어온 동물을 찾는다. 같은 시각에 들어온 동물이 여러 마리면 모두 조회된다.

### 자주 틀리는 포인트

- `SELECT NAME, MIN(DATETIME) FROM ANIMAL_INS`는 틀린 쿼리다. 가장 빠른 시각과 그 동물의 이름이 짝지어지지 않으며, `ONLY_FULL_GROUP_BY` 모드에서는 에러가 난다.
- `WHERE DATETIME = MIN(DATETIME)`은 에러다. `WHERE`에는 집계 함수를 바로 쓸 수 없으므로 서브쿼리로 구한다.
- `ORDER BY` 없이 `LIMIT 1`만 쓰면 어떤 행이 나올지 보장되지 않는다.
- 가장 "먼저"는 `ASC`, 가장 "최근"은 `DESC`다.

## 두 가지 방법 비교

| 방법 | 코테 속도 | 동점일 때 | 상위 n개 조회 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| ORDER BY + LIMIT | 가장 빠름 | 1행만 | `LIMIT n` | 코테 기본값 |
| MIN() 서브쿼리 | 보통 | 모두 조회 | 어려움 | 동점을 모두 포함해야 할 때 |

이 문제는 한 마리만 있다고 보장하므로 1번이 가장 무난하다. `DATETIME`에 인덱스가 있으면 두 방법 모두 전체를 정렬하거나 훑지 않아도 된다.

## 핵심 문법: LIMIT

| 표현 | 의미 |
| --- | --- |
| `LIMIT 3` | 처음 3행 |
| `LIMIT 3 OFFSET 5` | 5행을 건너뛰고 3행 (6~8번째) |
| `LIMIT 5, 3` | 위와 같음 (`LIMIT 건너뛸 수, 가져올 수`) |

- `LIMIT`은 `ORDER BY`까지 끝난 뒤 마지막에 적용된다.
- `OFFSET`이 크면 건너뛸 행도 모두 읽어야 해서 느려진다. 뒤쪽 페이지를 조회할 때는 `WHERE ID > 마지막 ID` 방식(커서 페이징)이 유리하다.

### Oracle이라면

`LIMIT`이 없으므로 12c 이상에서는 `FETCH FIRST 1 ROWS ONLY`를 쓴다.

```sql
SELECT NAME
FROM ANIMAL_INS
ORDER BY DATETIME ASC
FETCH FIRST 1 ROWS ONLY;
```

그보다 낮은 버전은 `ROWNUM`을 쓴다. `ROWNUM`은 정렬 전에 매겨지므로, 정렬한 서브쿼리를 감싼 뒤 바깥에서 `WHERE ROWNUM = 1`로 거른다.

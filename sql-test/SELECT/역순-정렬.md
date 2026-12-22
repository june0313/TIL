# SQL 노트: 역순 정렬하기 (ORDER BY DESC)
https://school.programmers.co.kr/learn/courses/30/lessons/59035

## 문제 요약

ANIMAL_INS 테이블에서 동물 보호소에 들어온 모든 동물의 이름과 보호 시작일을 `ANIMAL_ID` 역순으로 조회한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ANIMAL_ID | VARCHAR(N) | X | 동물 ID |
| ANIMAL_TYPE | VARCHAR(N) | X | 생물 종 |
| DATETIME | DATETIME | X | 보호 시작일 |
| INTAKE_CONDITION | VARCHAR(N) | X | 보호 시작 시 상태 |
| NAME | VARCHAR(N) | O | 이름 |
| SEX_UPON_INTAKE | VARCHAR(N) | X | 성별 및 중성화 여부 |

풀이에 필요한 두 가지 조건은 다음과 같다.

1. `NAME`, `DATETIME`만 출력 (`WHERE` 없음)
2. `ORDER BY ANIMAL_ID DESC`

기대 결과의 일부는 다음과 같다.

| NAME | DATETIME |
| --- | --- |
| Rocky | 2016-06-07 09:17:00 |
| Shelly | 2015-01-29 15:01:00 |
| Benji | 2016-04-19 13:28:00 |

## 정답

```sql
SELECT NAME, DATETIME
FROM ANIMAL_INS
ORDER BY ANIMAL_ID DESC;
```

정렬 기준인 `ANIMAL_ID`는 출력하지 않는다.

### 자주 틀리는 포인트

- `DESC`를 빼면 기본값인 `ASC`(오름차순)로 정렬된다.
- 정렬 기준은 `NAME`이나 `DATETIME`이 아니라 `ANIMAL_ID`다. 결과에 보이는 컬럼만 보고 정렬 기준을 정하지 않는다.
- 정렬에 썼다고 `ANIMAL_ID`까지 출력하면 오답이다.

## 핵심 문법: SELECT에 없는 컬럼으로 정렬하기

`ORDER BY`에는 `SELECT`에 없는 컬럼도 쓸 수 있다. 단, 다음 경우에는 제한된다.

| 경우 | `SELECT`에 없는 컬럼으로 정렬 | 이유 |
| --- | --- | --- |
| 일반 조회 | 가능 | 원래 행의 값을 알 수 있음 |
| `SELECT DISTINCT` | 불가 | 중복을 합친 뒤에는 어느 행의 값인지 정할 수 없음 |
| `GROUP BY` | 그룹 기준 컬럼이나 집계 함수만 가능 | 그룹 안에 값이 여러 개일 수 있음 |
| `UNION` | 불가 | 합친 결과의 컬럼만 쓸 수 있음 |

MySQL에서 `DISTINCT`와 `GROUP BY`의 제한은 `ONLY_FULL_GROUP_BY` 모드(5.7부터 기본값)일 때 적용된다.

### Oracle이라면

정답 쿼리를 그대로 쓸 수 있다.

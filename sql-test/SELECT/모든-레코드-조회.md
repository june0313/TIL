# SQL 노트: 모든 레코드 조회하기 (SELECT + ORDER BY)
https://school.programmers.co.kr/learn/courses/30/lessons/59034

## 문제 요약

ANIMAL_INS 테이블에서 동물 보호소에 들어온 모든 동물의 정보를 `ANIMAL_ID`순으로 조회한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ANIMAL_ID | VARCHAR(N) | X | 동물 ID |
| ANIMAL_TYPE | VARCHAR(N) | X | 생물 종 |
| DATETIME | DATETIME | X | 보호 시작일 |
| INTAKE_CONDITION | VARCHAR(N) | X | 보호 시작 시 상태 |
| NAME | VARCHAR(N) | O | 이름 |
| SEX_UPON_INTAKE | VARCHAR(N) | X | 성별 및 중성화 여부 |

풀이에 필요한 두 가지 조건은 다음과 같다.

1. 모든 행, 모든 컬럼 조회 (`WHERE` 없음)
2. `ORDER BY ANIMAL_ID ASC`

기대 결과의 일부는 다음과 같다.

| ANIMAL_ID | ANIMAL_TYPE | DATETIME | INTAKE_CONDITION | NAME | SEX_UPON_INTAKE |
| --- | --- | --- | --- | --- | --- |
| A349996 | Cat | 2018-01-22 14:32:00 | Normal | Sugar | Neutered Male |
| A350276 | Cat | 2017-08-13 13:50:00 | Normal | Jewel | Spayed Female |

## 정답 2가지 (쉬운 순서)

### 1) SELECT * — 코테에서 가장 빠름

```sql
SELECT *
FROM ANIMAL_INS
ORDER BY ANIMAL_ID;
```

모든 컬럼을 테이블에 정의된 순서대로 조회한다. 모든 컬럼이 필요한 문제에서만 쓴다.

### 2) 컬럼 직접 나열 — 실무 권장

```sql
SELECT ANIMAL_ID, ANIMAL_TYPE, DATETIME, INTAKE_CONDITION, NAME, SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID ASC;
```

필요한 컬럼과 순서가 쿼리에 드러난다. 테이블에 컬럼이 추가되어도 결과가 바뀌지 않는다.

### 자주 틀리는 포인트

- `ORDER BY`를 빼면 순서가 보장되지 않는다. 우연히 ID순으로 나오더라도 반드시 명시한다.
- 컬럼을 직접 나열할 때는 빠뜨린 컬럼이나 오타가 없는지 확인한다.

## 두 가지 방법 비교

| 방법 | 코테 속도 | 컬럼 추가 시 결과 | 커버링 인덱스 활용 | 한 줄 평 |
| --- | --- | --- | --- | --- |
| SELECT * | 가장 빠름 | 바뀜 | 어려움 | 모든 컬럼이 필요한 코테용 |
| 컬럼 나열 | 보통 | 그대로 | 가능 | 실무 기본값 |

코테에서는 1번을 쓰고, 실무에서는 2번을 쓴다.

## 핵심 문법: ORDER BY

- `ASC`(오름차순)가 기본값이라 생략할 수 있다. 내림차순은 `DESC`를 반드시 쓴다.
- 문자열은 앞 글자부터 차례로 비교한다. 그래서 자릿수가 다르면 `'A10'`이 `'A9'`보다 앞에 온다.

### Oracle이라면

두 쿼리 모두 그대로 쓸 수 있다.

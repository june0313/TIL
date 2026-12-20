# SQL 노트: 대장균의 크기에 따라 분류하기 1 (CASE WHEN 구간 분류)
https://school.programmers.co.kr/learn/courses/30/lessons/299307

## 문제 요약

ECOLI_DATA 테이블에서 개체의 크기를 세 구간으로 분류해 ID와 분류(`SIZE`)를 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

| 크기 | 분류 |
| --- | --- |
| 100 이하 | LOW |
| 100 초과 1000 이하 | MEDIUM |
| 1000 초과 | HIGH |

예시 데이터(크기 17, 150, 4000)의 기대 결과는 다음과 같다.

| ID | SIZE |
| --- | --- |
| 1 | LOW |
| 2 | MEDIUM |
| 3 | HIGH |

## 정답

```sql
SELECT ID,
       CASE
           WHEN SIZE_OF_COLONY <= 100 THEN 'LOW'
           WHEN SIZE_OF_COLONY <= 1000 THEN 'MEDIUM'
           ELSE 'HIGH'
       END AS SIZE
FROM ECOLI_DATA
ORDER BY ID ASC;
```

`CASE`는 위에서부터 차례로 검사하고, 처음 참이 된 조건의 값을 반환한 뒤 끝난다. 두 번째 조건까지 왔다면 이미 100 초과이므로 `SIZE_OF_COLONY > 100`을 다시 쓸 필요가 없다.

### 자주 틀리는 포인트

- 조건의 순서를 바꾸면 안 된다. `<= 1000`을 먼저 쓰면 크기가 17인 개체도 `MEDIUM`이 되고 `LOW`는 나오지 않는다.
- "이하"는 `<=`, "미만"은 `<`다. 100과 1000은 각각 아래쪽 구간에 포함된다.
- `WHEN 100 < SIZE_OF_COLONY <= 1000`처럼 쓰면 안 된다. `(100 < SIZE_OF_COLONY) <= 1000`으로 해석되어 에러 없이 항상 참이 된다. `AND`나 `BETWEEN`을 쓴다.
- `END`를 빠뜨리면 문법 에러가 난다.
- `ELSE`를 빼면 어느 조건에도 맞지 않는 행은 NULL이 된다.

## 핵심 문법: CASE

### 두 가지 형태

| 형태 | 예 | 쓰는 경우 |
| --- | --- | --- |
| 검색형 | `CASE WHEN SIZE_OF_COLONY <= 100 THEN 'LOW' ... END` | 범위, 여러 컬럼, `IS NULL` 비교 |
| 단순형 | `CASE GENDER WHEN 0 THEN '남자' WHEN 1 THEN '여자' END` | 한 컬럼을 `=`로만 비교 |

### CASE를 쓸 수 있는 위치

`CASE`는 값을 반환하는 식이므로 컬럼을 쓸 수 있는 곳이면 대부분 쓸 수 있다.

```sql
-- 조건별로 나눠서 세기
SELECT SUM(CASE WHEN SIZE_OF_COLONY <= 100 THEN 1 ELSE 0 END) AS LOW_COUNT
FROM ECOLI_DATA;

-- 원하는 순서로 정렬하기
ORDER BY CASE SIZE WHEN 'HIGH' THEN 1 WHEN 'MEDIUM' THEN 2 ELSE 3 END;
```

분기가 두 개뿐이면 MySQL의 `IF(조건, 참, 거짓)`이 더 짧다. 세 개 이상이면 `IF`를 중첩하기보다 `CASE`를 쓴다.

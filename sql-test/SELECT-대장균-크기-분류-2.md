# SQL 노트: 대장균의 크기에 따라 분류하기 2 (NTILE 윈도우 함수)
https://school.programmers.co.kr/learn/courses/30/lessons/301649

## 문제 요약

대장균을 크기가 큰 순서로 4등분해 ID와 분류(`COLONY_NAME`)를 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

| 상위 비율 | 분류 | 예시의 개체 (크기) |
| --- | --- | --- |
| 0% ~ 25% | CRITICAL | ID 6 (101), ID 7 (101) |
| 26% ~ 50% | HIGH | ID 3 (100), ID 5 (17) |
| 51% ~ 75% | MEDIUM | ID 4 (16), ID 1 (10) |
| 76% ~ 100% | LOW | ID 2 (2), ID 8 (1) |

문제에서 두 가지를 보장한다.

- 총 데이터의 수는 4의 배수다. → 네 그룹의 크기가 똑같다.
- 같은 크기의 개체가 서로 다른 이름으로 분류되는 경우는 없다. → 동점 처리를 신경 쓰지 않아도 된다.

## 정답 2가지

### 1) NTILE — 4등분해서 그룹 번호 매기기

```sql
SELECT ID,
       CASE NTILE(4) OVER (ORDER BY SIZE_OF_COLONY DESC)
           WHEN 1 THEN 'CRITICAL'
           WHEN 2 THEN 'HIGH'
           WHEN 3 THEN 'MEDIUM'
           ELSE 'LOW'
       END AS COLONY_NAME
FROM ECOLI_DATA
ORDER BY ID ASC;
```

같은 값을 1, 2, 3과 `=`로 비교하므로 단순형 `CASE`를 쓰면 `NTILE`을 한 번만 적으면 된다.

### 2) PERCENT_RANK — 상위 비율로 비교하기

```sql
SELECT ID,
       CASE
           WHEN SIZE_RANK <= 0.25 THEN 'CRITICAL'
           WHEN SIZE_RANK <= 0.5 THEN 'HIGH'
           WHEN SIZE_RANK <= 0.75 THEN 'MEDIUM'
           ELSE 'LOW'
       END AS COLONY_NAME
FROM (
    SELECT ID, PERCENT_RANK() OVER (ORDER BY SIZE_OF_COLONY DESC) AS SIZE_RANK
    FROM ECOLI_DATA
) R
ORDER BY ID ASC;
```

범위 비교라 단순형 `CASE`를 쓸 수 없다. 서브쿼리에서 비율을 먼저 구해 반복을 피한다.

### 자주 틀리는 포인트

- `OVER` 안에서 `DESC`를 빼면 가장 작은 개체가 `CRITICAL`이 된다.
- `OVER` 안의 `ORDER BY`는 그룹을 나누는 기준일 뿐이다. 결과를 정렬하는 `ORDER BY ID`는 맨 끝에 따로 쓴다.
- 윈도우 함수는 `WHERE`에 쓸 수 없다. `CRITICAL`만 걸러내려면 서브쿼리로 감싼 뒤 바깥에서 조건을 건다.

## 두 가지 방법 비교

| 방법 | 나누는 기준 | 동점 | 어울리는 경우 |
| --- | --- | --- | --- |
| `NTILE(4)` | 행의 개수 | 같은 값도 다른 그룹으로 갈릴 수 있음 | 똑같은 크기로 N등분할 때 |
| `PERCENT_RANK()` | 순위의 비율 | 같은 값은 항상 같은 그룹 | 상위 10%, 30%처럼 구간이 고르지 않을 때 |

## 핵심 문법: 순위 윈도우 함수

모두 `함수() OVER (ORDER BY 컬럼)` 형태로 쓰며, 행을 합치지 않고 각 행에 값을 붙인다.

| 함수 | 반환하는 값 | 101, 101, 100, 17의 결과 (내림차순) |
| --- | --- | --- |
| `ROW_NUMBER()` | 동점이어도 다른 번호 | 1, 2, 3, 4 |
| `RANK()` | 동점은 같은 순위, 다음 순위는 건너뜀 | 1, 1, 3, 4 |
| `DENSE_RANK()` | 동점은 같은 순위, 건너뛰지 않음 | 1, 1, 2, 3 |
| `PERCENT_RANK()` | (순위 - 1) / (전체 행 수 - 1) | 0, 0, 0.67, 1 |
| `NTILE(2)` | 2등분한 그룹 번호 | 1, 1, 2, 2 |

- 행 수가 나누어떨어지지 않으면 `NTILE`은 앞 그룹부터 한 행씩 더 준다. 10행을 `NTILE(4)`로 나누면 3, 3, 2, 2행이 된다.
- `OVER (PARTITION BY 컬럼 ORDER BY 컬럼)`으로 쓰면 그룹마다 순위를 따로 매긴다.
- MySQL에서 윈도우 함수는 8.0부터 지원한다.

고정된 크기 기준으로 나누는 문제는 [대장균의 크기에 따라 분류하기 1](SELECT-대장균-크기-분류-1.md) 노트에 정리했다.

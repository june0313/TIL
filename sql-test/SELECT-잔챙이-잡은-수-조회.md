# SQL 노트: 잔챙이 잡은 수 구하기 (COUNT + IS NULL)
https://school.programmers.co.kr/learn/courses/30/lessons/293258

## 문제 요약

FISH_INFO 테이블에서 길이가 10cm 이하인 물고기의 수를 `FISH_COUNT`라는 이름으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 잡은 물고기 ID |
| FISH_TYPE | INTEGER | X | 물고기 종류 (숫자) |
| LENGTH | FLOAT | O | 길이 (cm), **10cm 이하이면 NULL** |
| TIME | DATE | X | 잡은 날짜 |

10cm 이하인 물고기는 길이가 숫자로 저장되지 않고 NULL로 저장된다. 따라서 "10cm 이하"는 `LENGTH IS NULL`로 바꿔서 풀어야 한다.

예시 데이터에서는 ID가 4, 5인 물고기가 해당한다.

| FISH_COUNT |
| --- |
| 2 |

## 정답

```sql
SELECT COUNT(*) AS FISH_COUNT
FROM FISH_INFO
WHERE LENGTH IS NULL;
```

### 자주 틀리는 포인트

- `WHERE LENGTH <= 10`은 0을 출력한다. 10cm 이하는 NULL로 저장되어 있고, NULL과의 비교는 참이 되지 않는다.
- `WHERE LENGTH = NULL`도 0을 출력한다. NULL은 `IS NULL`로 비교한다.
- `COUNT(LENGTH)`로 세면 0이 나온다. `COUNT(컬럼)`은 NULL을 세지 않는데, `WHERE`에서 남긴 행의 `LENGTH`가 모두 NULL이기 때문이다.

## 핵심 문법: COUNT와 NULL

예시 데이터(6행 중 2행이 NULL)로 비교하면 다음과 같다.

| 표현 | 결과 | 의미 |
| --- | --- | --- |
| `COUNT(*)` | 6 | 전체 행 수 |
| `COUNT(LENGTH)` | 4 | NULL이 아닌 행 수 |
| `COUNT(*) - COUNT(LENGTH)` | 2 | NULL인 행 수 |

NULL인 행 수와 전체 행 수를 한 번에 출력해야 하면 `WHERE`로 거르지 않고 마지막 방법을 쓴다.

### NULL의 의미는 문제마다 다르다

| 문제 | NULL의 의미 |
| --- | --- |
| 이번 문제의 `LENGTH` | 10cm 이하 |
| 12세 이하 환자의 `TLNO` | 전화번호 없음 |
| 업그레이드 된 아이템의 `PARENT_ITEM_ID` | 부모가 없는 루트 |

컬럼 설명에서 NULL이 언제 들어가는지 먼저 확인한다. 평균처럼 길이를 계산에 써야 하는 문제라면 `IFNULL(LENGTH, 10)`처럼 문제에서 정한 값으로 바꿔서 쓴다.

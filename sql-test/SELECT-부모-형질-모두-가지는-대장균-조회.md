# SQL 노트: 부모의 형질을 모두 가지는 대장균 찾기 (셀프 조인 + 비트 연산 &)
https://school.programmers.co.kr/learn/courses/30/lessons/301647

## 문제 요약

부모의 형질을 모두 가진 대장균의 ID, 형질(`GENOTYPE`), 부모의 형질(`PARENT_GENOTYPE`)을 ID 오름차순으로 출력한다. 프로그래머스 MySQL 기준이다.

| 컬럼 | 타입 | NULL 허용 | 설명 |
| --- | --- | --- | --- |
| ID | INTEGER | X | 개체 ID |
| PARENT_ID | INTEGER | O | 부모 개체 ID (최초 개체는 NULL) |
| SIZE_OF_COLONY | INTEGER | X | 개체 크기 |
| DIFFERENTIATION_DATE | DATE | X | 분화된 날짜 |
| GENOTYPE | INTEGER | X | 형질 |

예시 데이터를 부모와 함께 보면 다음과 같다. `조건 만족`이 O인 행이 기대 결과다.

| ID | PARENT_ID | GENOTYPE | PARENT_GENOTYPE | 조건 만족 |
| --- | --- | --- | --- | --- |
| 1 | NULL | 1 (0001) | - | X (부모 없음) |
| 2 | 1 | 1 (0001) | 1 (0001) | O |
| 3 | 1 | 3 (0011) | 1 (0001) | O |
| 4 | 2 | 2 (0010) | 1 (0001) | X |
| 5 | 4 | 8 (1000) | 2 (0010) | X |
| 6 | 3 | 5 (0101) | 3 (0011) | X |
| 7 | 2 | 5 (0101) | 1 (0001) | O |
| 8 | 6 | 13 (1101) | 5 (0101) | O |

## 정답

```sql
SELECT C.ID, C.GENOTYPE, P.GENOTYPE AS PARENT_GENOTYPE
FROM ECOLI_DATA C
JOIN ECOLI_DATA P ON C.PARENT_ID = P.ID
WHERE C.GENOTYPE & P.GENOTYPE = P.GENOTYPE
ORDER BY C.ID ASC;
```

- 같은 테이블을 자식(`C`)과 부모(`P`)로 나눠 조인하면 한 행에서 두 형질을 비교할 수 있다.
- `자식 & 부모`는 둘 다 가진 형질만 남긴다. 그 값이 부모의 형질과 같으면 부모의 형질이 빠짐없이 자식에게 있다는 뜻이다.
- 최초 개체는 `PARENT_ID`가 NULL이라 `JOIN`에서 자동으로 제외된다.

### 자주 틀리는 포인트

- `C.GENOTYPE & P.GENOTYPE > 0`은 **하나라도** 겹치는 개체를 찾는다. 예시에서는 2번 형질을 물려받지 않은 ID 6까지 나온다.
- `= C.GENOTYPE`으로 비교하면 방향이 반대가 된다. 자식의 형질이 모두 부모에게 있는지 검사하므로 예시에서는 ID 2만 나온다.
- `C.GENOTYPE = P.GENOTYPE`으로 비교하면 부모에게 없는 형질을 더 가진 자식이 빠진다.
- 조인 조건의 방향은 `C.PARENT_ID = P.ID`다. 반대로 쓰면 자식과 부모가 뒤바뀐다.

## 핵심 문법: &로 포함 관계 검사하기

| 찾는 조건 | 표현 |
| --- | --- |
| B의 형질을 A가 모두 가짐 | `A & B = B` |
| A와 B가 하나라도 겹침 | `A & B > 0` |
| A와 B가 전혀 겹치지 않음 | `A & B = 0` |

`=` 오른쪽에는 **모두 들어 있어야 하는 쪽**을 쓴다.

ID 8과 ID 6을 부모와 비교하면 다음과 같다.

| ID | 자식 & 부모 | 결과 | 부모와 같은가 |
| --- | --- | --- | --- |
| 8 | 1101 & 0101 | 0101 | O |
| 6 | 0101 & 0011 | 0001 | X (2번 형질이 없음) |

고정된 비트값과 비교하는 패턴은 [특정 형질을 가지는 대장균 찾기](SELECT-특정-형질-대장균-조회.md) 노트에 정리했다.

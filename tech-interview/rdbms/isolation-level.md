# 격리수준 (Isolation Level)

## 예상 질문

### Q1. 트랜잭션 격리 수준의 종류는 무엇이 있나요?

트랜잭션의 격리 수준은 네가지가 있습니다.

- **READ UNCOMMITTED**는 커밋되지 않은 데이터도 읽을 수 있습니다.
- **READ COMMITTED**는 커밋이 완료된 데이터만 읽습니다.
- **REPEATABLE READ**는 트랜잭션의 첫 조회 시점까지 커밋된 데이터만 읽습니다.
- **SERIALIZABLE**은 모든 읽기와 쓰기에 Lock을 걸어 트랜잭션을 순차적으로 실행합니다. 모든 이상현상을 방지하지만, 동시성이 가장 낮습니다.

---

### Q2. 트랜잭션 격리 수준에 따라 나타날 수 있는 문제(Dirty Read, Non-Repeatable Read, Phantom Read)를 설명해주세요.

**Dirty Read**는 다른 트랜잭션에서 처리한 작업이 아직 커밋되지 않았음에도 데이터를 볼 수 있는 현상으로, READ UNCOMMITTED 격리 수준에서 발생합니다.

**Non-Repeatable Read**는 하나의 트랜잭션 내에서 동일한 `SELECT`쿼리를 실행했을 때 결과가 달라지는 현상으로 READ COMMITTED 격리 수준에서 발생합니다.

**Phantom Read**는 `SELECT ... FOR UPDATE` 같은 잠금 읽기 시 다른 트랜잭션이 INSERT한 레코드가 보였다 안보였다 하는 현상으로, InnoDB의 REPEATABLE READ에서 발생합니다.

---

### Q3. 트랜잭션 격리 수준에 따라 나타날 수 있는 문제는 어떻게 해결하나요?

기본적으로 각 문제를 방지하는 격리 수준을 선택해 해결하며, InnoDB는 이를 Undo 영역, 스냅샷, 잠금으로 구현합니다.

**Dirty Read**는 READ COMMITTED 이상에서 해결됩니다. InnoDB는 다른 트랜잭션이 변경 중인 데이터 대신, Undo 영역을 이용해 마지막으로 커밋된 데이터를 읽습니다.

**Non-Repeatable Read**는 REPEATABLE READ 이상에서 해결됩니다. InnoDB의 REPEATABLE READ는 트랜잭션의 첫 조회 시점에 만든 스냅샷을 계속 사용하므로, 그 이후 다른 트랜잭션이 커밋한 변경은 보이지 않습니다.

**Phantom Read**는 SERIALIZABLE에서 해결됩니다. 다만 InnoDB는 REPEATABLE READ에서도 대부분 방지할 수 있습니다. 일반 `SELECT`만 사용하면 **MVCC** 스냅샷을 읽으므로 발생하지 않습니다. 하지만 일반 `SELECT` 이후 `SELECT ... FOR UPDATE`를 실행하면 최신 레코드를 읽으므로 새로 추가된 로우가 보일 수 있습니다. 이때는 처음부터 잠금 읽기를 사용해 넥스트 키 락으로 다른 트랜잭션의 `INSERT`를 막습니다.

---

### Q4. MVCC란 무엇이고 왜 사용하나요?

**MVCC**(Multi Version Concurrency Control, 다중 버전 동시성 제어)란 하나의 레코드에 대해 여러 버전을 동시에 관리하는 방식입니다. InnoDB는 `UPDATE`나 `DELETE` 시 변경되기 전의 데이터를 Undo 영역에 보관하여 이를 구현합니다.

MVCC를 사용하는 이유는 **Lock을 사용하지 않고 읽기 작업을 수행**하기 위해서입니다. 일반 `SELECT`는 다른 트랜잭션이 변경 중인 레코드도 기다리지 않고 스냅샷 시점에 맞는 버전을 읽습니다. 읽기와 쓰기가 서로를 막지 않으므로 동시성이 크게 향상됩니다. 단, 쓰기 작업끼리는 여전히 Lock이 필요합니다.

스냅샷을 만드는 시점은 격리 수준에 따라 다릅니다. READ COMMITTED는 `SELECT`마다 새로 만들고, REPEATABLE READ는 첫 조회 시점에 만든 스냅샷을 계속 사용합니다. 그래서 REPEATABLE READ에서는 **Non-Repeatable Read**가 발생하지 않습니다.

---

### Q5. 왜 InnoDB는 REPEATABLE READ 만으로도 Phantom Read를 해결할 수 있나요?

InnoDB는 읽기 방식에 따라 **MVCC**와 **넥스트 키 락**을 사용해 REPEATABLE READ에서도 Phantom Read를 대부분 방지합니다.

**일반 `SELECT`** 는 MVCC로 방지합니다. 트랜잭션의 첫 조회 시점에 만든 스냅샷을 계속 사용하므로, 이후 다른 트랜잭션이 새로운 레코드를 `INSERT`하고 커밋해도 조회 결과에 나타나지 않습니다.

**`SELECT ... FOR UPDATE` 같은 잠금 읽기**는 넥스트 키 락으로 방지합니다. 넥스트 키 락은 레코드 자체를 잠그는 레코드 락과 레코드 사이의 간격을 잠그는 갭 락을 합친 것입니다. 조회한 범위에 새로운 레코드가 들어올 공간까지 잠그므로, 다른 트랜잭션의 `INSERT`는 잠금이 풀릴 때까지 대기합니다.

다만 완전히 해결되는 것은 아닙니다. 일반 `SELECT` 이후에 잠금 읽기를 실행하면 스냅샷이 아닌 최신 데이터를 읽으므로, 그 사이 커밋된 레코드가 보일 수 있습니다. 이를 막으려면 처음부터 잠금 읽기를 사용하거나 SERIALIZABLE 격리 수준을 사용해야 합니다.

---

## 개념 정리

### 격리 수준이란?
- 여러 트랜잭션이 동시에 실행될 때 다른 트랜잭션의 변경 내용을 어디까지 볼 수 있는지 결정하는 수준
- ACID 중 **Isolation(격리성)** 을 어느 정도까지 보장할지 선택하는 설정이다.
- 격리 수준이 높을수록 정합성은 강해지고, 일반적으로 동시성은 낮아진다.
- 같은 이름의 격리 수준이라도 DBMS마다 구현 방식과 실제 동작이 다를 수 있다.

### 이상 현상

#### Dirty Read
- 다른 트랜잭션이 아직 커밋하지 않은 데이터를 읽는 현상
- 변경한 트랜잭션이 롤백되면 실제로는 존재한 적 없는 데이터를 읽은 셈이 된다.
- 예: A가 잔액을 100 → 50으로 변경(커밋 전) → B가 50을 조회 → A가 롤백 → B는 잘못된 값 50으로 로직을 수행

#### Non-Repeatable Read
- 한 트랜잭션 안에서 같은 레코드를 다시 조회했을 때 값이 달라지거나 레코드가 사라지는 현상
- 두 조회 사이에 다른 트랜잭션이 `UPDATE`/`DELETE` 후 커밋하면 발생한다.
- 예: B가 잔액 100을 조회 → A가 50으로 변경 후 커밋 → B가 다시 조회하면 50

#### Phantom Read
- 한 트랜잭션 안에서 같은 조건으로 다시 조회했을 때 이전에 없던 레코드가 나타나는 현상
- 두 조회 사이에 다른 트랜잭션이 조건에 맞는 레코드를 `INSERT` 후 커밋하면 발생한다.
- 예: B가 `age >= 20` 조건으로 3건을 조회 → A가 `age = 25`인 레코드를 추가 후 커밋 → B가 다시 조회하면 4건

### 격리 수준별 특징 (InnoDB 기준)

#### READ UNCOMMITTED
- 커밋되지 않은 데이터도 읽을 수 있다.
- 세 가지 이상 현상이 모두 발생할 수 있어 실무에서는 거의 사용하지 않는다.

#### READ COMMITTED
- 커밋이 완료된 데이터만 읽는다.
- `SELECT`를 실행할 때마다 새로운 스냅샷을 만든다. 따라서 조회 사이에 다른 트랜잭션이 커밋하면 결과가 달라질 수 있다.
- Oracle, PostgreSQL, SQL Server의 기본 격리 수준이다.

#### REPEATABLE READ
- 트랜잭션 내에서 같은 데이터를 반복 조회해도 같은 결과를 보장한다.
- 첫 번째 일반 `SELECT`에서 만든 스냅샷을 트랜잭션이 끝날 때까지 사용한다.
- 단, 자기 트랜잭션에서 변경한 내용은 커밋 전이라도 조회된다.
- MySQL InnoDB의 기본 격리 수준이다.

#### SERIALIZABLE
- 트랜잭션을 순차적으로 실행한 것과 같은 결과를 보장한다.
- `autocommit`이 꺼져 있거나 명시적으로 시작한 트랜잭션에서는 일반 `SELECT`도 `SELECT ... FOR SHARE`처럼 공유 잠금을 건다.
- 이상 현상을 모두 방지하지만 잠금 대기와 데드락이 늘어나 동시성이 가장 낮다.

### 격리 수준과 이상 현상

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | O | O | O |
| READ COMMITTED | X | O | O |
| REPEATABLE READ | X | X | O (InnoDB는 잠금 읽기에서만) |
| SERIALIZABLE | X | X | X |

### MVCC (Multi Version Concurrency Control)
- 하나의 레코드에 대해 여러 버전을 동시에 관리하는 방식 (다중 버전 동시성 제어)
- 잠금 없이 읽기 작업을 수행해 동시성을 높이기 위해 사용한다.
- 일반 `SELECT`와 쓰기 작업은 서로를 막지 않는다. 단, 쓰기 작업끼리는 여전히 잠금이 필요하다.

#### InnoDB의 동작 방식
- `UPDATE`/`DELETE` 시 변경 전 데이터를 `Undo Log`에 보관한다.
- 각 레코드는 마지막으로 변경한 트랜잭션 ID와 이전 버전을 가리키는 포인터를 가진다.
- 조회할 때 최신 버전이 스냅샷 시점에 보이면 안 되는 버전이면, 포인터를 따라가며 볼 수 있는 버전을 찾는다.
- 예: 잔액 100 → A가 50으로 변경(커밋 전) → B가 조회하면 기다리지 않고 `Undo Log`를 이용해 100을 읽음

#### 격리 수준별 MVCC 사용
| 격리 수준 | 일반 `SELECT`가 읽는 데이터 |
|---|---|
| READ UNCOMMITTED | 커밋 여부와 관계없이 최신 버전 |
| READ COMMITTED | `SELECT`마다 새로 만든 스냅샷 |
| REPEATABLE READ | 첫 조회 시점에 만든 스냅샷 |
| SERIALIZABLE | 공유 잠금을 걸고 최신 커밋 데이터 (`autocommit`이 꺼져 있거나 명시적으로 시작한 트랜잭션) |

#### 단점
- 이전 버전을 보관할 저장 공간과 더 이상 필요 없는 버전을 정리하는 작업(Purge)이 필요하다.
- 트랜잭션이 길어지면 오래된 버전을 정리하지 못해 `Undo Log`가 커지고, 거슬러 올라갈 버전이 많아져 조회가 느려질 수 있다.
- 따라서 트랜잭션은 가능한 한 짧게 유지하는 것이 좋다.

### InnoDB의 읽기 방식

#### 일반 읽기 (Consistent Read)
- 일반 `SELECT`는 **MVCC**를 이용해 잠금 없이 스냅샷을 읽는다.
- 레코드가 변경되면 이전 버전을 `Undo Log`로 복원해 스냅샷 시점에 맞는 값을 읽는다.
- REPEATABLE READ에서는 같은 스냅샷을 계속 사용하므로 일반 `SELECT`만 반복하면 Phantom Read가 발생하지 않는다.

#### 잠금 읽기 (Locking Read)
- `SELECT` 끝에 `FOR UPDATE`나 `FOR SHARE`를 붙이면 스냅샷이 아닌 최신 커밋 데이터를 읽고 잠금을 건다.
- REPEATABLE READ에서 범위를 잠금 읽기하면 **Next-Key Lock**(레코드 락 + 갭 락)으로 다른 트랜잭션의 `INSERT`를 막는다.
- 재고 확인 후 차감처럼 조회한 결과를 바탕으로 데이터를 변경할 때 사용한다. 단순 조회는 일반 `SELECT`로 충분하다.

| 구문 | 잠금 종류 | 용도 |
|---|---|---|
| `FOR UPDATE` | 배타 잠금 | 조회한 데이터를 수정할 때 |
| `FOR SHARE` | 공유 잠금 | 수정하지 않고 다른 트랜잭션의 변경만 막을 때 |

##### 사용 시 주의할 점
- 잠금은 커밋이나 롤백 때 풀리므로 트랜잭션 안에서 사용해야 한다.
- 조건 컬럼에 인덱스가 없으면 테이블 전체를 스캔하면서 사실상 모든 레코드를 잠근다.
- 다른 트랜잭션이 대기해야 하므로 동시성이 떨어지고 데드락 가능성이 커진다.

### 넥스트 키 락 (Next-Key Lock)
- **레코드 락**과 그 레코드 바로 앞 간격에 대한 **갭 락**을 합친 잠금
- 조회한 범위의 기존 레코드 변경과 새로운 레코드의 `INSERT`를 함께 막아 Phantom Read를 방지한다.
- InnoDB의 REPEATABLE READ에서는 잠금 읽기, `UPDATE`, `DELETE`로 범위를 검색할 때 기본으로 사용된다.
- InnoDB의 잠금은 테이블의 행이 아닌 **인덱스 레코드**에 걸린다.

| 잠금 | 잠그는 대상 | 막는 작업 |
|---|---|---|
| 레코드 락 (Record Lock) | 인덱스 레코드 | 해당 레코드의 `UPDATE`/`DELETE` |
| 갭 락 (Gap Lock) | 인덱스 레코드 사이의 간격 | 해당 간격으로의 `INSERT` |
| 넥스트 키 락 (Next-Key Lock) | 레코드 + 바로 앞 간격 | 위의 두 작업 모두 |

#### 잠금 범위 예시
- `age`에 유니크하지 않은 인덱스가 있고 값이 10, 20, 30인 경우, 넥스트 키 락의 단위는 다음과 같다. (`(`는 미포함, `]`는 포함)

```
(-∞, 10]  (10, 20]  (20, 30]  (30, +∞)
```

```sql
SELECT * FROM users WHERE age >= 20 FOR UPDATE;
```

- `(10, 20]`, `(20, 30]`, `(30, +∞)` 구간을 잠근다.
- `age = 25`, `age = 40`인 레코드의 `INSERT`는 대기한다.
- `age = 15`는 조건에 맞지 않지만 `(10, 20]` 구간에 속하므로 함께 대기한다. 이처럼 조건보다 넓은 범위가 잠길 수 있다.

#### 조건에 따른 잠금 (REPEATABLE READ 기준)
- 유니크 인덱스의 모든 컬럼을 동등 조건으로 조회해 레코드가 1건 있으면 레코드 락만 건다. 예: `WHERE id = 1`
- 조회한 레코드가 없으면 그 값이 들어갈 간격에 갭 락을 건다.
- 범위 조건이나 유니크하지 않은 인덱스로 조회하면 넥스트 키 락을 사용한다.

#### 주의할 점
- 갭 락끼리는 충돌하지 않는다. 두 트랜잭션이 같은 간격에 갭 락을 걸고 서로 `INSERT`를 시도하면 데드락이 발생할 수 있다.
- READ COMMITTED에서는 외래 키와 중복 키 검사를 제외하면 갭 락을 사용하지 않으므로, 잠금 읽기를 해도 Phantom Read가 발생할 수 있다.

### InnoDB REPEATABLE READ에서의 Phantom Read
- 트랜잭션 B가 `age >= 20` 조건으로 두 번 조회하고, 그 사이 트랜잭션 A가 `age = 25`인 레코드를 `INSERT`하는 상황

| B의 조회 방식 | A의 `INSERT` | B의 조회 결과 | Phantom Read |
|---|---|---|---|
| 일반 `SELECT` → 일반 `SELECT` | 성공 | 3건 → 3건 (같은 스냅샷) | X |
| 잠금 읽기 → 잠금 읽기 | B가 끝날 때까지 대기 | 3건 → 3건 (Next-Key Lock) | X |
| 일반 `SELECT` → 잠금 읽기 | 성공 | 3건 → 4건 (최신 데이터) | O |

- 일반 `SELECT`는 잠금을 걸지 않으므로, 이후에 잠금 읽기를 해도 이미 커밋된 `INSERT`는 막을 수 없다.
- 조회 결과를 바탕으로 변경까지 해야 한다면 처음부터 잠금 읽기를 사용한다.
- `UPDATE`/`DELETE`도 스냅샷이 아닌 최신 데이터를 대상으로 한다. A가 추가한 레코드를 B가 `UPDATE`하면 이후 일반 `SELECT`에서도 그 레코드가 보인다.

#### 발생하는 경우: 일반 `SELECT` 후 잠금 읽기
```sql
-- 트랜잭션 B (REPEATABLE READ)
START TRANSACTION;
SELECT * FROM users WHERE age >= 20;            -- 3건 (스냅샷 생성, 잠금 없음)

-- 이 시점에 트랜잭션 A가 age = 25인 레코드를 INSERT 후 커밋

SELECT * FROM users WHERE age >= 20;            -- 3건 (같은 스냅샷 사용)
SELECT * FROM users WHERE age >= 20 FOR UPDATE; -- 4건 (최신 데이터 조회)
COMMIT;
```

#### 방지하는 경우: 처음부터 잠금 읽기
```sql
-- 트랜잭션 B (REPEATABLE READ)
START TRANSACTION;
SELECT * FROM users WHERE age >= 20 FOR UPDATE; -- 3건 (범위 잠금)

-- 이 시점에 트랜잭션 A가 age = 25인 레코드를 INSERT하려 하면 대기

SELECT * FROM users WHERE age >= 20 FOR UPDATE; -- 3건
COMMIT;                                         -- 잠금 해제, A의 INSERT 실행
```

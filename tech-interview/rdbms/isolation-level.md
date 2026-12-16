# 격리수준 (Isolation Level)

## 예상 질문

### Q: 트랜잭션 격리 수준의 종류는 무엇이 있나요?

트랜잭션의 격리 수준은 네가지가 있습니다.

- **READ UNCOMMITTED**는 커밋되지 않은 데이터도 읽을 수 있습니다.
- **READ COMMITTED**는 커밋이 완료된 데이터만 읽습니다.
- **REPEATABLE READ**는 현재 트랜잭션이 생성되기 이전의 트랜잭션에서 커밋된 데이터만 읽습니다.
- **SERIALIZABLE**은 모든 읽기와 쓰기에 Lock을 걸어 트랜잭션을 순차적으로 실행합니다. 모든 이상현상을 방지하지만, 동시성이 가장 낮습니다.

### Q. 트랜잭션 격리 수준에 따라 나타날 수 있는 문제(Dirty Read, Non-Repeatable Read, Phantom Read)를 설명해주세요.

**Dirty Read**는 다른 트랜잭션에서 처리한 작업이 아직 커밋되지 않았음에도 데이터를 볼 수 있는 현상으로, READ UNCOMMITTED 격리 수준에서 발생합니다.

**Non-Repeatable Read**는 하나의 트랜잭션 내에서 동일한 `SELECT`쿼리를 실행했을 때 결과가 달라지는 현상으로 READ COMMITTED 격리 수준에서 발생합니다.

**Phantom Read**는 `SELECT ... FOR UPDATE` 같은 잠금 읽기 시 다른 트랜잭션이 INSERT한 레코드가 보였다 안보였다 하는 현상으로, InnoDB의 REPEATABLE READ에서 발생합니다.

## 개념 정리

### 격리 수준
- 여러 트랜잭션이 동시에 실행될 때 다른 트랜잭션의 변경 내용을 어디까지 볼 수 있는지 결정하는 수준
- 격리 수준이 높을수록 정합성은 강해지고 동시성은 낮아진다.
- **READ UNCOMMITTED**: 커밋되지 않은 데이터도 읽을 수 있다.
- **READ COMMITTED**: 커밋이 완료된 데이터만 읽는다.
- **REPEATABLE READ**: 트랜잭션 내에서 같은 데이터를 반복 조회해도 같은 결과를 보장한다. (MySQL InnoDB 기본값)
- **SERIALIZABLE**: 모든 읽기와 쓰기에 Lock을 걸어 트랜잭션을 순차적으로 실행한다.

### 이상 현상
- **Dirty Read**: 다른 트랜잭션이 아직 커밋하지 않은 데이터를 읽는 현상
- **Non-Repeatable Read**: 한 트랜잭션 안에서 같은 `SELECT`의 결과가 달라지는 현상
- **Phantom Read**: 한 트랜잭션 안에서 이전에 없던 레코드가 보였다 안 보였다 하는 현상

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | O | O | O |
| READ COMMITTED | X | O | O |
| REPEATABLE READ | X | X | O (InnoDB는 잠금 읽기에서만) |
| SERIALIZABLE | X | X | X |
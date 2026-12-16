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
TBD
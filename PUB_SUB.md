**- PUB_SUB 패턴을 구현할 경우 SUB단에서 `socket.subscribe("".getBytes());` 코드를 반드시 작성해야한다.**

- string을 보낼 때는 send 메소드가 오버로딩 되며, 따라서 매개변수 타입에 따라 알맞은 Send 메소드가 수행된다.
- 그러나 매개변수를 받을 때는 오버로딩이 불가하므로 `recvStr`메서드로 받아주어야 한다.
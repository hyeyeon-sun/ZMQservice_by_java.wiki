## python ZMQ poll vs java ZMQ poll
### poller의 필요성

- 폴링이란 ? 하나의 장치가 충돌 회피 또는 동기화 처리 목적으로 다른 장치(또는 프로그램)의 상태를 주기적으로 검사하여 일정한 조건을 만족할 때 송수신 등의 자료처리를 하는 방식을 말한다.

- 폴러의 필요성 : PUB-SUB 패턴으로 데이터를 계속 받는 client가 있다고 하자. 그런데 이때 제3의 노드가 중지 명령을 내리면 클라이언트들이 모두 종료되어야 하는 구조를 만든다고 가정해보자.

- 그럼 클라이언트 입장에서는 SUB를 하는 socket 하나, 제 3의 노드로 부터 중지 명령을 받는 PULL패턴 소켓이 하나, 총 두개의 소켓이 필요할 것이고, 소켓으로 데이터를 반복적으로 읽어야 하는 노드의 특성상 하나의 노드가 두개 이상의 소켓을 갖는 것은 문제가 없겠으나 두 노드를 동시에 대기할 수는 없고, 따라서 **각각을 별도의 스레드를 통해 처리해야할 것**이다. 

- **poller는 이를 가능하게 해준다. Poller에 두개 이상의 소켓을 등록해두면 poller는 각각의 소켓들로부터 입력을 감지해 (소켓, 이벤트)의 리스트를 리턴해준다. 이를 이용해 각각의 소켓을 동시에 수신하며 소켓별로 구분된 메시지를 얻을 수 있다.**

- 즉, poller는 기본적으로 하나의 노드가 두개 이상의 소켓을 사용할 때, 각각을 독립적으로 처리할 수 있도록 해주는 수단이며, 하나의 Poller에는 여러개의 Socket이 연결될 수 있다.

- 단일 소켓에 대한 역할은, 기본적으로 socket에 읽어올 메세지가 있는지 확인하고, 읽어올 메세지가 있다면 그것을 바로 반환하며 그렇지 않을 경우 timeout까지 기다리다가 결과를 반환한다.

### poller의 사용법
1. poller 객체를 생성한다. 주의할 것은 Poller는 ZMQ 컨텍스트로부터 생성하는 것이 아니라 `zmq.Poller`클래스의 생성자를 사용해야 한다는 것이다.

2. 생성된 Poller에 `register`메소드를 사용해 소켓을 등록한다. 이미 등록된 소켓은 `modify()`메소드를 사용해 변경할 수 있다.

3. `poll()`메소드를 호출한다. 이 메소드는 등록된 소켓 중 1개 이상의 소켓에서 지정한 이벤트가 발생하면 (소켓, 이벤트)의 튜플의 리스트를 리턴해준다.

4. 리턴받은 소켓에 따라 각각 처리를 해준다.

### python poll 메서드

* **class zmq.Poller** `poll(timeout: Optional[int] = None) -> List[Tuple[Any, int]]`
  * poller에 연결된 소켓 중 처리할 이벤트가 하나라도 있으면 즉시 값을 반환하고, 아무 이벤트가 없지만 타임아웃 밀리초가 모두 경과되었을 때도 값을 반환한다.
  * 매개변수 : timeout(int) 시간 제한을 나타내며, None이면 무한대로 기다림을 의미한다.
  * 리턴값 : (소켓, 이벤트)로 된 튜플을 반환한다. `events = dict(poller.poll())`명령어로도 호출할 수 있으며, 이 경우 (소켓 , 이벤트) 구조의 튜플로된 dictionary를 만들 수 있다.

* **class zmq.Socket** `poll(timeout=None, flags=PollEvent.PILLIN) -> int`
  * socket에 이벤트가 일어나면 알려준다. Poller 객체로는 여러개를 한번에 기다릴 수 있고, Socket의 메소드로는 하나를 기다릴 수 있다.
  * 파라미터 : timeout(int) - 이벤트를 얼마나 기다릴지 나타낸다. None일 경우 영원히 기다린다.
  * 리턴값 : event_mask - (POLLIN, POLLOUT)으로 구성된 event_mask를 반환한다. 이벤트 없이 타임아웃이 일어났으면 0를 반환한다.
  * 리턴 타입 : int

### java poll 메서드

* **Class ZPoller** `protected int poll(long timeout)`
  * timeout 값을 사용하여 폴링 호출을 실행한다.
  * 파라미터 : 시간제한을 나타내며, -1이면 이벤트가 발생할 때까지 무기한으로 기다리며, 0이면 즉시 반환된다. 그렇지 않을 경우 지정된 시간동안 대기하고, 시간이 됐을 때 값을 반환한다.
  * 리턴값 : poll()로 신호를 받은 객체의 수

## python ZMQ recv multipart vs java ZMQ recv multipart
### python recv multipart 메서드
* class zmq.Socket `recv_multipart(flags: int = 0, copy: bool = True, track: bool = False) -> Union[List[zmq.sugar.frame.Frame], List[bytes]]`
  * 리턴값 : 멀티파트 메시지의 프레임 목록을 return한다.



### java recv multipart 메서드
* ZMsg class : zmq 소켓을 통해 멀티파트 메시지를 보내고 받는 메서드를 제공한다.Zmsg 메시지는 0개 이상의 ZFrame 개체로 구성된다.

* class ZMsg `public static zMsg recvMsg(ZMQ.Socket socket)`
  * 소켓에서 메시지를 수신하고 ZMsg 개체를 반환하거나, recv가 중단된 경우에는 NULL을 반환한다. 
  * 입력값 : ZMQ.socket
  * 리턴값 : ZMsg 개체, 중단된 경우 null

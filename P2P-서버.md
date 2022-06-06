## get_local_ip 구현
### 사용된 메서드 모음(python)
* `socket.getsockname()`
  ```
  s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
  s.connect(('8.8.8.8', 80))
  ipAddress = s.getsockname()[0]
  ```
  * 상단의 코드처럼 socket을 생성한 후 아무곳이나 연결한다. 아무곳이 그래도 연결이 가능한 곳이어야 하니 구글의 DNS에 연결해본다(google이 망하지 않는 한 유지될 가능성이 높으므로..) port는 애초에 client 측이기에 아무 값이나 넣어도 상관 없다.
  * 연결된 이후에는 socket의 주소를 받아본다. ip와 port 번호가 넘어오며, 그 중에서 ip에 해당하는 0번 인덱스만 받아오면 된다.

- `socket.gethostbyname`
  ```
  except socket.error:
    try:
        return socket.gethostbyname(socket.gethostname())
    except socket.gaierror:
        return '127.0.0.1'
  ```
  * `socket.getsockname`을 사용하는 데 문제가 있을 경우 hostname을 ip address로 변환해주는 해당 함수를 사용한다. 이것 또한 에러가 발생한다면 그냥 '127.0.0.1'을 리턴한다.

## Thread 생성 메소드
### Python thread 생성
* class threading `Thread(target = None, args = ())``
  * 함수와 argument를 파라미터로 받아와 쓰레스에서 수행하도록 한다.
  * 파라미터 : target -> run으로 수행하고자 하는 함수
             args -> 함수의 파라미터, 튜플 형태로 전달한다.

### Java thread 생성 및 수행
* thread 클래스를 생성하고, run함수를 오버라이드 해서 thread를 수행할 수 있다.
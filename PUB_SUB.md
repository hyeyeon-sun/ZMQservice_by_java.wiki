## 사용된 메서드 설명
* `public boolean subscribe(byte[] topic)`, `public boolean subscribe(String)`

  * 파라미터 : byte[] 와 string 중 어떤 파라미터를 쓰냐에 따라 다른 메서드가 호출된다(오버로딩)
  * 기능 : sub socket에 필터를 걸어주는 역할을 하고, 빈 문자열을 파라미터로 넣으면 모든 수신 메세지를 구독한다.
  * subsocket을 이용하려면 반드시 해당 메서드로 소켓을 초기화 시켜주어야 한다.

* `public boolean send(byte[] data)`, `public boolean send(String)`
  * 파라미터 : byte[] 와 string 중 어떤 파라미터를 쓰냐에 따라 다른 메서드가 호출된다(오버로딩)
  * 기능 : message를 수신측에 보낸다.

* `public byte[] recv()`
  * 파라미터 : 없음
  * 반환값 : 받아온 메세지를 byte[]형태로 리턴
  * 기능 : 메세지를 받아와 리턴하는 역할을 하고, 에러가 발생하면 Null을 리턴한다.

* `public String recv()`
  * 파라미터 : 없음
  * 반환값 : 받아온 메세지를 String 형태로 리턴
  * 기능 : 메세지를 받아와 리턴하는 역할을 하고, 메세지가 없으면 Null을 리턴한다.
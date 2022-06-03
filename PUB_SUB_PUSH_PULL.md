# version 1
## 사용되는 메서드 설명 모음


## 에러와 해결 방안 모음

### 👿 client가 send와 Receive를 한번씩 하지 않고, send를 여러번 한뒤 Receive도 여러번 하는 문제
  * 해당 사진처럼 receive와 send를 각각 여러번 한다.
  * python의 Poll 대신 `getevent`메소드를 사용한 것에서 문제가 발생했을 가능성이 있음.
<img width="256" alt="image" src="https://user-images.githubusercontent.com/39080868/171809311-fd717668-7b03-43e5-9368-02efecbb8c99.png">




### 👿 poll내부에 지연시간을 설정할 수 없는 문제

```
            if(subscriber.getEvents() == 1){
                try {
                    Thread.sleep(1000);
                } catch(Exception e){

                }
                byte[] message = subscriber.recv();
                String s_message = new String(message);
                System.out.println("I: received message " + s_message);
```
* 상단의 코드처럼 Thread.sleep을 통해 임의로 지연시간을 주어야 한다.
  * 둘의 차이점 : 

# version 2
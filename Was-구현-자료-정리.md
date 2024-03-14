## 라이브러리 정리
(여기서 인용한 내용은 java 공식문서에서 발췌한 것이다)



```java
1) LoggerFactory.getLogger(WebServer.class) 
```


**"Find or create a logger for a named subsystem. If a logger has already been created with the given name it is returned. Otherwise a new logger is created."**


-getLogger(인자)에서 인자는 기록을 남기고자 하는 class의 이름인 거 같다. 왜 생성자를 안쓰고 getLogger를 쓰는지 궁금했는데, 특정 시스템에 대한 로그를 계속 남긴다고 생각하면 이해가 된다. 미리 만들어놓은 것을 계속 가져와서 쓰면 되는거고, 만약 생성돼있지 않으면 새로 만들어주는 기능까지 있다.



```java
2) if (args != null && args.length > 0) {
     return Integer.parseInt(args[0]);`
     }
     return DEFAULT_PORT;
```



-arg는 커맨드라인에 입력되는 명령어를 말한다.


The user enters command-line arguments when invoking the application and specifies them after the name of the class to be run. For example, suppose a Java application called Sort sorts lines in a file. To sort the data in a file named friends.txt, a user would enter:


java Sort friends.txt


When an application is launched, the runtime system passes the command-line arguments to the application's main method via an array of Strings. In the previous example, the command-line arguments passed to the Sort application in an array that contains a single String: "friends.txt".


이 부분의 설명을 보니 이해가 된다. 터미널에서 명령어로 자바를 실행시키고, 거기에 인자를 넣어주는 방식인 거 같다. 
이 라이브러리를 소켓을 생성할 때 사용하는데, 포트번호가 한줄 이상 입력되면 그 숫자를 소켓으로 만드는 것이라고 한다. 


Integer.parseInt를 쓰는 이유는 명령어 입력을 String으로 받기 때문이다. 


```java
3)        try (ServerSocket listenSocket = new ServerSocket(port)) {
            logger.info("Web Application Server started {} port.", port);

            // 클라이언트가 연결될때까지 대기한다.
            Socket connection;
            while ((connection = listenSocket.accept()) != null) {
                startThread(connection);
            }
        }
```


-A socket is an endpoint for communication between two machines.
(소켓은 두개의 기계간 커뮤니케이션의 엔드포인트라고 한다. 쉽게 생각하면, 메시지가 가고 오는 곳이라고 보면 될 듯하다.)

-이 소켓은 주로 Serversocket의 accept를 통해서 받는 거 같다. 

**accept()란?

Listens for a connection to be made to this socket and accepts it.
(연결이 오는 것을 기다리는 메서드, 리턴타입은 new Socket이다. 소켓을 반환하는 메서드)



**소켓에 대한 추가 공부를 위해서 baeldung의 아티클을 발췌한다.

(출처=[A Guide to Java Sockets](https://www.baeldung.com/a-guide-to-java-sockets))
-There are two communication protocols that we can use for socket programming: User Datagram Protocol (UDP) and Transfer Control Protocol (TCP).
(소켓에서는 TCP와 UDP방식을 쓴다)


-A socket is bound to a port number so that the transport layer can identify the application that data is destined to be sent to.
(소켓은 포트번호가 설정된다. 이 포트번호를 통해서 어떤 애플리케이션에 데이터가 전송돼야 하는지를 확인한다.)


-Usually, a server runs on a specific computer on the network and has a socket that’s bound to a specific port number.


```java
ServerSocket serverSocket = new ServerSocket(6666);
```


-The server just waits, listening to the socket for a client to make a connection request. This happens in the next step:
```java
Socket clientSocket = serverSocket.accept();
```


-When the server code encounters the accept method, it blocks until a client makes a connection request to it.
(실제로 디버깅을 해보면, accpet()메서드에서 딱 멈춘다. 입력값을 받으면 그 다음으로 넘어간다.


-Upon acceptance, the server gets a new socket, clientSocket, bound to the same local port, 6666, and also has its remote endpoint set to the address and port of the client.
(accpet가 되면, 새로운 포트가 생성된다. 6666에 바인딩되며, 클라이언트 측의 포트도 주소와 포트 번호를 갖고 있다.)


```java
PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);
BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
```


-Now the server is capable of exchanging messages with the client endlessly until the socket is closed with its streams.


-For every new client, the server needs a new socket returned by the accept call. We use the serverSocket to continue to listen for connection requests, while tending to the needs of the connected clients. 
(이 부분은 클라이언트마다 소켓이 새로 생성된다는 말 인거 같다. )


```java
Socket clientSocket = new Socket("127.0.0.1", 6666);
```

The above constructor only creates a new socket when the server has accepted the connection; otherwise, we’ll get a connection refused exception. 


-원래는 클라이언트의 소켓도 만들어주는 거 같다. 이번 미션에서는 클라이언트 소켓은 딱히 만들지 않은 듯하다.

![11111](https://github.com/horanga/CS-Interview-study/assets/148988364/b441fdbc-cf32-4770-8631-30209280e730)

이걸 보면, 서버가 연결을 accpet하면 새로운 소켓이 만들어진다고 한다(서버 소켓과 포트 번호 동일)
이 소켓은 listensocket에 들어오는 연결 요청을 계속해서 듣는 역할을 하면서 동시에 이미 연결된 클라이언트 소켓에서 오는 입력을 받는 역할을 한다.


*log의 레벨은 총 5개가 있다. (로그 추가로 더 공부할 것)
debug, info, warn, error, fatal
ALL < DEBUG < INFO < WARN < ERROR < FATAL < OFF


log 관련해서 추가로 볼 자료
https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaLogging.html


**4)public static Collection<User> findAll() {
        return users.values();
    }

-->맵은 values()로 Collections<타입>을 반환하는 것을 이번에 알게 됐다. 

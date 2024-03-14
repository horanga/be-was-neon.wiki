# 라이브러리 정리

**1) LoggerFactory.getLogger(WebServer.class)**


"Find or create a logger for a named subsystem. If a logger has already been created with the given name it is returned. Otherwise a new logger is created."(getlogger 공식문서 설명)

-getLogger(인자)에서 인자는 기록을 남기고자 하는 class의 이름인 거 같다. 왜 생성자를 안쓰고 getLogger를 쓰는지 궁금했는데, 특정 시스템에 대한 로그를 계속 남긴다고 생각하면 이해가 된다. 미리 만들어놓은 것을 계속 가져와서 쓰면 되는거고, 만약 생성돼있지 않으면 새로 만들어주는 기능까지 있다.

**2) if (args != null && args.length > 0) {**
            **return Integer.parseInt(args[0]);**
           **}**
        **return DEFAULT_PORT;**

-arg는 커맨드라인에 입력되는 명령어를 말한다.

The user enters command-line arguments when invoking the application and specifies them after the name of the class to be run. For example, suppose a Java application called Sort sorts lines in a file. To sort the data in a file named friends.txt, a user would enter:

java Sort friends.txt
When an application is launched, the runtime system passes the command-line arguments to the application's main method via an array of Strings. In the previous example, the command-line arguments passed to the Sort application in an array that contains a single String: "friends.txt".

이 부분의 설명을 보니 이해가 된다. 터미널에서 명령어로 자바를 실행시키고, 거기에 인자를 넣어주는 방식인 거 같다. 
이 라이브러리를 소켓을 생성할 때 사용하는데, 포트번호가 한줄 이상 입력되면 그 숫자를 소켓으로 만드는 것이라고 한다. 
Integer.parseInt를 쓰는 이유는 명령어 입력을 String으로 받기 때문이다. 


        


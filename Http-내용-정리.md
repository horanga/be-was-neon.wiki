## http 정리
(여기서 나오는 내용들은 java tutorial을 정리한 것이다.)
1)URI이란 Uniform Resource Locator의 줄임말이다. 인터넷에 있는 리소스(자원)에 대한 참조를 뜻한다. 클라이언트가 URL을 웹브라우저에 전송하면, 그 주소에 따라서 파일을 찾아주는 것이다.
(더 정확한 정의가 나오지만, 아직 제대로 이해를 못해서 문서를 읽어나가면서 정리할 예정)

URL은 크게 두 부분으로 나뉜다.

Protocol identifier: http://example.com에서 http가 프로토콜 식별자다.
Resource name: 리소스의 이름을 example.com.이다. 


리소스 이름은 대개 다음과 같은 요소들을 포함한다.
(1)호스트 네임
The name of the machine on which the resource lives.
(2)파일 이름
The pathname to the file on the machine.
(3) 포트 번호
The port number to which to connect (typically optional).
(4)레퍼런스
A reference to a named anchor within a resource that usually identifies a specific location within a file (typically optional).

많은 프로토콜에서 호스트 네임과 파일 이름이 요구되지만 포트번호와 레퍼런스는 선택적으로 넣을 수 있다. http에서는 네트워크의 서버(호스트 네임), 그 기계(machine)해당 문서로 가는 경로를 반드시 명시해주어야 한다. 

자바에서는 url을 다음과 같이 만들 수 있다.

```java

     URL url = new URL("http://example.com/");
   //절대 경로가 생성된다.
   
      URL myurl = new URL("http://example.com/pages/");
      URL page1URL = new URL(myurl, "page1.html");
      URL page2URL = new URL(myurl, "page2.html");
      
      //상대경로가 만들어진다. 
      
```

**URL(URL baseURL, String relativeURL)**

URL생성자에서 첫번째 인자는 베이스 URL이다. 두번째 인자는 첫번째 베이스 URL을 기준으로 나머지 주소를 명시한다.

URL 클래스에는 다른 생성자도 있다. URL을 나타내는 String은 없지만, URL의 각각 구성요소들을 갖고 있을 떄 슬 수 있다.

```java
new URL("http", "example.com", "/pages/page1.html");

new URL("http://example.com/pages/page1.html");

위 두개는 같은 URL을 가리킨다.

```


(2)URL에 특수문자가 들어가면 인코딩 과정이 필요하다. 


```java
    public static void main(String[] args) throws URISyntaxException {
        URI uri = new URI("http://example.com/hello world/");
        String string = uri.toString();
        System.out.println(string);
    }
    
    //이렇게 실행하면 공백을 illegal character로 인식을 해서 예외가 떴다.
      
        URI newUri = new URI("http", "example.com", "/hello world/", "");
        URL url = newUri.toURL();
        System.out.println(url.toString());
        
        //결과물 http://example.com/hello%20world/#

    }
    
    //위처럼 실행하면 알아서 인코딩이 된다. 
    
    
```
(3)MalformedURLException

URL 생성자는 MalformedURLException를 던진다. 인자가 null을 가리키거나, unknown 프로토콜을 가리킬 때 발생한다. 

```java

try {
    URL myURL = new URL(...);
} 
catch (MalformedURLException e) {
    // exception handler code here
    // ...
}

```

**
URLs are "write-once" objects. Once you've created a URL object, you cannot change any of its attributes (protocol, host name, filename, or port number).
(참고로 URL은 불변객체라서 한번 만들면 속성들을 변경할 수 없다.)


(5)URL 클래스는 파싱을 위한 다양한 메서드들을 제공한다.

-getProtocol

Returns the protocol identifier component of the URL.

-getAuthority

Returns the authority component of the URL.

-getHost

Returns the host name component of the URL.

-getPort

Returns the port number component of the URL. The getPort method returns an integer that is the port number. If the port is not set, getPort returns -1.

-getPath

Returns the path component of this URL.

-getQuery

Returns the query component of this URL.

-getFile

Returns the filename component of the URL. The getFile method returns the same as getPath, plus the concatenation of the value of getQuery, if any.

getRef

Returns the reference component of the URL.


```JAVA
public class URLReader {
    public static void main(String[] args) throws Exception {

        URL oracle = new URL("http://www.oracle.com/");
        BufferedReader in = new BufferedReader(
        new InputStreamReader(oracle.openStream()));

        String inputLine;
        while ((inputLine = in.readLine()) != null)
            System.out.println(inputLine);
        in.close();
    }
}

```

URL을 읽을 때는 openStream이라는 메서드를 통해서 스트림을 만들고, 이를 통해 URL의 콘텐츠를 읽을 수 있다. 

```JAVA
try {
    URL myURL = new URL("http://example.com/");
    URLConnection myURLConnection = myURL.openConnection();
    myURLConnection.connect();
} 
catch (MalformedURLException e) { 
    // new URL() failed
    // ...
} 
catch (IOException e) {   
    // openConnection() failed
    // ...
}
```

URL 인스턴스를 만든뒤 연결을 할 떄는 openConnection();을 사용하면 된다. 


# CORS는 무엇인가..?

- react와 연결을 하려고 했는데 갑자기

  ```
  🚨 Access to fetch at ‘https://api.lubycon.com/me’ from origin ‘http://localhost:3000’ has been blocked by CORS policy: No ‘Access-Control-Allow-Origin’ header is present on the requested resource. If an opaque response serves your needs, set the request’s mode to ‘no-cors’ to fetch the resource with CORS disabled.
  ```

  다음과 같은 에러가 나왔다..
  [![2021-05-30-9-45-01.png](https://i.postimg.cc/fRwSn1mg/2021-05-30-9-45-01.png )](https://postimg.cc/kBpgW1jx)

  뭐요..?? Access 어쩌고를 헤더에..? 눼..?



## CORS에 대한 기본적인 내용

- CORS관련 이슈는 모두 CORS 정책을 위반했기 때문에 발생하는 것이다. 사실 CORS라는 방어막이 존재하기 때문에 우리가 이 곳 저 곳에서 가져온는 리소스가 안전하다는 최소한의 보장을 받을 수 있는 것이다.

- CORS는 **Cross-Origin Resource Sharing** 의 줄임말로, 한국어로 직역하면 교차 출처 리소스 공유라고 해석할 수 있다.

- 여기서 **출처(Origin)** 가 무엇인가요?
  서버의 위치를 의미하는 https://googl.com과 같은 URL 들은 마치 하나의 문자열 같아 보여도, 사실은 여러 개의 구성 요소롤 이루어져있다.
  [![2021-05-30-9-50-03.png](https://i.postimg.cc/Kv3J3kWy/2021-05-30-9-50-03.png)](https://postimg.cc/dLv8z1vW)

  이떄 출처는 **Protocol** 과 **Host** 그리고 위 그림에는 나와있지 않지만 **:80, :443** 과 같은 포트번호까지 모두 합친 것을 의미한다. 즉!!!! 서버의 위치를 찾아가기 위해 필요한 가장 기본적인 것들을 합쳐놓은 것이다!!!





## CORS 동작방식

- 기본적으로 웹 클라이언트 어플리케이션이 다른 출처의 리소를 요청할 때는 HTTP 프로토콜을 사용하여 요청을 보내게 되는데, 이때 브라우저는 요청 헤더에 **Origin** 이라는 필드에 요청을 보내는 출처를 함께 담아보낸다.

  ```http
  Origin: https://evan-moon.github.io
  ```

- 이후 서버가 이 요청에 대한 응답을 할 때 응답 헤더의 `Access-Control-Allow-Origin`이라는 값에 “이 리소스를 접근하는 것이 허용된 출처”를 내려주고, 이후 응답을 받은 브라우저는 자신이 보냈던 요청의 `Origin`과 서버가 보내준 응답의 `Access-Control-Allow-Origin`을 비교해본 후 이 응답이 유효한 응답인지 아닌지를 결정한다.

  기본적인 흐름은 이렇게 간단하지만, 사실 CORS가 동작하는 방식은 한 가지가 아니라 세 가지의 시나리오에 따라 변경되기 때문에 여러분의 요청이 어떤 시나리오에 해당되는지 잘 파악한다면 CORS 정책 위반으로 인한 에러를 고치는 것이 한결 쉽다.

  [![2021-05-30-10-00-53.png](https://i.postimg.cc/rpGtBcYb/2021-05-30-10-00-53.png)](https://postimg.cc/7C667v4M)

## 작성한 CORS 코드

```java
public class CORSFilter implements Filter{

    @Override
    public void init(FilterConfig filterConfig) throws ServletException {

    }

    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest request = (HttpServletRequest) servletRequest;
        ((HttpServletResponse) servletResponse).addHeader("Access-Control-Allow-Origin", "*");
        ((HttpServletResponse) servletResponse).addHeader("Access-Control-Allow-Methods","GET, OPTIONS, HEAD, PUT, POST");
        ((HttpServletResponse) servletResponse).addHeader("Access-Control-Allow-Headers","Origin, X-Requested-With, Content-Type, Accept, Authorization");
        HttpServletResponse resp = (HttpServletResponse) servletResponse;
        if (request.getMethod().equals("OPTIONS")) {
            resp.setStatus(HttpServletResponse.SC_OK);
            return;
        }
        chain.doFilter(request, servletResponse);
    }

    @Override
    public void destroy() {

    }

}
```



  
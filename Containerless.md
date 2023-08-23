## Containerless
Containerless라는 용어는 Serverless와 뜻이 유사하다.
서버에 대한 설치, 관리를 개발자가 신경을 쓰지 않고 어플리케이션을 개발, 배포하는게 가능한 방법론이 Serverless인데 Containerless도 그와 비슷하다

## Container
Container란 무엇일까
![image](https://github.com/kk2415/toby-springboot-inflearn/assets/79124915/64135c85-daed-4340-b97b-89e8046535e5)
서버가 동적인 컨텐츠를 제공하기 위해서는 여러 컴포넌트가 실행되야하며 이 여러 웹 컴포넌트는 Web Container에 의해서 관리된다.
Web Container는 웹 컴포넌트의 생명주기를 관리하고, 요청을 매핑해준다.

자바의 대표적인 Web Container는 바로 Servlet Container이다. 대표적인 서블릿 컨테이너로는 톰캣이 있다.
![image](https://github.com/kk2415/toby-springboot-inflearn/assets/79124915/34c97a0a-3e48-451a-9c7a-b1d1ef2b53fe)

하지만 서블릿에 대한 많은 자바 개발자의 불만이 있었고, 결국 스프링 프레임워크가 개발된다. 그렇다고 서블릿이 사라지는 건 아니다
스프링 컨테이너는 서블릿 컨테이너 뒤에 존재한다.
![image](https://github.com/kk2415/toby-springboot-inflearn/assets/79124915/90fd5c83-11e3-40b9-ac30-182c138518c2)

결국 스프링 컨테이너를 띄우려면 서블릿 컨테이너를 띄어야하지만 그 작업이 간단하지 않다. 진입장벽이 높다.
.war 확장자로 빌드를 하고 빌드된 파일을 설치된 톰캣에 배포해야한다. 단순히 빌드만 하는게 아니라 디렉토리 구조도 신경써야한다.
단순히 헬로우월드 어플리케이션을 만들고 싶어도 그 과정이 너무 복잡하고 귀찮다.

## 결국 Containerless란
이런 복잡한 과정이 싫어서 개발자들은 Servlet Container가 없는 Containerless한 아키텍처를 만들어달라고 요구했다.
서블릿 컨테이너라는 게 물론 필요하지만 설치 및 관리하는 시간을 들이고 공부하고 작업하는 수고를 제거해달라는 요구였다.

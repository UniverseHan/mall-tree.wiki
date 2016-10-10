### Naver D2 - Android의 HTTP 클라이언트 라이브러리(post)
http://d2.naver.com/helloworld/377316
  
###Retrofit2 Document
http://square.github.io/retrofit/  
http://devflow.github.io/retrofit-kr/  
http://square.github.io/retrofit/2.x/retrofit/
  
###Retrofit2 실 사용 사례
http://tosslab.github.io/android/2016/04/16/migration-to-retrofit2.html
  
###Retrofit2 예제
http://kang6264.tistory.com/entry/Retrofit-%EA%B8%B0%EB%B3%B8-%EA%B8%B0%EB%8A%A5%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C-%EC%95%8C%EC%95%84%EB%B3%B4%EC%9E%90%EB%82%A0%EC%94%A8%EB%A5%BC-%EC%A1%B0%ED%9A%8C%ED%95%98%EB%8A%94-RestAPI
  
  
### Okhttp Document
http://square.github.io/okhttp/
  
  
  
### 어노테이션 & 속성 (Restful 에서 사용되는 것) ☞ http://syaku.tistory.com/277
  
@RequestMapping  
컨트롤러에 기본이 되는 요청정보를 설정하는 어노테이션이다.  
Accept 와 content-Type 에 대한 접근 허용을 사용하기 위해 header 라는 속성을 사용했다면, 3.1부터는 consumes 와 produces 로 나눠 사용할 수 있다.  
  
@RequestMapping(consumes = “application/xml”, produces = {"application/xml” , "application/json"} )  
consumes 는 content-Type 의 접근 허용을 설정한다.  
produces 는 accept 의 접근 허용을 설정한다.  
  
여러 타입을 설정할 경우 { } 배열로 설정한다.  
  
@RequestBody  
미디어 타입(content-type) 요청에 맞게 메세지컨버터가 선택되고 컨버팅(DATA,XML,JSON to/from Object) 된다.  
  
@ResponseBody  
미디어 타입(Accept) 요청에 맞게 메세지컨버터가 선택되어 응답하게 된다.  
  
메세지컨버터들은 AnnotationMethodHandlerAdapter 에 의해 등록되게 되는 데 3.1 부터 RequestMappingHandlerAdapter 대처되었다.  
스프링에서 기본적으로 지원하는 메세지컨버터는 아래와 같다.  
  
ByteArrayHttpMessageConverter  
StringHttpMessageConverter  
ResourceHttpMessageConverter  
SourceHttpMessageConverter  
FormHttpMessageConverter  
Jaxb2RootElementHttpMessageConverter  
MappingJackson2HttpMessageConverter  
MappingJacksonHttpMessageConverter  
AtomFeedHttpMessageConverter  
RssChannelHttpMessageConverter  
  
참고 : http://springsource.tistory.com/89  
  
  
### Spring Docs (consumes) ☞ http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html#consumes--  

####consumes  
  
public abstract String[] consumes  
  
The consumable media types of the mapped request, narrowing the primary mapping.  
The format is a single media type or a sequence of media types, with a request only mapped if the Content-Type matches one of these media types.  
[  
	Examples:  
	 consumes = "text/plain"  
	 consumes = {"text/plain", "application/*"}  
]  
  
Expressions can be negated by using the "!" operator, as in "!text/plain", which matches all requests with a Content-Type other than "text/plain".  
Supported at the type level as well as at the method level! When used at the type level, all method-level mappings override this consumes restriction.  
  
See Also:  
	MediaType, ServletRequest.getContentType()  
  
Default:  
{}  
The main purpose is to try implement custom Spring application context which will be also used as context for dispatcher sevrlet and its will be register or unregister by httpservice as servrlet. All these actions will be done under the bundle activator where is implemented start and stop method.


Helpful link:


https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html
https://osgi.org/javadoc/r4v42/org/osgi/service/http/HttpService.html#createDefaultHttpContext()
http://felix.apache.org/documentation/subprojects/apache-felix-http-service.html
http://vbashur.blogspot.com/2014/07/osgi-servlet-bridge-sample.html
> Since AndroidAnnotations **2.2**

## Authentication with `@Rest`

> Please start by reading the [[Rest API]] documentation.

AndroidAnnotations `@Rest` annotation generates an implementation that uses [Spring Android Rest Template](http://static.springsource.org/spring-android/docs/1.0.x/reference/htmlsingle/).

**Spring Android Rest Template** already provides everything needed for request authentication, so let's use it!

Let's say we have the following rest client:
```java
@Rest("http://some.server.com/services")
public interface RestClient {
    @Get("/events")
    EventList getEvents();
}
```

and a bean that stores authentication information:

```java
@EBean(scope = Scope.Singleton)
public class MyAuthStore {
    public String getUsername() {
      return "H2G2";
    }

    public String getPassword() {
      return "42";
    }
}
```

We create a `ClientHttpRequestInterceptor` that will intercept every request:

```java
@EBean(scope = Scope.Singleton)
public class MyAuthInterceptor implements ClientHttpRequestInterceptor {

    @Bean
    MyAuthStore authStore;

    public void ClientHttpResponse intercept(HttpRequest request, byte[] body, ClientHttpRequestExecution execution) throws IOException {
        HttpHeaders headers = request.getHeaders();
        HttpAuthentication auth = new HttpBasicAuthentication(authStore.getUsername(), authStore.getPassword());
        headers.setAuthorization(auth);
        execution.execute(request, body);
    }
}
```

Then, it's just a matter of manually adding the `ClientHttpRequestInterceptor` to the `RestTemplate` used by our `RestClient`:

```java
@EActivity
public class MyActivity extends Activity {

    @RestService
    RestClient client;

    @Bean
    MyAuthInterceptor authInterceptor;

    @AfterInject 
    void initAuth() {
        RestTemplate template = client.getRestTemplate();
        template.setInterceptors(Arrays.asList(authInterceptor));
    }
}
```

> We agree that manual binding is not perfect, and we may provide better ways in the future
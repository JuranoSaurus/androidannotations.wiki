> Since AndroidAnnotations **2.4**

You can enhance your Android `Application` class with the `@EApplication` annotation:

```java
@EApplication
public class MyApplication extends Application {

}
```

You can then start using most AA annotations, except the ones related to views and extras:

```java
@EApplication
public class MyApplication extends Application {

  public void onCreate() {
    super.onCreate();
    initSomeStuff();
  }

  @SystemService
  NotificationManager notificationManager;

  @Bean
  MyEnhancedDatastore datastore;

  @RestService
  MyService myService;
 
  @Background
  void initSomeStuff() {
    // init some stuff in background
  }
}
```

## Injecting your application class

> Since AndroidAnnotations **2.1**

You can inject the application class using the `@App` annotation:

```java
@EActivity
public class MyActivity extends Activity {

  @App
  MyApplication application;

}
```

It also works for any kind of annotated component, such as `@EBean`:
```java
@EBean
public class MyBean {

  @App
  MyApplication application;

}
```

> You can inject your application class even if it has not been annotated with `@EApplication`.
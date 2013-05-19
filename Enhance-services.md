> Since AndroidAnnotations **2.4**

You can enhance an Android Service with the `@EService` annotation:

```java
@EService
public class MyService extends Service {

}
```

You can then start using most AA annotations, except the ones related to views and extras:

```java
@EService
public class MyService extends IntentService {

  @SystemService
  NotificationManager notificationManager;

  @Bean
  MyEnhancedDatastore datastore;

  @RestService
  MyRestClient myRestClient;

  public MyService() {
      super(MyService.class.getSimpleName());
  }

  @Override
  protected void onHandleIntent(Intent intent) {
    // Do some stuff...

    showToast();
  }

  @UiThread
  void showToast() {
    Toast.makeText(getApplicationContext(), "Hello World!", Toast.LENGTH_LONG).show();
  }
}
```

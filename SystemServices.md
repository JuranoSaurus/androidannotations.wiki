> Since AndroidAnnotations **1.0**

## @SystemService

The `@SystemService` annotation indicates that an activity **field** should be injected with the corresponding Android **System service**.

It is the same as calling the [Context.getSystemService()](http://developer.android.com/reference/android/content/Context.html#getSystemService%28java.lang.String%29) method.

Usage example:
```java
@EActivity
public class MyActivity extends Activity {

  @SystemService
  NotificationManager notificationManager;

}
```

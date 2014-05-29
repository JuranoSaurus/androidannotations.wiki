> Since AndroidAnnotations **2.4**

You can enhance an Android BroadcastReceiver with the `@EReceiver` annotation:

```java
@EReceiver
public class MyReceiver extends BroadcastReceiver {

}
```

You can then start using most AA annotations, except the ones related to views and extras:

```java
@EReceiver
public class MyReceiver extends BroadcastReceiver {

  @SystemService
  NotificationManager notificationManager;

  @Bean
  SomeObject someObject;
  
}
```
## The @Receiver annotation
Your activity/fragment/service can be notified of intents using the `@Receiver` annotations, instead of declaring a [`BroadcastReceiver`](http://developer.android.com/reference/android/content/BroadcastReceiver.html). 

````java
@EActivity
public class ActivityWithValidReceiver extends Activity {

  @Receiver(actions = "org.androidannotations.ACTION_1")
  protected void onAction1() {

  }
}
````

More information about the [@Receiver annotation](Receiving-broadcast).
> Since AndroidAnnotations **3.1**

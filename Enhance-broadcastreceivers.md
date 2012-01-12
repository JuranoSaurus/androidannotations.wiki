> Since AndroidAnnotations **2.3**

> **Feature not implemented yet**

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

  @Inject
  SomeObject someObject;
  
}
```
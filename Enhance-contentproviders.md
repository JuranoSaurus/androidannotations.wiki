> Since AndroidAnnotations **2.3**

> **Feature not implemented yet**

You can enhance an Android Content Provider with the `@EProvider` annotation:

```java
@EProvider
public class MyContentProvider extends ContentProvider {

}
```

You can then start using most AA annotations, except the ones related to views and extras:

```java
@EProvider
public class MyContentProvider extends ContentProvider {

  @SystemService
  NotificationManager notificationManager;

  @Inject
  MyEnhancedDatastore datastore;

  @UiThread
  void showToast() {
    Toast.makeText(getContext().getApplicationContext(), "Hello World!", Toast.LENGTH_LONG).show();
  }

  // ...
}
```
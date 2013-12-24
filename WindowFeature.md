> Since AndroidAnnotations 3.0

You can customize your window features by using `@WindowFeature` on an enhanced activity.
The annotation value should be one or several of [Window](https://developer.android.com/reference/android/view/Window.html) `FEATURE_*` constants.

```java
@WindowFeature({ Window.FEATURE_NO_TITLE, Window.FEATURE_INDETERMINATE_PROGRESS })
@EActivity
public class MyActivity extends Activity {
 
}
```

**Note:** `@NoTitle` annotation is now deprecated and this one should be used instead.
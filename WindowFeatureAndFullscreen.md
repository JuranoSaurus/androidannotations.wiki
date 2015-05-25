## @WindowFeature

> Since AndroidAnnotations **3.0**

You can customize your window features by using `@WindowFeature` on an enhanced activity.
The annotation value should be one or several of [Window](https://developer.android.com/reference/android/view/Window.html) `FEATURE_*` constants.

```java
@WindowFeature({ Window.FEATURE_NO_TITLE, Window.FEATURE_INDETERMINATE_PROGRESS })
@EActivity
public class MyActivity extends Activity {
 
}
```

## @Fullscreen

> Since AndroidAnnotations **2.2**

This annotation adds the Window flag `LayoutParams.FLAG_FULLSCREEN`.

```java
@Fullscreen
public class MyActivity extends Activity {

}
```
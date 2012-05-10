> Since AndroidAnnotations **2.2**

If you never remember how to hide the title bar, and how to set an activity to fullscreen, those annotations are for you!

## @NoTitle

This annotation requests the Window feature `Window.FEATURE_NO_TITLE`.


```java
@NoTitle
public class MyActivity extends Activity {

}
```

## @Fullscreen

This annotation adds the Window flag `LayoutParams.FLAG_FULLSCREEN`.

```java
@Fullscreen
public class MyActivity extends Activity {

}
```
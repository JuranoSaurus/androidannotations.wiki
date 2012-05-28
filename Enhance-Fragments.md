## Support for FragmentActivity

> Since AndroidAnnotations **2.1**

Prior to AndroidAnnotations **2.6**, there was no support for fragment injection. However, we made sure that at least extending `FragmentActivity` instead of `Activity` didn't break AndroidAnnotations:

```java
@EActivity(R.id.main)
public class DetailsActivity extends FragmentActivity {

}
```

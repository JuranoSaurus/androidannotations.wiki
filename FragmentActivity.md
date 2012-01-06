Since release **2.1** of **AndroidAnnotations**, activities containing Fragments should work normally with it.

```java
@EActivity(R.id.main)
public class DetailsActivity extends FragmentActivity {

}
```

However, please note that there is currently no specific support for Fragments. If you need specific features for Fragments, please leave a comment on [Issue 3](https://github.com/excilys/androidannotations/issues/3).

> Since AndroidAnnotations **2.3**

**Not implemented yet**

We plan to add support for fragments for the next release. See issue #3.

> Since AndroidAnnotations **2.1**

Activities containing Fragments should work normally with it.

```java
@EActivity(R.id.main)
public class DetailsActivity extends FragmentActivity {

}
```

However, please note that there is currently no specific support for Fragments. If you need specific features for Fragments, please leave a comment on [Issue 3](https://github.com/excilys/androidannotations/issues/3).

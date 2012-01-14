## @EFragment

> Planned for AndroidAnnotations **2.4**

> **Not implemented yet**

We plan to add specific support for fragments for the next release.

If you need specific features for Fragments, please leave a comment on [Issue 3](https://github.com/excilys/androidannotations/issues/3).

## Support for FragmentActivity

> Since AndroidAnnotations **2.1**

Activities containing Fragments should work perfectly with AndroidAnnotations.

```java
@EActivity(R.id.main)
public class DetailsActivity extends FragmentActivity {

}
```

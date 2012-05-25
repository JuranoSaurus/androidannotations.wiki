> Since AndroidAnnotations **2.6**

AndroidAnnotations integrates smoothly with [ActionBarSherlock](http://actionbarsherlock.com/).

You just need to use the ActionBarSherlock library in a standard way, and then annotate your activities with AndroidAnnotations.

```java
@EActivity(R.layout.my_layout)
public class MyActivity extends SherlockActivity {
}
```

## Options Menu

ActionBarSherlock overrides the Options menu mechanism, and provides its own alternate implementation. When using annotations dedicated to [[Options Menu|Handling Options Menu]], AndroidAnnotations detects ActionBarSherlock and uses the alternate implementation.

```java
@EActivity(R.layout.my_layout)
@OptionsMenu(R.menu.my_menu)
public class MyActivity extends SherlockActivity {

    @OptionsItem
    void menuRefreshSelected() {
    }

    @OptionsItem({ R.id.menu_search, R.id.menu_share })
    void multipleMenuItems() {
    }

    @OptionsItem
    boolean menuAdd(MenuItem item) {
        return true;
    }
}
```

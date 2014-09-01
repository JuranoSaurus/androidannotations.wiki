> Since AndroidAnnotations **3.1**

When used standalone in an [[@EFragment|Enhance-Fragments]] or in conjunction with the [[@UiThread|WorkingWithThreads#uithread]] or [[@Background|WorkingWithThreads#background]] annotations, the annotated method will be wrapped in an 'if attached' block such that no code will be executed if the [[@EFragment|Enhance-Fragments]] is no longer bound to its parent activity. 

Should be used on method that must meet the following criteria:

1. Can only be used in conjunction with classes annotated with [[@EFragment|Enhance-Fragments]]
2. The annotated method **must** return void and **may** contain parameters. 

Usage example:
```java
@EFragment
public class LoaderFragment extends Fragment {

    [...]

    @UiThread
    @IgnoredWhenDetached
    void killActivity() {
        getActivity().finish();
    }

    @IgnoredWhenDetached
    void updateTitle(String title) {
        getActivity().setTitle(title);
    }
}
```

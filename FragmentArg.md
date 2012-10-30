> Since AndroidAnnotations **2.7**

## @FragmentArg

The `@FragmentArg` annotation indicates that a fragment _field_ should be injected with the corresponding [Fragment Argument](http://developer.android.com/reference/android/app/Fragment.html#getArguments()).

If you do not provide any value for the `@FragmentArg` annotation, the name of the field will be used.


Usage example:
```java
@EFragment
public class MyFragment extends Fragment {

  @FragmentArg("myStringArgument")
  String myMessage;

  @FragmentArg
  String anotherStringArgument;
	
  @FragmentArg("myDateExtra")
  Date myDateArgumentWithDefaultValue = new Date();

}
```

The fragment builder will hold dedicated methods for these arguments:

```java
MyFragment myFragment = MyFragment_.builder()
  .myStringArgument("Hello")
  .anotherStringArgument("World")
  .build();
```
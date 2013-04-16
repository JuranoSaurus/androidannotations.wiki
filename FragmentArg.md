> Since AndroidAnnotations **2.7**

## @FragmentArg

The `@FragmentArg` annotation indicates that a fragment _field_ should be injected with the corresponding [Fragment Argument](http://developer.android.com/reference/android/app/Fragment.html).

The setter method in the generated builder will always have the same name as the argument. By default, the key used to bind the value is the field name, but you can change it by providing a value to the `@FragmentArg` annotation.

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
  .myMessage("Hello")
  .anotherStringArgument("World")
  .build();
```
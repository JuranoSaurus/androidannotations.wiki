> Since AndroidAnnotations **2.1**

SharedPreferences helpers allow you to use Android SharedPreferences, but in a typesafe manner, instead of using strings.

## Defining the preferences

First, you should create an interface annotated with `@SharedPref` to define the SharedPreferences :

```java
@SharedPref
public interface MyPrefs {

        // The field name will have default value "John"
	@DefaultString("John")
	String name();

        // The field age will have default value 42
	@DefaultInt(42)
	int age();

        // The field lastUpdated will have default value 0
	long lastUpdated();

}
```

Based on that specification, AndroidAnnotations builds a SharedPreferences Helper that has the same name plus an underscore. You can get an instance of the generated helper in an activity with the `@Pref` annotation.

```java
@EActivity
public class MyActivity extends Activity {

	@Pref
	MyPrefs_ myPrefs;
	
	// ...

}
```

You can then start using it:

```java
// Simple edit
myPrefs.name().put("John");

// Batch edit
myPrefs.edit()
  .name()
  .put("John")
  .age()
  .put(42)
  .apply();

// Preference clearing:
myPrefs.clear();

// Check if a value exists:
boolean nameExists = myPrefs.name().exists();

// Reading a value
long lastUpdated = myPrefs.lastUpdated().get();

// Reading a value and providing a fallback default value
long now = System.currentTimeMillis();
long lastUpdated = myPrefs.lastUpdated().getOr(now);
```

> Please note that shared prefs can only be used in activities, due to some compiler specific hairy bugs. If you really think you'd need to use them in another kind of component, please let us know by [raising an issue](https://github.com/excilys/androidannotations/issues). 

If you need more details, [Old Issue 47](http://code.google.com/p/androidannotations/issues/detail?id=47) should give you enough information to get started.

You could also have a look at the [functional tests](http://code.google.com/p/androidannotations/source/browse/AndroidAnnotations/functional-test-1-5/src/test/java/com/googlecode/androidannotations/test15/prefs/PrefsActivityTest.java).

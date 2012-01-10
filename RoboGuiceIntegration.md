> Since AndroidAnnotations **1.0**

**AndroidAnnotations** fully integrates with [RoboGuice](http://code.google.com/p/roboguice/) 1.1.1.

>If you have any problems integrating **AndroidAnnotations** with versions of **RoboGuice** superior to 1.1.1, please [let us know](https://github.com/excilys/androidannotations/issues) so that we can fix it._


[![Android Annotations Logo](https://github.com/excilys/androidannotations/wiki/img/aa-logo.png)](https://github.com/excilys/androidannotations/wiki/GettingStarted) | [![Roboguice Logo](http://roboguice.googlecode.com/files/roboguice.png)](http://code.google.com/p/roboguice) |
---|---------------|


[![Android Annotations Logo](http://androidannotations.googlecode.com/svn/trunk/logo.png)](https://github.com/excilys/androidannotations/wiki/GettingStarted)
[![Roboguice Logo](http://roboguice.googlecode.com/files/roboguice.png)](http://code.google.com/p/roboguice)

## Integrating RoboGuice and AndroidAnnotation

  1. [Add AndroidAnnotations](GettingStarted) to your project.
  2. [Add RoboGuice](http://code.google.com/p/roboguice/wiki/Installation) to your project.
  3. Instead of having activities that inherit from `RoboActivity`, simply annotate them with `@RoboGuice`.
  4. Looking for a working example ? Have a look [RoboGuiceExample](http://code.google.com/p/androidannotations/source/browse/RoboGuiceExample)!
```java
@EActivity(R.layout.main)
@RoboGuice({AstroListener.class, AnotherListener.class})
public class AstroGirl extends Activity {
	
	@ViewById
	EditText edit;
	
	@Inject
	GreetingService greetingService;
	
	@Click
	void button() {
		String name = edit.getText().toString();
		greetingService.greet(name);
	}
}
```
```java
public class AstroListener {

        @Inject
        Context context;

        public void doSomethingOnResume(@Observes OnResumeEvent onResume) {
                Toast.makeText(context, "Activity has been resumed", Toast.LENGTH_LONG).show();
        }
}
```

## What are the advantages of using RoboGuice?
[RoboGuice](http://code.google.com/p/roboguice/) brings the power of the [Guice framework](http://code.google.com/p/google-guice/) to your Android application. It means that you can benefit from dependency injection advantages : low coupling, higher maintainability. Furthermore, **RoboGuice** allow injection of Android components in any class (whereas **AndroidAnnotations** only works on activities).

## What are the advantages of using AndroidAnnotations?
  * Compile time injection of Android components (=> no perf impact)
  * Extending `RoboActivity` is not needed any more. This basically mean that you can inherit from any activity class, even those not supported by `RoboGuice`. Think about it if you want to use other frameworks that require you to extends their own base activity class.
  * Support for `@Click`, `@Background`, `@UiThread`, `@UiThreadDelayed`, `@ItemSelected`, etc.

> Since AndroidAnnotations **1.0**

## @Extra

The `@Extra` annotation indicates that an activity _field_ should be injected with the corresponding [Extra](http://developer.android.com/reference/android/content/Intent.html#getExtras%28%29) from the _Intent_ that was used to start the activity.

The extra key **must** be set in the annotation parameter, ie `@Extra("someExtraKey")`.

The field **must not** be private. The extra can be of any type.

Usage example:
```java
@EActivity
public class MyActivity extends Activity {

  @Extra("my_string_extra")
  String myMessage;
	
  @Extra("my_date_extra")
  Date myDateExtraWithDefaultValue = new Date();

}
```
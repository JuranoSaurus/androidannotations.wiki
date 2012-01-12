> Since AndroidAnnotations **2.3**

Documentation needed!

Meanwhile, have a look at `@Enhanced`.

## @Enhanced

You can use annotations in a class that is not a standard Android component (such as an Activity, a Service).

You just need to annotate it with `@Enhanced`:

```java
@Enhanced
public class MyClass {

}
```

This will generate `MyClass_`, and you can get instances of this class by calling the static factory method `getInstance(Context)`:

```java
MyClass myObject = MyClass_.getInstance(context);
```

## @Inject

## @RootContext
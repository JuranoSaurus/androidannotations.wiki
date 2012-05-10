> Since AndroidAnnotations **1.0**

**Get rid of AsyncTasks!!**

## @Background

The `@Background` annotation indicates that an activity **method** will run in **a thread** other than the [ui thread](http://developer.android.com/guide/topics/fundamentals.html#threads).

The method must not be private and must not declare throwing any exception.

Usage example:
```java
void myMethod() {
    someBackgroundWork("hello", 42);
}

@Background
void someBackgroundWork(String aParam, long anotherParam) {
    [...]
}
```

> The method is executed on a separate thread, but this doesn't necessarily mean that a new thread will be started, because we use a shared cached [thread pool executor](http://download.oracle.com/javase/1.5.0/docs/api/java/util/concurrent/Executors.html#newCachedThreadPool%28%29) (which can be replaced) to prevent creating too much threads.

> This also means that two `@Background` methods may run in parallel

## @UiThread

The `@UiThread` annotation indicates that an activity **method** will run in the [ui thread](http://developer.android.com/guide/topics/fundamentals.html#threads).

The method must not be private and must not declare throwing any exception.

Usage example:
```java
void myMethod() {
    doInUiThread("hello", 42);
}

@UiThread
void doInUiThread(String aParam, long anotherParam) {
    [...]
}
```

## @UiThreadDelayed

> ```@UiThreadDelayed``` is **deprecated** as of version **2.5**. You should use ```@UiThread(delay="2000")``` instead.

The `@UiThreadDelayed` annotation indicates that an activity **method** will run in the [ui thread](http://developer.android.com/guide/topics/fundamentals.html#threads), **after** the specified amount of time elapses.

The method must not be private and must not declare throwing any exception.

Usage example:
```java
void myMethod() {
    doInUiThreadDelayed("hello", 42);
}

@UiThreadDelayed(2000)
void doInUiThreadDelayed(String aParam, long anotherParam) {
    [...]
}
```

No more `AsyncTask<Param, Progress, Result>`!!
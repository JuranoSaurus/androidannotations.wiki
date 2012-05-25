You should start by reading the [Testing](http://developer.android.com/guide/topics/testing/index.html) chapter in the Android documentation.

You may run your tests on a real environment, such as an emulator or a device. However, if you need fast running tests, you should definitely have a look at [Robolectric](http://pivotal.github.com/robolectric/) an out-of-container test frameworks that runs within JUnit. It is absolutely needed if you use a continuous test runner, such as [infinitest](http://infinitest.github.com/).

For instrumentation / integration tests, have a look at [Robotium](http://code.google.com/p/robotium/).


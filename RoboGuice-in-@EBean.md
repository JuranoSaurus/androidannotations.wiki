> Since AndroidAnnotations **2.4**

Suppose you have an `@EBean` component, and you would like to inject some of its members with RoboGuice.

Activities with `@EActivity` allow RoboGuice injection thanks to the [`@RoboGuice` annotation](RoboGuiceIntegration). But we implemented the support for RoboGuice long before implementing `@EBean`, so RoboGuice support is only for activities right now. We don't want to put too much effort in RoboGuice for now, at least until RoboGuice 2.0 becomes stable, because it will probably change the whole implementation.

This doesn't mean you can't use RoboGuice in your `@EBean` classes, you just need to require manual injection from Guice, quite in the same way it's done in [RoboActivity](http://code.google.com/p/roboguice/source/browse/roboguice/src/main/java/roboguice/activity/RoboActivity.java?name=roboguice-1.1-branch).

Here is an example:

```java
@EBean
public class MyBean {

    @App
    MyRoboApplication application;

    @Inject 
    SomeClass myRoboGuiceDependency;

    @AfterInject 
    void injectRoboGuiceDependencies() {
        application.getInjector().injectMembers(this);
    }

} 
```
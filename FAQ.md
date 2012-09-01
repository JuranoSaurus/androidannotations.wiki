## General Questions <a href="#wiki-general-questions" name="general-questions">#</a>

  * [Does AndroidAnnotations have any perf impact?](#wiki-perf-impact)

  * [Generating code ? Yuk! C'mon man, it's 2011!](#wiki-generating-code-why)

  * [How do you compare to RoboGuice](#wiki-compare-roboguice)

  * [Why generate subclasses instead of directly modifying the activities ?](#wiki-why-subclasses)

## Technical Questions <a href="#wiki-tech-questions" name="tech-questions">#</a>

**AndroidAnnotations** not working? See the [Troubleshooting](Troubleshooting) guide.

  *  "The import XX_ cannot be resolved" after a "Project > Clean" in Eclipse

  * [Warning / error related to AndroidManifest.xml, won't disappear?](#wiki-androidmanifest-persistent-error)

  * ["XXX cannot be resolved or is not a field" error in the generated code](#wiki-cannot-be-resolved-error)

  * [Nothing gets generated](#wiki-nothing-generated)

  * [Can I use AndroidAnnotations in a Scala Android Project?](#wiki-androidannotations-and-scala)

## General Answers

### <a href="#wiki-perf-impact" name="perf-impact">Q</a> Does **AndroidAnnotations** have any perf impact?

Short answer: _**no**_. **AndroidAnnotations** has a little compilation overhead (see [how it works](HowItWorks)), but the generated classes are good old classic Android code. No **reflection**. No **startup** time, and no runtime impact.

### <a href="#wiki-generating-code-why" name="generating-code-why">Q</a> Generating code ? Yuk! C'mon man, it's 2012!
Some people will argue that generating code should be avoided as much as possible. Here are the reasons why I think it can still be a good idea:

  * Thanks to Java6's Annotation Processing Tool, the code is automatically generated each time you compile. Which means the generated code is **always up to date**.
  * Android does not (yet) provide quick reflection and dynamic code generation. Which means that we currently have the choice with either **slow reflection/Java dynamic proxies** (limited to implementing interfaces), or **generating code**.
  * Most tools and IDEs **integrate seamlessly** with Java's Annotation Processing Tool : Maven, Ant, Eclipse, Netbeans...

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-compare-roboguice" name="compare-roboguice">Q</a>  How do you compare to [RoboGuice](http://code.google.com/p/roboguice) ?

[RoboGuice](http://code.google.com/p/roboguice) is a great project that enables dependency injection on Android, using Guice. It also provides specific annotations that are very similar to **AndroidAnnotations** ones (injection of views, etc).

However, **RoboGuice** read those annotations at **runtime**, and injects the fields using reflection, which may impact the runtime **performances**.

**AndroidAnnotations** generates the boilerplate code in subclasses at **compile time**, which obviously leads to **no runtime impact** on performances.

**AndroidAnnotations** and **RoboGuice** do not compete, but are rather complementary, depending on your needs. Actually, you can even use [both at the same time](RoboGuiceIntegration).

To be honest, I (@pyricau) have used and contributed a [little bit](http://code.google.com/p/roboguice/people/list) to **RoboGuice**, which is why **AndroidAnnotations** usage looks similar.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-why-subclasses" name="why-subclasses">Q</a>  Why generate subclasses instead of directly modifying the activities ?

Because Java's Annotation Processing Tool does not allow code modification. The only exception to that rule is [project Lombok](http://projectlombok.org/), which is great but does not work with all Java compilers.

↑[Back to top](#wiki-general-questions)

## Technical Answers

### <a href="#wiki-androidmanifest-persistent-error" name="androidmanifest-persistent-error">Q</a>  Warning / error related to `AndroidManifest.xml` won't disappear.

**AndroidAnnotations** is activated when you compile your classes. If an activity is annotated with `@EActivity` but not registered in your `AndroidManifest.xml`, a warning is added to the activity. When you fix your `AndroidManifest.xml`, the warning won't disappear: you have to recompile the class. This can be done in eclipse either by modifying the class and saving it, or by doing a `Project > Clean...`.

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-cannot-be-resolved-error" name="cannot-be-resolved-error">Q</a> "XXX cannot be resolved or is not a field" error in the generated code

The most probable cause to this error is the `R` class not being found by Eclipse, although **AndroidAnnotations** was able to access it at compile time. There seems to be a bug with the latest releases of the ADT plugin (especially on MacOS), related to the generation of the `R` class. 

To fix the error, try to do the following in Eclipse: `Project > Clean...` and clean your Android project. Ensure that `Build automatically` is activated in Eclipse. Then, right click on your project, and hit `Refresh`.

If you still have the error, there is a kind of magical trick which triggers a build without using `Project > Clean...` that usually works:

* Right click on the project, go to  `Properties` > `Java Compiler` > `Annotation Processing`
* Change the name of the `Generated source directory` from `.apt_generated` to something else.
* Click on `Apply`, accept the rebuild
* Then change the value back to `.apt_generated`, and `Apply` / rebuild again.

If it still does not work (doh!), please consider creating [an issue](https://github.com/excilys/androidannotations/issues).

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-nothing-generated" name="nothing-generated">Q</a> Nothing gets generated

>I have followed the docs to configure Eclipse but nothing gets generated.

Be careful that you have used the good jar for annotation processing: `androidannotations-X.X.X.jar`, not `androidannotations-api-X.X.X.jar`.

See [old issue #89](http://code.google.com/p/androidannotations/issues/detail?id=89) for details. If that doesn't solve your issue, please [create one](https://github.com/excilys/androidannotations/issues).

↑[Back to top](#wiki-general-questions)

### <a href="#wiki-androidannotations-and-scala" name="androidannotations-and-scala">Q</a>  Can I use AndroidAnnotations in a Scala Android Project?

AndroidAnnotations is a Java annotation processor, and Scala does not seem to support the Java annotation processing tool. However, AndroidAnnotations may still be used in the Java source code of a Scala mixed-source project. See this [question](http://stackoverflow.com/questions/7454018/using-androidannotations-with-scala-and-gradle Stack Overflow) for more details.

↑[Back to top](#wiki-general-questions)
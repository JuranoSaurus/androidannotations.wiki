Once you have [downloaded](Download) `AndroidAnnotations`, you may add it to your projects.

>**Warning**: Make sure executing ```java -version``` in a prompt shows **version 1.6** or above.

>**Warning**: Annotation processing is not well implemented on Eclipse **3.4.X**. Please use at least Eclipse **3.5**.

>**Note**: If you use **Maven** in your Android projects, please follow the [Maven + Eclipse](Building-Project-Maven-Eclipse) instructions instead.

## Configuring Eclipse

Do the following to use `AndroidAnnotations` within the Eclipse IDE:

  1. Right-click your project, choose "Properties"
  2. Go to **Java Compiler** and make sure that "Compiler compliance level" is set to "1.6", otherwise the processor won't be activated
  3. Go to **Java Compiler > Annotation Processing** and choose "Enable annotation processing"
  4. Go to **Java Compiler > Annotation Processing > Factory Path** and add the processor JAR : [androidannotations-X.X.X.jar](Download)
  5. Go to **Java Build Path > Libraries** and add the API JAR : [androidannotations-X.X.X-api.jar](Download)
  6. Confirm the workspace rebuild
  7. You can [start using](FirstActivity) **AndroidAnnotations** and you should now see any annotation problems as regular error markers within the editor and in the _**Problem**_ view.

***
This documentation is highly inspired (not to say c&p) from the [Hibernate Validation Annotation Processor Documentation](http://docs.jboss.org/hibernate/validator/4.1/reference/en-US/html/ch08.html). If you do not use Eclipse, you will find it quite helpful.

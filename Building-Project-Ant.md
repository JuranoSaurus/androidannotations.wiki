What you have to know before starting
-------------------------------------

AndroidAnnotations works by generating code at __compile time__. In fact it uses an Annotation Processor. 

AndroidAnnotations provides you two jars :

* _androidannotations-X.Y.jar_ contains the code to generate the code at compile time. There is no reason to keep this jar at runtime because :

  * This code will never be executed at runtime.

  * This jar make your apk size bigger than needed. (near 250kb)

* _androidannotations-X.Y-api.jar_ only contains the code you need at runtime.

Prerequisite
------------

* This tutorial is based on the SDK v16. If you are using an other version, you will certainly need to adapt this tutorial.

* We suppose you have already a build.xml, if not you can easily generate it : 
```bash
android update project --path="$PROJECT_ROOT$"
```


How to do
---------

* Create a folder at the root of your project ("compile-libs" seems to be a good candidate) and put the _androidannotations-X.Y.jar_ in this folder.

* Put the _androidannotations-X.Y-api.jar_ in the __$PROJECT_ROOT$/libs__ 

* Override the __-compile__ target defined in the imported ant script in your build.xml :

  * Open the __$ANDROID_SDK_ROOT$/tools/ant/build.xml__ file

  * Locate the __-compile__ defined target in this file, something like that : 
```xml
<target name="-compile" depends="-build-setup, -pre-build, -code-gen, -pre-compile">
 ...
</target>
```

  * Copy the target and his content into your own *build.xml* before this statement 
```xml
<import file="${sdk.dir}/tools/ant/build.xml">
```

  * Modify the classpath when javac is invoked by adding a fileset : 
```xml
<javac ... >
  ...
  <classpath>
    ...
    <fileset dir="compile-libs" includes="*.jar"/>
  </classpath>
  ...
</javac>
```

* At this time, you should be able to build you project using ant :
```bash
ant release
```


Possible problems
---------------
* If you put the two AndroidAnnotations jars in the __$PROJECT_ROOT$/libs__ you will certainly obtain this result : 
```
java.lang.IllegalArgumentException: already added: Lcom/googlecode/androidannotations/annotations/AfterViews;
```
_androidannotations-X.Y-api.jar_ is a subset of _androidannotations-X.Y.jar_. So each class in _androidannotations-X.Y-api.jar_ is present in _androidannotations-X.Y.jar_. 
In our case, this error is thrown when the dx command is invoked and two classes with the same name and package name are detected. To prevent this error you have to move androidannotations-X.Y.jar from the *$PROJECT_ROOT$/libs* folder to another folder. 

* Contact us using the [mailing list](http://groups.google.com/group/androidannotations), we'll try to help you.
  
Other resources 
---------------

* http://groups.google.com/group/androidannotations/browse_thread/thread/6292934fb03aef1a

* http://code.google.com/p/androidannotations/issues/detail?id=153#c1

What you should know before starting
-------------------------------------

AndroidAnnotations works by generating code at __compile time__. 

AndroidAnnotations provides two **jar**s:

* _androidannotations-X.Y.jar_ is needed to generate the code at compile time. There is no reason to keep this **jar** at **runtime** because:
  * Its code will never be executed at runtime.
  * It makes your **APK** size bigger than needed.
* _androidannotations-X.Y-api.jar_ only contains the code you need at runtime.

Prerequisites
------------

* This tutorial is based on the SDK v16. If you are using an other version, you will certainly need to adapt this tutorial.

* if you don't already have a **build.xml**, you can easily generate it: 
```bash
android update project --path "$PROJECT_ROOT$"
```

How to
------

* Create a new folder at the root of your project (**compile-libs** would be a good candidate) and put the _androidannotations-X.Y.jar_ in this folder.

* Put the _androidannotations-X.Y-**api**.jar_ in the __$PROJECT_ROOT$/libs__ 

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

Potential issues
---------------
* If you have just upgraded your SDK, the content of __$ANDROID_SDK_ROOT$/tools/ant/build.xml__ may be changed. The result is your ant build could be broken. The solution is to replace the content of the `-compile` target into the **build.xml** of your project by the new `-compile` target content defined into __$ANDROID_SDK_ROOT$/tools/ant/build.xml__ 
* If you put the two AndroidAnnotations jars in the __$PROJECT_ROOT$/libs__ you will encounter the following error: 
```
java.lang.IllegalArgumentException: already added: Lcom/googlecode/androidannotations/annotations/AfterViews;
```
_androidannotations-X.Y-api.jar_ is a subset of _androidannotations-X.Y.jar_. So each class in _androidannotations-X.Y-api.jar_ is present in _androidannotations-X.Y.jar_. 

This error is thrown when the dx command is invoked and two classes with the same name and package name are detected. To prevent this error you have to move *androidannotations-X.Y.jar* file away from the *$PROJECT_ROOT$/libs* folder. 

* Anything else ? Contact us on the [mailing list](http://groups.google.com/group/androidannotations), or [create an issue](https://github.com/excilys/androidannotations/issues), and we'll try to help you.
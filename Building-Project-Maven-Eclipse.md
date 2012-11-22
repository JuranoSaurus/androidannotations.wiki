## Notes
* Please read the [[Configuration]] page first
* Looking for a working example? See [this project](http://code.google.com/p/androidannotations/source/browse/maveneclipse).

## Creating / importing a project

Follow the [Getting Started](http://code.google.com/a/eclipselabs.org/p/m2eclipse-android-integration/wiki/GettingStarted) page of the **m2eclipse-android-integration** plugin to create / import your project as a **Maven + Android** project.

## Eclipse configuration
The [[Maven configuration|Maven]] enables **AndroidAnnotations** usage from the command line (e.g using `mvn package`). However, since Eclipse uses its own compiler, you also need to configure it.

You can configure Eclipse in three different ways:

* Manual configuration pointing to your local Maven Repo
* Manual configuration pointing to a downloaded Jar with dependencies
* Using Eclipse plugins

### Option 1: Manual configuration pointing to your local Maven Repo

* Right-click your project, choose **Properties**
* Go to **Java Compiler > Annotation Processing** and choose **Enable annotation processing**
* Go to **Java Compiler > Annotation Processing > Factory Path**
* Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations-api/X.X/androidannotations-api-X.X.jar`
* Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/sun/codemodel/codemodel/2.4.1/codemodel-2.4.1.jar`
* Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations/X.X/androidannotations-X.X.jar`
* Confirm the workspace rebuild

The previous manual configuration can also be created by adding the following files at the root of your project:

* _.factorypath_
```xml
<factorypath>
    <factorypathentry kind="PLUGIN" id="org.eclipse.jst.ws.annotations.core" enabled="true" runInBatchMode="false"/>
    <factorypathentry kind="VARJAR" id="M2_REPO/com/googlecode/androidannotations/androidannotations/X.X/androidannotations-X.X.jar" enabled="true" runInBatchMode="false"/>
    <factorypathentry kind="VARJAR" id="M2_REPO/com/googlecode/androidannotations/androidannotations-api/X.X/androidannotations-api-X.X.jar" enabled="true" runInBatchMode="false"/>
    <factorypathentry kind="VARJAR" id="M2_REPO/com/sun/codemodel/codemodel/2.4.1/codemodel-2.4.1.jar" enabled="true" runInBatchMode="false"/>
</factorypath>
```

* _.settings/org.eclipse.jdt.apt.core.prefs_
```
eclipse.preferences.version=1
org.eclipse.jdt.apt.aptEnabled=true
org.eclipse.jdt.apt.genSrcDir=.apt_generated
org.eclipse.jdt.apt.reconcileEnabled=true
```

### Option 2: Manual configuration pointing to a downloaded Jar with dependencies

> This configuration is similar to the [[configuration|Eclipse-Project-Configuration]] of the processor in Eclipse without Maven. The `androidannotations-X.X.jar` jar in the bundle already contains `androidannotations-api-X.X.jar` and `codemodel-2.4.1.jar`

* [[Download the zip bundle|download]]
* Put `androidannotations-X.X.X.jar` in a specific folder, such as `compile-libs`
* Right-click your project, choose **Properties**
Go to `Java Compiler > Annotation Processing` and choose `Enable annotation processing`
* Go to `Java Compiler > Annotation Processing > Factory Path` and add the processor JAR : `androidannotations-X.X.X.jar`.
* Confirm the workspace rebuild

## Option 3: Using Eclipse plugins
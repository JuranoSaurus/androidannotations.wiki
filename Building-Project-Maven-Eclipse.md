## Notes
* Please read the [[Configuration]] page first
* Looking for a working example? See [this project](http://code.google.com/p/androidannotations/source/browse/maveneclipse).

## Creating / importing a project

Follow the [Getting Started](http://code.google.com/a/eclipselabs.org/p/m2eclipse-android-integration/wiki/GettingStarted) page of the **m2eclipse-android-integration plugin** to create / import your project as a **Maven + Android** project.

## Eclipse configuration
The [[Maven configuration|Maven]] enables **AndroidAnnotations** usage from the command line (e.g using `mvn package`). However, since Eclipse uses its own compiler, you also need to configure it.

Here are the manual steps needed to enable annotation processing with AndroidAnnotations without having to install extra plugins:

1. Right-click your project, choose **Properties**
2. Go to **Java Compiler > Annotation Processing** and choose **Enable annotation processing**
3. Go to **Java Compiler > Annotation Processing > Factory Path**
4. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations-api/2.7/androidannotations-api-2.7.jar`
5. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/sun/codemodel/codemodel/2.4.1/codemodel-2.4.1.jar`
6. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations/2.7/androidannotations-2.7.jar`
4. Confirm the workspace rebuild
5. Done!

> A simpler process would be to [[download the zip bundle|download]] and add only the `androidannotations-2.7.jar` found in that bundle. This jar already contains `androidannotations-api-2.7.jar` and `codemodel-2.4.1.jar`

The previous manual configuration can also be created by adding the following files at the root of your project:

* _.factorypath_
```xml
<factorypath>
    <factorypathentry kind="PLUGIN" id="org.eclipse.jst.ws.annotations.core" enabled="true" runInBatchMode="false"/>
    <factorypathentry kind="VARJAR" id="M2_REPO/com/googlecode/androidannotations/androidannotations/2.7/androidannotations-2.7.jar" enabled="true" runInBatchMode="false"/>
    <factorypathentry kind="VARJAR" id="M2_REPO/com/googlecode/androidannotations/androidannotations-api/2.7/androidannotations-api-2.7.jar" enabled="true" runInBatchMode="false"/>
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

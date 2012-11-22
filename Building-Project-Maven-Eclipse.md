>Looking for a working example? See [this project](http://code.google.com/p/androidannotations/source/browse/maveneclipse).



## Create/Import a project

Follow the [Getting Started](http://code.google.com/a/eclipselabs.org/p/m2eclipse-android-integration/wiki/GettingStarted) page of the **m2eclipse-android-integration plugin** to create/import your project as a Maven+Android project.

## POM configuration
The **pom.xml** configuration is quite straightforward.

As well as the following dependencies:

```xml
<dependencies>
        <!-- [...] -->
	<dependency>
		<groupId>com.googlecode.androidannotations</groupId>
		<artifactId>androidannotations</artifactId>
		<version>2.7</version>
		<scope>provided</scope>
	</dependency>
	<dependency>
		<groupId>com.googlecode.androidannotations</groupId>
		<artifactId>androidannotations-api</artifactId>
		<version>2.7</version>
	</dependency>
</dependencies>
```

Make sure your project is built with Java 1.6:

```xml
<build>
	<plugins>
		<!-- [...] -->
		<plugin>
			<artifactId>maven-compiler-plugin</artifactId>
			<version>2.5.1</version>
			<configuration>
				<source>1.6</source>
				<target>1.6</target>
			</configuration>
		</plugin>
	</plugins>
</build>
```

## Eclipse configuration
The previous configuration enables **AndroidAnnotations** usage from the command line (e.g using `mvn package`). However, since Eclipse uses its own compiler, you'll also need to configure it.

The steps are quite simple though:

1. Right-click your project, choose **Properties**
2. Go to **Java Compiler > Annotation Processing** and choose **Enable annotation processing**
3. Go to **Java Compiler > Annotation Processing > Factory Path**
4. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations-api/2.7/androidannotations-api-2.7.jar`
5. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/sun/codemodel/codemodel/2.4.1/codemodel-2.4.1.jar`
6. Click on **Add Variable**, select **M2_REPO** and click on **Extend...**; then, select the following JAR : `com/googlecode/androidannotations/androidannotations/2.7/androidannotations-2.7.jar`
4. Confirm the workspace rebuild
5. Done!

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

## Snapshots

If you want to use snapshot versions of **AndroidAnnotations**, you should configure your project with the snapshot repository:

```xml

```xml
<dependencies>
        <!-- [...] -->
	<dependency>
		<groupId>org.androidannotations</groupId>
		<artifactId>androidannotations</artifactId>
		<version>3.0-SNAPSHOT</version>
		<scope>provided</scope>
	</dependency>
	<dependency>
		<groupId>org.androidannotations</groupId>
		<artifactId>androidannotations-api</artifactId>
		<version>3.0-SNAPSHOT</version>
	</dependency>
</dependencies>
<!-- [...] -->
<repositories>
	<repository>
		<id>snapshots-repository</id>
		<name>Sonatype oss snapshot repo</name>
		<url>https://oss.sonatype.org/content/repositories/snapshots</url>
	</repository>
</repositories>
```

## When using a central company repository

Some companies use a central nexus repository that works as a cache, so that all artifacts are downloaded from this repository to accelerate artifact download. Usually, you will find the following configuration in settings.xml :

```xml
<settings>
       <mirrors>
               <mirror>
                       <id>internal-repo</id>
                       <name>Maven 2 Repository</name>
                       <url>http://maven.mycompany.com/content/groups/mycompany</url>
                       <mirrorOf>*</mirrorOf>
               </mirror>
       </mirrors>
<!-- ... -->
</settings>
```

If you don't have access to the configuration of this repository to add **AndroidAnnotations**' repository, or if it takes time, don't panic, and change your settings.xml to match the following configuration :
```xml
<settings>
       <mirrors>
               <mirror>
                       <id>internal-repo</id>
                       <name>Maven 2 Repository</name>
                       <url>http://maven.mycompany.com/content/groups/mycompany</url>
                       <mirrorOf>*,!snapshots-repository</mirrorOf>
               </mirror>
       </mirrors>
       <profiles>
               <profile>
                       <id>AndroidAnnotationsRepository</id>
                       <activation>
                               <activeByDefault>true</activeByDefault>
                       </activation>
                       <repositories>
				<repository>
					<id>snapshots-repository</id>
					<name>Sonatype oss snapshot repo</name>
					<url>https://oss.sonatype.org/content/repositories/snapshots</url>
				</repository>
                       </repositories>
               </profile>
       </profiles>
</settings>
```

The key setting here is `<mirrorOf>*,!snapshots-repository</mirrorOf>`, it says : "download everything from the central repository, except artifacts coming from the **AndroidAnnotations** repository".
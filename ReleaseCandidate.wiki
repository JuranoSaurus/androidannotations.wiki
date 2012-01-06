>This page is deprecated, the [2.2 is out](ReleaseNotes)

**AndroidAnnotations 2.2 RC2** has been released to Maven Central. Please *test it*, and report *any bug*.

**[Download AndroidAnnotations 2.2-RC2](http://search.maven.org/remotecontent?filepath=com/googlecode/androidannotations/androidannotations/2.2-RC2/androidannotations-2.2-RC2.zip)**

## Main Changes since release 2.1.2

### AndroidAnnotations is on Maven Central

If you use Maven, you don't need to use our custom repository any more, because we now deploy our releases on Maven Central. So you only need this:

```xml
<dependencies>
        <!-- [...] -->
	<dependency>
		<groupId>com.googlecode.androidannotations</groupId>
		<artifactId>androidannotations</artifactId>
		<version>2.2-RC2</version>
		<scope>provided</scope>
	</dependency>
	<dependency>
		<groupId>com.googlecode.androidannotations</groupId>
		<artifactId>androidannotations</artifactId>
		<classifier>api</classifier>
		<version>2.2-RC2</version>
	</dependency>
</dependencies>
```

See [Old Issue 94](http://code.google.com/p/androidannotations/issues/detail?id=94).

### Rest API available

You can now easily create Rest clients in your AndroidAnnotations projects!

We build on top of the great Spring Android Rest Template, which provides a lot of goodies. AndroidAnnotations aims at using Spring Android Rest Template in an easy way. 

Here is a quick tutorial :

* Add [Spring Android Rest Template](http://www.springsource.org/spring-android) to your classpath
* Add a json or xml deserializing library to your classpath ([gson](http://code.google.com/p/google-gson/), [jackson](http://jackson.codehaus.org/), etc).
* Create an interface annotated with `@Rest`, that defines your services :

```java
@Rest("http://myrestapp.herokuapp.com/api/v1")
public interface MyRestClient {
	
	@Get("/book/{bookId}")
	Book getBook(String bookId);

       // You can add as many methods as you want, and use @Post, @Put, etc
	
	RestTemplate getRestTemplate();

}
```

* Inject an implementation in your activity with `@RestService`

```java
@EActivity
public class MyActivity extends Activity {
  @RestService
  MyRestClient restClient;
}
```

* You can also create an instance of the implementation manually. 

```java
MyRestClient restClient = new MyRestClient_();
```

See [Old Issue 55](http://code.google.com/p/androidannotations/issues/detail?id=55).

### @EViewGroup

If you create custom view groups, you can now use some features of AndroidAnnotations inside those viewgroups. Here is an example :

```java
@EViewGroup(R.layout.customViewGroup)
public class CustomViewGroup extends FrameLayout {

    @ViewById(R.id.title)
    TextView tv;

    @ViewById
    TextView subtitle;
    
    public CustomViewGroup(Context context, int i) {
        super(context);
    }

    @Click(R.id.title)
    public void title() {
    }

    @LongClick(R.id.title)
    public void titleLongClick() {
    }

    @Touch(R.id.title)
    public void titleTouched(MotionEvent e) {
    }
}
```

The content of customViewGroup.xml could be this :

```xml
<merge xmlns:android="http://schemas.android.com/apk/res/android" >
        
        <TextView  
                android:id="@+id/title"
            android:layout_width="fill_parent" 
            android:layout_height="wrap_content" 
            android:text="@string/hello"
            />
            
        <TextView  
                android:id="@+id/subtitle"
            android:layout_width="fill_parent" 
            android:layout_height="wrap_content" 
            android:text="@string/hello"
            />
            
</merge>
```

And you could then start using `CustomViewGroup_` in your other xml layout files.

See [Old Issue 113](http://code.google.com/p/androidannotations/issues/detail?id=113) & [Old Issue 63](http://code.google.com/p/androidannotations/issues/detail?id=63).

### Other changes

   * [Old Issue 93](http://code.google.com/p/androidannotations/issues/detail?id=93) : View binding & `@AfterViews` are executed every time setContentView is called
   * [Old Issue 95](http://code.google.com/p/androidannotations/issues/detail?id=95) : `@HtmlRes` & `@FromHtml` annotations to inject spanned html strings
   * [Old Issue 83](http://code.google.com/p/androidannotations/issues/detail?id=83) : `@Click` & friends with multiple id parameters
   * [Old Issue 107](http://code.google.com/p/androidannotations/issues/detail?id=107) : abstract annotated activities generate abstract activities instead of final activities
   * [Old Issue 111](http://code.google.com/p/androidannotations/issues/detail?id=111) : Convention over configuration can now do **camel case => snake case** conversion.
   * [Old Issue 104](http://code.google.com/p/androidannotations/issues/detail?id=104) : Support for `@OptionsMenu` and `@OptionsItems`
   * [Old Issue 127](http://code.google.com/p/androidannotations/issues/detail?id=127) : `@NoTitle` and `@Fullscreen` on activities
   * [Old Issue 87](http://code.google.com/p/androidannotations/issues/detail?id=87) : `@Trace` to trace methods and durations

For a more complete list of changes, see the [Release Notes](ReleaseNotes)

## Known Issues

### Exception in @Rest when using @Get without value

If you use `@Get` and forget to set the value, **AndroidAnnotations** crashes instead of just having the clean compile error.

See [Old Issue 134](http://code.google.com/p/androidannotations/issues/detail?id=134).

### Disable warning on @EActivity when the activity is abstract

**AndroidAnnotations** adds a warning to your activity when it's not registered in the `AndroidManifest.xml`, even if this activity is abstract

See [Old Issue 137](http://code.google.com/p/androidannotations/issues/detail?id=137).

### Provide setRestTemplate() implementation in @Rest

`@Rest` and `@RestService` are not really convenient to use when you need to provide a custom `RestTemplate`. This shouldn't be hard to implement thought..

See [Old Issue 135](http://code.google.com/p/androidannotations/issues/detail?id=135).

### Error: @EActivity can only be used on an element that extends android.app.Activity

If you use an abstract enhanced activity and do a clean build, it fails and leaves the project in quite a bad state.

See [Old Issue 133](http://code.google.com/p/androidannotations/issues/detail?id=133).

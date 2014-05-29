> Since AndroidAnnotations **3.1**

## The @Receiver annotation
The `@Receiver` let your code be notified of intents without having to declare and register a [`BroadcastReceiver`](http://developer.android.com/reference/android/content/BroadcastReceiver.html). 

````java
@EActivity
public class ActivityWithValidReceiver extends Activity {

  @Receiver(actions = "org.androidannotations.ACTION_1")
  protected void onAction1() {

  }
}
````

The `@Receiver` supports [activities](), [fragments]() and [services]().

### Registration
The annotation creates and registers programmatically a BroadcastReceiver. The registration may occur at: 
* **OnAttachOnDetach**
* **OnCreateOnDestroy**  
* **OnResumeOnPause**
* **OnStartOnStop**

### 

More information about the [@Receiver annotation](Receiving-broadcast).

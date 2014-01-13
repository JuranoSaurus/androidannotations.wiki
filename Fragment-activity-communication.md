> Since AndroidAnnotations 3.1

## Introduction
The `@Shared` and `@Share` annotations ease the sharing of complex objects between a `Fragment` and its container `Activity`.
The purpose of the `@Shared` and `@Share` annotations is to let activities expose some of their members to their fragments. 

The activity annotates with `@Share` the members that will be exposed to its children fragments.
The matching member of the fragment that is annotated with `@Shared` will then reference the activity shared member.

Those annotations let fragment have access to objects that live within the [activity lifecycle](http://developer.android.com/guide/components/activities.html#Lifecycle) like `SQLiteOpenHelper`.

## Sample

```java
@EActivity(R.layout.activity_main)
public class MainActivity extends Activity {

	@Share
	String param1 = "activity string";

	@Share
	Bundle param2;

	@Share
	@Bean
	MyBean bean;

	@Share
	int someInt = 42;

	@AfterInject
	void initInject() {
                // You can do custom member initialization here
		param2 = new Bundle();
		param2.putString("are we", "done?");
	}
}

````

And the fragment declares

````java
@EFragment(R.layout.fragment_main)
public class MainFragment extends Fragment {

	@Shared
	String param1 = "fragment string";

	@Shared
	Bundle param2;

	@Shared
	MyBean bean;

	@Shared
        String isNotSharedByActivity ; 

	@Shared
	int someInt = 42;

	@AfterViews
	void init() {
		// All the members are initialized and ready !
	}
}

````
The fragment shared members must have the *exact same name* as the ones that the activity shares.

The fragment shared member are initialized just before the `@AfterViews` callback. They *won't be* initialized for the `@AfterInject` callback.

If the parent activity doesn't share any members, the fragment shared members are left untouched.

If the parent activity shares members, then the fragment shared members will be resolved and initiliazed. Any member that doesn't match an activity shared member will be initialized with `null` and a warning will be displayed in the `logcat` console: 

````
The member 'isNotSharedByActivity' is not declared by the activity 'MainActivity' or is not annotated with @Share
````

## Primitive types and immutable objects
 
It goes without saying that shared member of primitive types (`int`, 'boolean`...) and shared immutable objects ('String`, 'Integer`...) will be successfully initialized with the parent activity values *but* any subsequent modifications won't be passed on.

## Memory management and fragment recycling

Sharing object instances between objects with [different lifecycles] (http://developer.android.com/guide/components/fragments.html#Creating) may create memory leaks. 
Also fragments can be reused by once they have been removed from the current layout.

For those reasons, all fragment shared members will be reset to null when the fragment is destroyed (`onDestroyView()` event), _whether the parent activity shares members or not_.

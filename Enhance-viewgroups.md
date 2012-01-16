> Since AndroidAnnotations **2.2**

Documentation is coming.
In the meanwhile, you can see a basic usage [here](https://github.com/excilys/androidannotations/blob/develop/AndroidAnnotations/functional-test-1-5/src/main/java/com/googlecode/androidannotations/test15/BasicComponent.java).

```java
@EViewGroup(R.layout.component)
public class BasicComponent extends FrameLayout {

	@ViewById(R.id.title)
	TextView tv;

	@ViewById
	TextView subtitle;

	public BasicComponent(Context context, int i) {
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

	@Override
	protected void onFinishInflate() {
		super.onFinishInflate();
	}

}
```
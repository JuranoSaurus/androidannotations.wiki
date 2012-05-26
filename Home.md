## Features

* **Simplified threading model**: annotate your methods to ensure they'll be executed on the UI thread or on a background thread.
* **Event binding**: annotate methods to handle events on views, no more ugly anonymous listener classes!
* **Dependency injection**: inject views, extras, system services, resources, and even custom objects and let AndroidAnnotations take care of the details.
* **Rest client**: define a client interface with a few annotations, and AndroidAnnotations takes care of the implementation details.
* AndroidAnnotations provide those good things and even more for **less than 50kb**, without any runtime [perf impact](https://github.com/excilys/androidannotations/wiki/FAQ#wiki-perf-impact)!


## Next step

* **Convinced?** [[Get started!|GettingStarted]]
* **Curious?** Read [[how it works|HowItWorks]]
* **Need proofs?** See the [[apps already using AndroidAnnotations|Apps using AndroidAnnotations]]
* **Looking for recipes?** Read [[the cookbook|Cookbook]]
* Quick **example** of how clear your code will be:

```java
@EActivity(R.layout.translate) // Sets content view to R.layout.translate
public class TranslateActivity extends Activity {

    @ViewById // Injects R.id.textInput
    EditText textInput;

    @ViewById(R.id.myTextView) // Injects R.id.myTextView
    TextView result;

    @AnimationRes // Injects android.R.anim.fade_in
    Animation fadeIn;

    @Click // When R.id.doTranslate button is clicked 
    void doTranslate() {
         translateInBackground(textInput.getText().toString());
    }

    @Background // Executed in a background thread
    void translateInBackground(String textToTranslate) {
         String translatedText = callGoogleTranslate(textToTranslate);
         showResult(translatedText);
    }
   
    @UiThread // Executed in the ui thread
    void showResult(String translatedText) {
         result.setText(translatedText);
         result.startAnimation(fadeIn);
    }

    // [...]
}
```
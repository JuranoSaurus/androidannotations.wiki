The id fields of the R inner classes of an Android project, such as `R.id.someId`, are `static final` constants. This allows us to use them in annotations parameter, which only accept compile time constant values.

To solve problems related to library projects, the Android team decided that the R inner classes fields of a library project would not be `static final` anymore. Which means we can't use them in annotations in library projects any more.

See this [thread](https://groups.google.com/d/topic/roboguice/qvY_GmZXtdg/discussion), this [ACRA issue](http://code.google.com/p/acra/issues/detail?id=85) and this [AA issue](https://github.com/excilys/androidannotations/issues/20) for more information.

> Since AndroidAnnotations 2.7
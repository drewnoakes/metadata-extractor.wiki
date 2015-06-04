[ProGuard](http://developer.android.com/tools/help/proguard.html) is a tool that shrinks, optimises and obfuscates code, and is commonly used in Android development to reduce the size of `.apk`.

Thanks to @black-snow for providing these settings:

```text
-keep class com.drew.** {*;}
-keep interface com.drew.** {*;}
-keep enum com.drew.** {*;}
```

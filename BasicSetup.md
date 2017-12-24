Note: this guide assumes you are using `com.android.tools.build:gradle:3.0.0` or later.

1. [Dependenices](BasicSetup#1-dependencies)
2. [Configuration](BasicSetup#2-configuration)

# 1. Dependencies
Everything you find in this section belongs into the `dependencies` block in your `build.gradle`:
```groovy
dependencies {
    //here
}
```
### Define ACRA Version
Add the following snippet (with the latest version)
```groovy
def acraVersion = '5.0.0'
```
### Choose sender
* **Http:**
```groovy
implementation "com.faendir.acra:acra-http:$acraVersion"
```
* **Email:**
```groovy
implementation "com.faendir.acra:acra-mail:$acraVersion"
```
* **Custom:**
```groovy
implementation "com.faendir.acra:acra-core:$acraVersion"
```
### Choose interaction
* **Dialog:**
```groovy
implementation "com.faendir.acra:acra-dialog:$acraVersion"
```
* **Notification:**
```groovy
implementation "com.faendir.acra:acra-notification:$acraVersion"
```
* **Toast:**
```groovy
implementation "com.faendir.acra:acra-toast:$acraVersion"
```
* **Silent:**

Add nothing.

### Optional Plugins
* **Limiter:** (limits how many reports acra sends from one device)
```groovy
implementation "com.faendir.acra:acra-toast:$acraVersion"
```

# 2. Configuration

If you don't already have an Application class, then create one. 
Apply the configuration to your Application class.

**Creating an Application class**
  * Create a new class in your package root.
  * Give it a name like: `MyApplication` extending from `android.app.Application` (or another subclass of that)
  * Update the `application` element in your AndroidManifest to reference the new class.

## Configuring ACRA - Compile time
Add annotations to your Application class and override the `attachBaseContext()` method to add `ACRA.init(this);`. In our newly created class, it looks like:

```java
    import org.acra.*;
    import org.acra.annotation.*;

    @AcraCore(buildConfigClass = BuildConfig.class)
    public class MyApplication extends Application {
        @Override
        protected void attachBaseContext(Context base) {
            super.attachBaseContext(base);

            // The following line triggers the initialization of ACRA
            ACRA.init(this);
        }
    }
```
I addition to the [`@AcraCore`](https://www.javadoc.io/page/com.faendir.acra/acra-core/latest/org/acra/annotation/AcraCore.html) annotation, each plugin you added in the dependencies step provides another annotation, which you have to add to activate and configure that plugin:
* [`@AcraHttpSender`](https://www.javadoc.io/page/com.faendir.acra/acra-http/latest/org/acra/annotation/AcraHttpSender.html)
* [`@AcraMailSender`](https://www.javadoc.io/page/com.faendir.acra/acra-mail/latest/org/acra/annotation/AcraMailSender.html)
* [`@AcraDialog`](https://www.javadoc.io/page/com.faendir.acra/acra-dialog/latest/org/acra/annotation/AcraDialog.html)
* [`@AcraNotification`](https://www.javadoc.io/page/com.faendir.acra/acra-notification/latest/org/acra/annotation/AcraNotification.html)
* [`@AcraToast`](https://www.javadoc.io/page/com.faendir.acra/acra-toast/latest/org/acra/annotation/AcraToast.html)
* [`@AcraLimiter`](https://www.javadoc.io/page/com.faendir.acra/acra-limiter/latest/org/acra/annotation/AcraLimiter.html)

---
_**Documentation has moved! Visit [acra.ch](https://www.acra.ch/docs/Setup) for versions 5.8 forward**_

---

0. [Prerequisites](BasicSetup#1-prerequisites)
1. [Dependencies](BasicSetup#1-dependencies)
    - [Sender](BasicSetup#choose-sender)
    - [Interaction](BasicSetup#choose-interaction)
    - [Other Plugins](BasicSetup#optional-plugins)
2. [Configuration](BasicSetup#2-configuration)
    - [Configuring ACRA - Compile time](BasicSetup#configuring-acra---compile-time)
    - [Configuring ACRA - Runtime (Application start)](BasicSetup#configuring-acra---runtime-application-start)

# 0. Prerequisites
This guide assumes you are using `com.android.tools.build:gradle:4.0.0` or later.

Acra requires java 8 (native, not RetroLambda or similar):
```groovy
android {
    ...
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
}
```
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
def acraVersion = '5.7.0'
```
### Choose sender
* **Http:**
```groovy
implementation "ch.acra:acra-http:$acraVersion"
```
* **Email:**
```groovy
implementation "ch.acra:acra-mail:$acraVersion"
```
* **Custom:**
```groovy
implementation "ch.acra:acra-core:$acraVersion"
```
More info: [Report Destinations](report-destinations)
### Choose interaction
* **Dialog:**
```groovy
implementation "ch.acra:acra-dialog:$acraVersion"
```
* **Notification:**
```groovy
implementation "ch.acra:acra-notification:$acraVersion"
```
* **Toast:**
```groovy
implementation "ch.acra:acra-toast:$acraVersion"
```
* **Silent:**

Add nothing.

More info: [Interactions](interactions)
### Optional Plugins
* **Limiter:** (limits how many reports acra sends from one device)
```groovy
implementation "ch.acra:acra-limiter:$acraVersion"
```

* **Advanced Scheduler:** [since 5.2.0-rc1] (controls when reports are sent (e.g. only on wifi) and can restart an application after a crash) 
```groovy
implementation "ch.acra:acra-advanced-scheduler:$acraVersion"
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
In addition to the [`@AcraCore`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraCore.html) annotation, each plugin you added in the dependencies step provides another annotation, which you have to add to activate and configure that plugin:
* [`@AcraHttpSender`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraHttpSender.html)
* [`@AcraMailSender`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraMailSender.html)
* [`@AcraDialog`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraDialog.html)
* [`@AcraNotification`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraNotification.html)
* [`@AcraToast`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraToast.html)
* [`@AcraLimiter`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraLimiter.html)
* [`@AcraScheduler`](https://www.acra.ch/javadoc/latest/org/acra/annotation/AcraScheduler.html)

For an example configuration see [annotation example](Examples#example-annotation-configuration)

## Configuring ACRA - Runtime (Application start)

Construct a [`CoreConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/CoreConfigurationBuilder.html) and pass it to `ACRA.init`:

```java
CoreConfigurationBuilder builder = new CoreConfigurationBuilder(this);
builder.setBuildConfigClass(BuildConfig.class).setReportFormat(StringFormat.JSON);
builder.getPluginConfigurationBuilder(ToastConfigurationBuilder.class).setResText(R.string.acra_toast_text);
ACRA.init(this, builder);
```

Please note that plugins are disabled if their respective annotation is not present. You can activate them by calling:
```java
builder.getPluginConfigurationBuilder(ToastConfigurationBuilder.class).setEnabled(true);
```

For an example configuration see [builder example](Examples#example-builder-configuration)

If you use both run- and compile-time configuration, compile-time values will serve as defaults for runtime configuration.

**Available plugin builders:**

* [`HttpSenderConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/HttpSenderConfigurationBuilder.html)
* [`MailSenderConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/MailSenderConfigurationBuilder.html)
* [`DialogConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/DialogConfigurationBuilder.html)
* [`NotificationConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/NotificationConfigurationBuilder.html)
* [`ToastConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/ToastConfigurationBuilder.html)
* [`LimiterConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/LimiterConfigurationBuilder.html)
* [`SchedulerConfigurationBuilder`](https://www.acra.ch/javadoc/latest/org/acra/config/SchedulerConfigurationBuilder.html)
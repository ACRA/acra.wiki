**If you found a bug in ACRA, please file an issue in the [Issues Tracker](https://github.com/ACRA/acra/issues). You can also post your questions or suggestions to the [Discussion Group](http://groups.google.com/group/acra-discuss).**

ACRA allows your Android application to send Crash Reports to various destinations:

  * **Deprecated** - a Google Docs spreadsheet (default and original behavior) - [please read this notice beforehand](Notice-on-Google-Form-Spreadsheet-usage)
  * your own server-side HTTP POST script
  * [various existing backends](Backends)
  * any other possible destination by implementing your own report sender
  * an email

When a crash occurs, you can choose and configure 4 different ways of interacting with the user:

  * Silent (default): ACRA actions are not visible. The crash report is sent and then the default android crash system does its job (Force Close dialog)
  * Toast: When the crash occurs, ACRA displays a [toast](http://developer.android.com/intl/fr/guide/topics/ui/notifiers/toasts.html) and simultaneously sends the report.
  * Notification: An optional toast is displayed on application crash, but the report is not sent immediately. A status bar notification is published warning the user that he should send a report. When selected, the notification displays a dialog asking for the authorization to send the report, with an optional user comment.
  * Dialog: **since 4.3.0b1**, allows to display a crash dialog without the need of a status bar notification. 

This tutorial will guide you through installing ACRA in your application project.

If you have any question or comment regarding ACRA, post a message on the [Discussion Group](http://groups.google.com/group/acra-discuss).

## Setting-up your project

Step by step installation of the ACRA library in an existing application project, with the simplest settings:
  * Add the dependency on [`acra-4.X.Y.aar`](http://search.maven.org/#search%7Cga%7C1%7Cch.acra) to your application.
  * Configure your Application class either declaratively (recommended) or programmatically.
  * Update your AndroidManifest

## Configure your Application class

If you don't already have an Application class, then create one. 
Apply the configuration to your Application class.

### Creating an Application class

    * Create a new class in your package root.
    * Give it a name like: `MyApplication`, make it extend `android.app.Application`
    * 

### Configuring ACRA - Declaratively


```java
    import org.acra.*;
    import org.acra.annotation.*;

    @ReportsCrashes(
        formUri = "http://www.backendofyourchoice.com/reportpath"
    )
    public class MyApplication extends Application {
    }
```
 * Then override the `onCreate()` method to add the ACRA init statement. In our newly created class, it looks like:

```java
    import org.acra.*;
    import org.acra.annotation.*;

    @ReportsCrashes(
        formUri = "http://www.backendofyourchoice.com/reportpath"
    )
    public class MyApplication extends Application {
        @Override
        public void onCreate() {
            super.onCreate();

            // The following line triggers the initialization of ACRA
            ACRA.init(this);
        }
    }
```

### Configuring ACRA - programmatically

You can also configure ACRA programmatically, or even partially declaratively and partially programmatically.


```java
    import org.acra.ACRA;
    import org.acra.configuration.*;

    public class MyApplication extends Application {
        @Override
        public void onCreate() {
            super.onCreate();

            // Create an ACRAConfigruation and populate it with any values declared via the `@ReportCrashes` annotation.
            final ACRAConfiguration config = new ACRAConfigurationFactory().create(this);

            // Configure ACRA as required.
            config.setFoo(bar);

            // Initialise ACRA
            ACRA.init(this);
        }
    }
```


## Update AndroidManifest

AndroidManifest needs to have the following modified
    * Application element needs to point to your Application class.
    * SenderService needs to be declared.
    * `Internet` permission needs to be declared if you are sending other than by email.

### Configuring the Application element

Edit `AndroidManifest.xml`, it will have an `application` element. You need to configure the `android:name` attribute to point to your Application class (put the full name with package if the application class package is not the same as manifest root element declared package):
```xml
<application android:icon="@drawable/icon" android:label="@string/app_name"
                android:name="MyApplication">
```

### Declaring the SenderService

ACRA (4.8+) uses the SenderService to send reports so it needs to be configured in your AndroidManifest. 

If you are using manifest merging then the SenderService will be automatically included for you.
Otherwise you will also need to configure a service that will send the reports. It should look like:
```
        <service
            android:name="org.acra.sender.SenderService"
            android:exported="false"
            android:process=":acra" />
```
NB the **android:process** ensures that the service runs in the *:acra* process. The intent is that that process is different from the default process for your application to ensure that the reports can be sent even though your app will be in shutdown mode if it has crashed.


### Declaring the `internet` permission

If any of your senders require internet permission to deliver reports then add that to the manifest. NB if you have specified a target URL then you will be using the HttpSender and will **require** the internet permission.

```xml
<uses-permission android:name="android.permission.INTERNET"></uses-permission>
```

> Please note that depending on the backend you selected, some additional parameters may be required. Please refer to
> the backend documentation.



## Is that all?

First of all, you should read [Reports content](AdvancedUsage#reports-content) for an explanation of the data collected
by ACRA.

ACRA is designed to work with the simplest possible setup. But there are lots of configurable items, all described in
the [Advanced Usage Guide](AdvancedUsage). Among them:

  * **[User interaction mode](AdvancedUsage#user-interaction)**:
    * **SILENT (default)**: with the basic setup, ACRA sends reports silently, without warning your users, and lets the system display the native Force Close dialog (which may include Android Market Send Report button on android 2.1+ devices... if your app has been downloaded from the market).
    * **[TOAST](AdvancedUsage#toast-notification)**: displays a [Toast](http://developer.android.com/intl/fr/reference/android/widget/Toast.html) with the text of your choice when the app crashes but doesn't allow your user to prevent reports from being sent (but you can setup a SharedPreference item).
    * **[NOTIFICATION](AdvancedUsage#status-bar-notification )**: displays a Toast when the app crashes, then a notification in the status bar asking your user to send a report. When the notification is selected, a Dialog asks for authorization + optional user comment.
    * **[DIALOG](AdvancedUsage#dialog )**: displays a Toast when the app crashes, then displays a Dialog on application restart asking for authorization + optional user comment.

  * **[Reports destination](AdvancedUsage#reports-destination)**:
    * **[Custom server script](AdvancedUsage#sending-reports_to_your_own_self-hosted_script)**: if you want to have better control over the reports, you can implement your own server-side script to handle reports and host it somewhere else. Then you can configure ACRA to send reports to this script.
    * **[E-mail](AdvancedUsage#sending-reports-by-email)**: if your application does not require internet permission and you don't want to add it only for crash reporting, you can configure ACRA to send reports by e-mail. This means that when a crash occurs, the user has to choose the e-mail app he prefers before reviewing the crash report and sending it.
    * **[Any destination you can imagine](AdvancedUsage#implementing-your-own-sender)**: there is a simple Interface you can implement to provide your own report sender to ACRA. ACRA gives your class the report data, you do whatever you want with it.

  * **[Reports content](AdvancedUsage#reports-content)**: ACRA provides extensive device information and state data in default reports. In addition, you can:
    * [Add custom variable states or traces](AdvancedUsage#adding-your-own-variables-content-or-traces-in-crash-reports)
    * [Add logcat, eventlog or radiolog extracts](AdvancedUsage#adding-logcat-eventlog-or-radiolog-extracts-to-reports)
    * [Add DropBoxManager events](AdvancedUsage#adding-dropboxmanager-events-to-your-reports)
    * [Add Device unique ID](AdvancedUsage#adding-the-device-unique-id-to-your-reports)
    * [Choosing which fields to be included in reports](AdvancedUsage#choosing-which-fields-to-be-included-in-reports)

  * **[User preferences](AdvancedUsage#letting-your-users-control-acra)**: you can add to your app preferences screen some items to let users control ACRA's behavior and reports content:
    * [Enable/disable sending reports](AdvancedUsage#enabledisable-acra)
    * [Enable/disable sending system logs](AdvancedUsage#enabledisable-system-logs)
    * [Enable/disable sending device unique id](AdvancedUsage#enabledisable-including-deviceid)
    * [Add an e-mail address to allow the developer to contact the user](AdvancedUsage#set-an-email-address-to-be-added-to-reports)
    * [Always accept sending reports](AdvancedUsage#enabledisable-auto-accept-reports) (for `NOTIFICATION` mode)

  * **[Dynamic Configuration](AdvancedUsage#dynamic-configuration)**
**All ACRA bug reports should be filed in the [Issues Tracker](https://github.com/ACRA/acra/issues). You can also post your questions or suggestions to the [Discussion Group](http://groups.google.com/group/acra-discuss).** 

ACRA allows your Android application to send Crash Reports to various destinations:

  * a Google Docs spreadsheet (default and original behavior) - [please read this notice beforehand](Notice-on-Google-Form-Spreadsheet-usage)
  * an email
  * your own server-side HTTP POST script
  * any other possible destination by implementing your own report sender

When a crash occurs, you can choose and configure 4 different ways of interacting with the user:

  * Silent (default): ACRA actions are not visible. The crash report is sent and then the default android crash system does its job (Force Close dialog)
  * Toast: When the crash occurs, ACRA displays a [toast](http://developer.android.com/intl/fr/guide/topics/ui/notifiers/toasts.html) and simultaneously sends the report.
  * Notification: An optional toast is displayed on application crash, but the report is not sent immediately. A status bar notification is published warning the user that he should send a report. When selected, the notification displays a dialog asking for the authorization to send the report, with an optional user comment.
  * Dialog: **since 4.3.0b1**, experimental, allows to display a crash dialog without the need of a status bar notification. 

This tutorial will guide you through installing ACRA in your application project.

If you have any question or comment regarding ACRA, post a message on the [Discussion Group](http://groups.google.com/group/acra-discuss).

## Setting-up your project <a name="Setting-up_your_project" href="#Setting-up_your_project">#</a>

> These instructions make you use a GoogleDocs Spreadsheet as the storage for your reports. Be aware that there are some limitations to this usage and [read this notice carefully](Notice-on-Google-Form-Spreadsheet-usage).

Step by step installation of the ACRA library in an existing application project, with the simplest settings:
  * Get https://github.com/downloads/ACRA/acra/acra-4.4.0.zip and open the archive 
  * Login to your Google Docs account
  * Import the `CrashReports-template.csv` contained in the archive (acra-4.X.Y/doc), with conversion enabled
  * Open the imported document
  * Rename it as you like
  * In the Google Docs menu, click on Tools / Create a legacy form
  * Add anything in the form description just to enable the *Save* button
    * If you are using a private Google Apps domain, make sure to *uncheck* the option "Require yourdomain.com sign-in to view this form."
  * Save the form
  * Copy the `formkey` value displayed in the link at the bottom of the form creation page
[[files/captures/formkey.png]]
  * Open your Eclipse project
  * Create a `libs` folder
  * Add the `acra-4.X.Y.jar` from the archive (acra-4.X.Y/build) in the `libs` folder
  * Right-click on the jar file / add to build path (should be done automatically if your Eclipse and ADT are up to date)
  * Create a new class in your package root _If your app already contains an Application subclass, add ACRA to this class._
    * Give it a name like: `MyApplication`, make it extend `android.app.Application`
    * Above the declaration of the `MyApplication` class, add the `@ReportsCrashes` annotation with your Google Docs `formKey` as a parameter 

```java
    import org.acra.*;
    import org.acra.annotation.*;

    @ReportsCrashes(formKey = "dGVacG0ydVHnaNHjRjVTUTEtb3FPWGc6MQ") 
    public class MyApplication extends Application {
    }
```
    * In the `MyApplication` class, override the `onCreate()` method to add the ACRA init statement
```java
    @Override
    public void onCreate() {
        super.onCreate();

        // The following line triggers the initialization of ACRA
        ACRA.init(this);
    }
```
  * Open the android manifest editor (`AndroidManifest.xml`)
    * In the **Application tab**, click on the **Browse** button next to the **Name** field
    * Select your newly created Application class (`MyApplication`).
    This adds an `android:name` attribute to your `application` element like this (put the full name with package if the application class package is not the same as manifest root element declared pakage):
```xml
<application android:icon="@drawable/icon" android:label="@string/app_name"
                android:name="MyApplication">
```
    * In the **Permissions** tab, add a **Uses Permission** object with value `android.permission.INTERNET`.
    This adds the following element as a child of the `manifest` element:
```xml
<uses-permission android:name="android.permission.INTERNET"></uses-permission>
```
  * **THE END** - next time your application crashes, it adds a line to your Google Docs spreadsheet :-).

**Bonus :** Google Docs spreadsheet allow to configure notifications on changes. Just set your preferences in  : Share (Top right button) / Set notification rules and get notified by mail when reports are sent !

Spreadsheet default cells alignment is bottom left... select all cells and choose top left alignment:
[[files/captures/acra-cells-align.png]]

## Is that all? <a name="Is_that_all" href="#Is_that_all">#</a>

First of all, you should read [Reports content](AdvancedUsage#wiki-Reports_Content) for an explanation of the data collected by ACRA.

ACRA is designed to work with the simplest possible setup. But there are lots of configurable items, all described in the [Advanced Usage Guide](AdvancedUsage):

  * **[User interaction mode](AdvancedUsage#wiki-User_Interaction)**: 
    * **SILENT (default)**: with the basic setup, ACRA sends reports silently, without warning your users, and lets the system display the native Force Close dialog (which may include Android Market Send Report button on android 2.1+ devices... if your app has been downloaded from the market).
    * **[TOAST](AdvancedUsage#wiki-Toast_Notification)**: displays a [Toast](http://developer.android.com/intl/fr/reference/android/widget/Toast.html) with the text of your choice when the app crashes but doesn't allow your user to prevent reports from being sent (but you can setup a SharedPreference item).
    * **[NOTIFICATION](AdvancedUsage#wiki-Status_bar_notification )**: displays a Toast when the app crashes, then a notification in the status bar asking your user to send a report. When the notification is selected, a Dialog asks for authorization + optional user comment.
    * **[DIALOG](AdvancedUsage#wiki-Dialog )**: displays a Toast when the app crashes, then displays a Dialog on application restart asking for authorization + optional user comment.

  * **[Reports destination](AdvancedUsage#wiki-Reports_destination)**:
    * **GoogleDocs Form (default)**: the most used (and default) destination for crash reports with ACRA is a GoogleDocs Form. The data is stored in a GoogleDocs spreadsheet. This allows you to setup crash reporting without having to care about implementing a server-side script and find good quality (cheap) hosting. You use Google's infrastructure, for free.
    * **[Custom server script](AdvancedUsage#wiki-Sending_reports_to_your_own_self-hosted_script)**: if you want to have better control over the reports, you can implement your own server-side script to handle reports and host it somewhere else. Then you can configure ACRA to send reports to this script.
    * **[E-mail](AdvancedUsage#wiki-Sending_reports_by_email)**: if your application does not require internet permission and you don't want to add it only for crash reporting, you can configure ACRA to send reports by e-mail. This means that when a crash occurs, the user has to choose the e-mail app he prefers before reviewing the crash report and sending it.
    * **[Any destination you can imagine](AdvancedUsage#wiki-Implementing_your_own_sender)**: there is a simple Interface you can implement to provide your own report sender to ACRA. ACRA gives your class the report data, you do whatever you want with it.

  * **[Reports content](AdvancedUsage#wiki-Reports_Content)**: ACRA provides extensive device information and state data in default reports. In addition, you can:
    * [Add custom variable states or traces](AdvancedUsage#wiki-Adding_your_own_variables_content_or_traces_in_crash_reports)
    * [Add logcat, eventlog or radiolog extracts](AdvancedUsage#wiki-Adding_logcat,_eventlog_or_radiolog_extracts_to_reports)
    * [Add DropBoxManager events](AdvancedUsage#wiki-Adding_DropBoxManager_events_to_your_reports)
    * [Add Device unique ID](AdvancedUsage#wiki-Adding_the_Device_Unique_ID_to_your_reports)
    * [ Choosing which fields to be included in reports](AdvancedUsage#wiki-Choosing_which_fields_to_be_included_in_reports)

  * **[User preferences](AdvancedUsage#wiki-Letting_your_users_control_ACRA)**: you can add to your app preferences screen some items to let users control ACRA's behavior and reports content:
    * [Enable/disable sending reports](AdvancedUsage#wiki-Enable/disable_ACRA)
    * [Enable/disable sending system logs](AdvancedUsage#wiki-Enable/disable_system_logs)
    * [Enable/disable sending device unique id](AdvancedUsage#wiki-Enable/disable_including_DeviceID)
    * [Add an e-mail address to allow the developer to contact the user](AdvancedUsage#wiki-Set_an_email_address_to_be_added_to_reports)
    * [Always accept sending reports](AdvancedUsage#wiki-Enable/disable_auto_accept_reports) (for `NOTIFICATION` mode)

  * **[Dynamic Configuration](AdvancedUsage#wiki-Dynamic_Configuration)**
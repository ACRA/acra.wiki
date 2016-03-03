Step by step installation of the ACRA library in an existing application project, with the simplest settings:
  * Add the dependency on [`acra-4.X.Y.aar`](http://search.maven.org/#search%7Cga%7C1%7Cch.acra) to your application.
  * Configure your Application class either declaratively (recommended) or programmatically.
  * Update your AndroidManifest

# Configure your Application class

If you don't already have an Application class, then create one. 
Apply the configuration to your Application class.

**Creating an Application class**
  * Create a new class in your package root.
  * Give it a name like: `MyApplication`, make it extend `android.app.Application`
  * Update the `application1 element in your AndroidManifest to reference the new class.

## Configuring ACRA - Declaratively

Add a `@ReportsCrashes` annotation to your Application class and then override the `onCreate()` method to add `ACRA.init(this);`. In our newly created class, it looks like:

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

## Configuring ACRA - programmatically

You can also configure ACRA programmatically, or even partially declaratively and partially programmatically.


```java
    import org.acra.ACRA;
    import org.acra.configuration.*;

    public class MyApplication extends Application {
        @Override
        public void onCreate() {
            super.onCreate();

            // Create an ConfigurationBuilder. It is prepopulated with values specified via annotation.
            // Set any additional value of the builder and then use it to construct an ACRAConfiguration.
            final ACRAConfiguration config = new ConfigurationBuilder(this)
                .setFoo(foo)
                .setBar(bar)
                .build();

            // Initialise ACRA
            ACRA.init(this, config);
        }
    }
```

## Configuring ACRA - where ContentProviders are used

The onCreate method of a ContentProvider, is called before the application class's onCreate method, and therefore before ACRA has been initialised. Trying to use ACRA reporting from the content provider would then generate the following error message

**java.lang.IllegalStateException: Cannot access ErrorReporter before ACRA#init**

This can be resolved by moving the ACRA init method call within the application class as follows 

```java
   @Override
   protected void attachBaseContext(Context base) {
       super.attachBaseContext(base);

       ACRA.init(this);
       // some of your own operations before content provider will launch
   }
```

# Update AndroidManifest

AndroidManifest needs to have the following modified
  * Application element needs to point to your Application class.
  * SenderService needs to be declared.
  * `Internet` permission needs to be declared if you are sending other than by email.

## Configuring the Application element

Edit `AndroidManifest.xml`, it will have an `application` element. You need to configure the `android:name` attribute to point to your Application class (put the full name with package if the application class package is not the same as manifest root element declared package):
```xml
<application android:icon="@drawable/icon" android:label="@string/app_name"
                android:name="MyApplication">
```

## Declaring the SenderService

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


## Declaring the `internet` permission

If any of your senders require internet permission to deliver reports then add that to the manifest. NB if you have specified a target URL then you will be using the HttpSender and will **require** the internet permission.

```xml
<uses-permission android:name="android.permission.INTERNET"></uses-permission>
```

> Please note that depending on the backend you selected, some additional parameters may be required. Please refer to
> the backend documentation.


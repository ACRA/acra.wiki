---
_**Documentation has moved! Visit [acra.ch](https://www.acra.ch/docs/Setup) for versions 5.8 forward**_

---

## Contents
 - [Instant Run](Troubleshooting-guide#instant-run)
 - [Legacy Multidex](Troubleshooting-Guide#legacy-multidex)
 - [WAKE_LOCK](Troubleshooting-Guide#wake_lock)
 - [Application.onCreate()](Troubleshooting-Guide#applicationoncreate)

## Instant Run

We cannot guarantee ACRA will work with instant run enabled. ALways try to reproduce an error with instant run disabled before reporting it. 

## Legacy Multidex

If you are using legacy multidex, ensure that `ACRA.init(...)` is called **after** `Multidex.install()`.

## WAKE_LOCK

ACRA **5.1** is using `android.permission.WAKE_LOCK` with `maxSdkVersion="25"`. If you need this permission also in higher versions, you need to use the following declaration:
```xml
<uses-permission android:name="android.permission.WAKE_LOCK" tools:node="replace"/>
```
or just upgrade to **5.2.0** or higher

## Application.onCreate()

ACRA uses the `SenderService` to send crash reports. The `SenderService` runs in a **separate process** to ensure that reports can be sent even when your own VM is dying from an unhandled exception. This means that a new instance of your application will be started and `Application.onCreate()` will be called again. If you are performing once only tasks in `Application.onCreate()` then check the name of the current process and don't do them if the process name is `:acra`. You can use `ACRA.isACRASenderServiceProcess()` for this.
## Implementing an extension
Create a class extending one of the supported interfaces. 

It has to be `public` and have a zero-argument public constructor (as a result, it cannot be an inner class).

E.g.
```java
public MyAdmin implements ReportingAdministrator {
    public MyAdmin() {
        Log.d("MyAdmin", "MyAdmin was loaded");
    }
}
```
Supported Extensions are [`Collector`](https://www.faendir.com/wordpress/acra-javadoc/org/acra/collector/Collector.html), [`ReportInteraction`](https://www.faendir.com/wordpress/acra-javadoc/org/acra/interaction/ReportInteraction.html), [`ReportingAdministrator`](https://www.faendir.com/wordpress/acra-javadoc/org/acra/config/ReportingAdministrator.html), [`ReportSenderFactory`](https://www.faendir.com/wordpress/acra-javadoc/org/acra/sender/ReportSenderFactory.html) and [`ConfigurationBuilderFactory`](https://www.faendir.com/wordpress/acra-javadoc/org/acra/config/ConfigurationBuilderFactory.html).
## Registering an extension
Choose one of the following alternatives:
### By annotation

Add the following dependency to your `build.gradle`:
```groovy
compileOnly "com.google.auto.service:auto-service:1.0-rc4"
```
Then annotate your extension with the following:
```java
@AutoService(Extension.class)
```
E.g.

```java
@AutoService(ReportingAdministrator.class)
public MyAdmin implements ReportingAdministrator {
```
### By file
See [ServiceLoader](https://developer.android.com/reference/java/util/ServiceLoader.html) for manual provider registration
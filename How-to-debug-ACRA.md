---
_**Documentation has moved! Visit [acra.ch](https://www.acra.ch/docs/Setup) for versions 5.8 forward**_

---

# Gathering logs

1. Enable dev logging by inserting this snippet before `ACRA.init`: 
```java
ACRA.DEV_LOGGING = true;
```
2. Create a new logcat filter, with log tag parameter `ACRA`.
![logcat filter](files/captures/logcat_filter.png)

3. If you want to report a bug or get help, stop your app and clear your logcat. Then start your app and do whatever you want to show, e.g. let it crash. Post all logs using the filter you created in 2.

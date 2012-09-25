## Report Content <a name="Report_Content" href="#Report_Content">#</a>

Here is a description of all fields contained in ACRA's reports. Most of them are always filled, some might require extra configuration or system permissions.

### REPORT_ID <a name="REPORT_ID" href="#REPORT_ID">#</a>
_**Since: 4.0 - Default: Yes**_

A unique identifier for this report. If you receive 2 reports with the same ID then ACRA sent the same report twice. Most of the time this happens on poor network conditions.

### APP_VERSION_CODE <a name="APP_VERSION_CODE" href="#APP_VERSION_CODE">#</a>
_**Since: 1.0 - Default: Yes**_

Application version code. This is the incremental integer version code
used to differentiate versions on the android market.
  
See [`PackageInfo.versionCode`](http://developer.android.com/reference/android/content/pm/PackageInfo.html#versionCode).

### APP_VERSION_NAME <a name="APP_VERSION_NAME " href="#APP_VERSION_NAME ">#</a>
_**Since: 1.0 - Default: **Yes_
  
Application version name.
  
See [`PackageInfo.versionName`](http://developer.android.com/reference/android/content/pm/PackageInfo.html#versionName).
  
### PACKAGE_NAME <a name="PACKAGE_NAME " href="#PACKAGE_NAME ">#</a>
_**Since: 1.0 - Default: Yes**_

Application package name.
  
See [`Context.getPackageName()`](http://developer.android.com/reference/android/content/Context.html#getPackageName()).

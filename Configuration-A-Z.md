_**IN WORK**_
***


**Table of Contents**

- [formUri](Configuration-A-Z#formuri)
- [includeDropBoxSystemTags](Configuration-A-Z#includedropboxsystemtags)
- [mode](Configuration-A-Z#mode)
- [resDialogCommentPrompt](Configuration-A-Z#resdialogcommentprompt)
- [resDialogEmailPrompt](Configuration-A-Z#resdialogemailprompt)
- [resDialogIcon](Configuration-A-Z#resdialogicon)
- [resDialogNegativeButtonText](Configuration-A-Z#resdialognegativebuttontext)
- [resDialogOkToast](Configuration-A-Z#resdialogoktoast)
- [resDialogPositiveButtonText](Configuration-A-Z#resdialogpositivebuttontext)
- [resDialogText](Configuration-A-Z#resdialogtext)
- [resDialogTheme](Configuration-A-Z#resdialogtheme)
- [resDialogTitle](Configuration-A-Z#resdialogtitle)
- [resNotifIcon](Configuration-A-Z#resnotificon)
- [resNotifText](Configuration-A-Z#resnotiftext)
- [resNotifTickerText](Configuration-A-Z#resnotiftickertext)
- [resNotifTitle](Configuration-A-Z#resnotiftitle)
- [resToastText](Configuration-A-Z#restoasttext)
- [sharedPreferencesName](Configuration-A-Z#sharedpreferencesname)
- [sharedPreferencesMode](Configuration-A-Z#sharedpreferencesmode)

## formUri

Specify the report destination. See also [Backends](Backends)

Equivalent `ConfigurationBuilder.setFormUri`

## mode

See [User Interaction](AdvancedUsage#user-interaction)

Equivalent `ConfigurationBuilder.setReportingInteractionMode`

## resDialogPositiveButtonText

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the label of positive button in the crash dialog.

If not provided, defaults to `android.R.string.ok`.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogPositiveButtonText`

## resDialogNegativeButtonText

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the label of negative button in the crash dialog.

If not provided, defaults to `android.R.string.cancel`.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogNegativeButtonText`

## resDialogCommentPrompt

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the user comment input label in the crash dialog.

If not provided, the input field is not shown.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogCommentPrompt`

## resDialogEmailPrompt

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the user email adress input label in the crash dialog.

If not provided, the input field is not shown.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogEmailPrompt`

## resDialogIcon

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the icon in the crash dialog.

If not provided, defaults to `android.R.drawable.ic_dialog_alert`.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogIcon`

## resDialogOkToast

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the Toast text triggered when the user accepts to send a report in the crash dialog.

If not provided, the Toast is not shown.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogOkToast`

## resDialogText

**Required** for `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION` if `reportDialogClass` is not set or extends from `CrashReportDialog`.

Resource id for the text in the crash dialog.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogText`

## resDialogTitle

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the title in the crash dialog.

If not provided, does not show any title.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogTitle`

## resDialogTheme

Use with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION`

Resource id for the theme of the crash dialog.

If not provided, defaults to `android.R.style.Theme_Dialog`.

See also [Dialog](AdvancedUsage#dialog)

Equivalent `ConfigurationBuilder.setResDialogTheme`

## resNotifIcon

Use with `ReportingInteractionMode.NOTIFICATION`

Resource id for the icon in the status bar notification.

If not provided, defaults to `android.R.drawable.stat_notify_error`.

See also [Notification](AdvancedUsage#status-bar-notification)

Equivalent `ConfigurationBuilder.setResNotifIcon`

## resNotifText

**Required** for `ReportingInteractionMode.NOTIFICATION`

Resource id for the text in the status bar notification.

See also [Notification](AdvancedUsage#status-bar-notification)

Equivalent `ConfigurationBuilder.setResNotifText`

## resNotifTickerText

**Required** for `ReportingInteractionMode.NOTIFICATION`

Resource id for the ticker text in the status bar notification.

See also [Notification](AdvancedUsage#status-bar-notification)

Equivalent `ConfigurationBuilder.setResNotifTickerText`

## resNotifTitle

**Required** for `ReportingInteractionMode.NOTIFICATION`

Resource id for the title in the status bar notification.

See also [Notification](AdvancedUsage#status-bar-notification)

Equivalent `ConfigurationBuilder.setResNotifTitle`

## resToastText

**Required** for `ReportingInteractionMode.TOAST`. May be used with `ReportingInteractionMode.DIALOG` or `ReportingInteractionMode.NOTIFICATION` 

Resource id for the Toast text triggered when the application crashes. This is displayed while the report is being created, before a possible dialog/notification appears. This allows the user to know what is happening just before the application is terminated.

See also [Toast](AdvancedUsage#toast-notification)

Equivalent `ConfigurationBuilder.setResNotifTitle`

## sharedPreferencesName

Name of the SharedPreferences that will host ACRA settings you can make accessible to your users through a preferences screen:
* `ACRA.PREF_DISABLE_ACRA` or `ACRA.PREF_ENABLE_ACRA`
* `ACRA.PREF_ALWAYS_ACCEPT`
* `ACRA.PREF_ENABLE_DEVICE_ID`
* `ACRA.PREF_ENABLE_SYSTEM_LOGS`

If not provided, defaults to the application default SharedPreferences, as retrieved with `PreferenceManager.getDefaultSharedPreferences(Context)`.

See also [User control](AdvancedUsage#letting-your-users-control-acra)

Equivalent `ConfigurationBuilder.setSharedPreferencesName`

## sharedPreferencesMode

Use **only** in conjunction with `sharedPreferencesName`.

Mode of the custom SharedPreference.

If not provided, defaults to `Context.MODE_PRIVATE`.

See also [User control](AdvancedUsage#letting-your-users-control-acra)

Equivalent `ConfigurationBuilder.setSharedPreferencesMode`

## includeDropBoxSystemTags

If enabled, DropBox events collection will include system tags:
* system_app_anr
* system_app_wtf
* system_app_crash
* system_server_anr
* system_server_wtf
* system_server_crash
* BATTERY_DISCHARGE_INFO
* SYSTEM_RECOVERY_LOG
* SYSTEM_BOOT
* SYSTEM_LAST_KMSG
* APANIC_CONSOLE
* APANIC_THREADS
* SYSTEM_RESTART
* SYSTEM_TOMBSTONE
* data_app_strictmode

If not provided, defaults to `false`.

See also [DropBoxManager](AdvancedUsage#adding-dropboxmanager-events-to-your-reports)

Equivalent `ConfigurationBuilder.setSharedPreferencesMode`

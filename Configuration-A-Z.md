_**IN WORK**_
***


**Table of Contents**

- [formUri](Configuration-A-Z#formuri)
- [mode](Configuration-A-Z#mode)
- [resDialogNegativeButtonText](Configuration-A-Z#resdialognegativebuttontext)
- [resDialogPositiveButtonText](Configuration-A-Z#resdialogpositivebuttontext)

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

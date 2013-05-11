## No more Google Forms

Using Google Forms as an ACRA backend has been a nice free solution when starting android development.
Though, Google asked us to stop using this solution and it won't be supported in future releases.

[You can read more details on this topic here.](Notice-on-Google-Form-Spreadsheet-usage)

## Official backend

  * [Acralyzer](http://github.com/ACRA/acralyzer) is the new **open source** backend created by the author of ACRA. Still in
    early development stage but already more usable than the GoogleDocs spreadsheet solution.

## Alternative backends

As an open source projects, ACRA welcomes all initiatives to integrate its reports in any other backend/analysis tool.

Here is a list of solutions we are aware of.

### Free solutions

Google AppEngine hosting:
  * [acra-reporter](https://code.google.com/p/acra-reporter/) - open source AppEngine backend by Matthew Winters

PHP Hosting:
  * The [Simplest PHP ACRA backend](https://gist.github.com/KevinGaudin/5560305) just writes each received report to a
    single file.
  * [CrashReportsViewer](https://github.com/BenoitDuffez/crashreportsviewer) opensource PHP backend by [Benoit Duffez](https://plus.google.com/108948613775343769413)
  * [Crash Report Dashboard](https://github.com/Leandros/CrashReportDashboard) open source PHP backend for ACRA by [Arvid Gerstmann](https://plus.google.com/107977664598327468897).
  * [X2ON's Android ACRA Server](https://github.com/x2on/android-acra-server) + [sender](https://github.com/x2on/android-acra-json-sender) by [Felix Schulze](https://www.felixschulze.de/) / [X2ON](http://www.x2on.de/)

Rails Hosting:
  * [Acracadabra](http://livefront.github.com/acracadabra/) forwards reports to an email address. Allows to receive reports by mail without going through an intent (and user action to send the mail)

### Commercial solutions

  * [Bugsense](http://www.bugsense.com) Android, iOS, AppEngine and Windows Phone bug analysis platform
  * [LogEntries](http://www.vaudaux-ruth.com/android-log-collecting-with-acra-and-logentries), log management service
  * [Hockeyapp](http://support.hockeyapp.net/kb/client-integration-android/how-to-use-acra-with-hockeyapp) OSX, iOS and Android beta distribution platform and crash reports collection. There is a [more complete sender](https://gist.github.com/antoche/5123357) contributed by [Antoine Bouthors](https://plus.google.com/118220830246810519317)
  * [Zubhium](http://www.zubhium.com) , platform dedicated to Android applications beta distribution, crash analytics and users support.
  * [Bugify](http://www.bugify.com) - commercial PHP bug and issue tracker [published an ACRA sender](https://gist.github.com/mateberlin/5540392)
  * [Sentry](https://getsentry.com/welcome/) also released an [ACRA Sender](https://github.com/dz0ny/acra)

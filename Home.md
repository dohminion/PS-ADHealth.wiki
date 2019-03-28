Welcome to the PSADHealth wiki!

Concepts.

Identify Tests you want to automate.
Many levels of complexity for this:
- Built-in commands parsed for output.
- Simple commands run against multiple systems (i.e. check systems are online with Ping).
- Custom commands that read data.
- Custom commands that create and track data.

Identify where the tests should run:
- Run on a single server, reaching out to remote systems.
- Initiate on a single server, and spawn local jobs on remote systems.

Identify timing for the tests to run:
- Hourly, multiple-times a day, daily, weekly, etc.

Identify the Desired output level.
- Do you want to be notified if this fails a single time?
- Do you want to be notified only if this fails for multiple runs?
- Do you want to be notified when the failure no longer occurs?



Identify the alerting methods.
- Everything should write to the event log.
     - Alerts can be configured in Event Log management systems, in conjunction with alerts from the script.  For critical issues, multiple alerting methods can be configured to provide redundancy to make sure no alerts are missed.
     - Custom Event IDs and Providers are used for all alerts in this project.
- Email Alerts
- Slack Alerts
- Toast Alerts
- MS Teams Alerts



# MyHoursLog or solidtime: log the workday, or time each issue?

- **solidtime** if you want to start and stop a timer on an issue page. Its [browser extension](https://github.com/solidtime-io/browser-extension) works with Linear, Jira and Plane and can connect to your own instance. solidtime is [open source under AGPL v3](https://github.com/solidtime-io/solidtime) and can be self-hosted.
- **MyHoursLog Own the Code** if you work alone, prefer to log the day once the work is done, check the month and send a timesheet.

## Where should the record begin?

If your client expects a ticket number next to every entry, test solidtime's issue-to-entry flow first. If your client only needs a monthly record, log one normal week in MyHoursLog and see whether it holds enough detail.

## Test the PDF too

For self-hosted solidtime, exporting a report as PDF [needs a PDF rendering server](https://docs.solidtime.io/self-hosting/configuration), and it uses Gotenberg for that. Include it in your setup test if your client wants PDFs.

With MyHoursLog, check one sample month first and change things afterwards. For example, ask your coding assistant to set up a private test copy, confirm the standard timesheet works, and then make one change to the report.

## About Own the Code

It costs [€49 once, plus applicable VAT](https://myhourslog.com/own-it). [The license](https://myhourslog.com/license) covers one person, including their paid client work. You may change your copy privately, by hand or with a coding assistant, but you may not share or resell it. You provide the hosting and look after security, backups and upgrades. The [hosted version](https://myhourslog.com/) is a separate offer.

**[Buy the source code](https://myhourslog.com/own-it)** · [Product overview](../README.md)

*MyHoursLog publishes this comparison. It is based on public documentation checked on December 25, 2026, not on a hands-on installation test.*

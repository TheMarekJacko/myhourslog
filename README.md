# MyHoursLog: timesheet app source code for freelancers and contractors

A finished time tracking app for one person. Buy the source code once for **€49 plus VAT**, host it yourself, and change it by hand or with a coding agent such as Claude Code, Codex or Hermes.

**[Buy the source code](https://myhourslog.com/own-it)** · [Try the hosted version free for 3 months](https://myhourslog.com/) · [Read the license](https://myhourslog.com/license)

> This repository describes the product. It does not contain the source code. MyHoursLog is commercial software, not open source.

## What it does

- Logs a working day in one click
- Shows the working days you forgot
- Tracks hours, man-days and earnings
- Shows how much of a contract is used, and at what pace
- Creates PDF timesheets in 20 European languages
- Keeps the signed copy of each timesheet and locks the final report

It has no team management, approvals, payroll, invoicing or employee monitoring.

## What it looks like

The screenshots show the real app with fictional data.

**Month:** a missing working day is highlighted and can be logged with one click.

![Month view with logged days, one missing day and a year overview](images/month.png)

**Contracts:** man-days used, value left, and the pace needed to finish on time.

![Two contracts with used and remaining man-days and required pace](images/contracts.png)

**Timesheet:** the first page of a sample PDF.

<img src="images/timesheet.png" alt="First page of a monthly PDF timesheet with total hours and daily entries" width="520">

## Buy it, build it, or use open source?

| Your situation | A good choice |
| --- | --- |
| You work alone, send a client a monthly timesheet, and want code you can change privately | MyHoursLog, Own the Code |
| You want the same app without running a server | [MyHoursLog hosted](https://myhourslog.com/), €30 a year after 3 free months |
| You need a free, open source tool, several users or invoicing | An open source tracker such as [Kimai](https://www.kimai.org/) |
| Your needs are very unusual | Building from scratch may suit you better |

Detailed comparisons:

- [Build a time tracker with AI, or start from code that already runs? (with Kimai)](compare/build-or-buy.md)
- [MyHoursLog or DRYTRIX TimeTracker: timesheet or invoice?](compare/drytrix-timetracker.md)
- [MyHoursLog or solidtime: log the workday, or time each issue?](compare/solidtime.md)

## What you get for €49

- The complete application source code, with downloads of later published releases
- Database setup and migrations
- Installation, backup and upgrade instructions
- `AGENTS.md`, written for coding agents
- Automated tests you can run after each change

Support and moving your own changes to a newer release are not included.

## Technical requirements

| | |
| --- | --- |
| Stack | Next.js, TypeScript, PostgreSQL, Drizzle ORM, Tailwind CSS |
| Runtime | Node.js 22 LTS (22.13 or newer) or 24 LTS |
| Database | PostgreSQL 15 or newer |
| Hosting | A computer or server with a persistent disk. Most serverless hosts are not suitable |
| Interface | English |

## Set it up with a coding agent

1. Buy and download the archive.
2. Unpack it and open the folder in your coding agent.
3. Give it this instruction:

```text
I bought this application. Please study the source code and the included documentation, then install and run it for me.
```

You can then ask for changes, for example a CSV export for your accountant or a retainer instead of a fixed contract.

## License in short

One license covers one person, including their paid client work. You may change your copy privately without limit. You may not publish, resell or share the code, or offer it to others as a hosted service. The [full license](https://myhourslog.com/license) applies.

## Who makes it

MyHoursLog is made by Marek Jacko, a contractor, and sold by 6yards s.r.o. in Slovakia.

# Hi, I'm Antoan Peychev

I'm a student in Dobrich, Bulgaria. I build web apps with C# and JavaScript, run them on my home server, and reverse engineer Windows software with Ghidra.

[mail@peychev.uk](mailto:mail@peychev.uk) · [LinkedIn](https://www.linkedin.com/in/antoan-peychev) · [All repositories](https://github.com/AntoanBG3?tab=repositories)

## .NET projects

### [Plate](https://github.com/AntoanBG3/plate)

Plate is a self-hosted workout and nutrition tracker. I designed it so I can log a set with one hand between lifts. When the gym has no signal, Plate saves sets on my phone and syncs them once I'm back online.

You can log meals by typing or speaking in Bulgarian or English, scanning a barcode, or taking a photo. Each week, Plate uses your weight trend to adjust your calorie targets.

Plate runs on .NET 10 with ASP.NET Core MVC, EF Core and PostgreSQL. The mobile interface uses Razor, htmx and vanilla JavaScript.

### [Sklad.NET](https://github.com/AntoanBG3/Sklad.NET)

A tyre shop inventory app in Bulgarian and English. Staff can scan a barcode to find a tyre, see what's running low and receive deliveries against purchase orders. Every stock change records who made it, and the app flags conflicting edits when two people update the same record.

### [VacationManager](https://github.com/AntoanBG3/zdravkopeychevviktor)

A school project built with ASP.NET Core MVC and SQLite. Employees request time off, team leads review requests from their own teams, and the CEO handles approvals when a lead is away.

## Self-hosted tools

I maintain two projects with matching Windows 98 interfaces for my home server. GitHub Actions runs their tests and publishes Docker images for both.

- [**wizard-psitransfer**](https://github.com/AntoanBG3/wizard-psitransfer) builds on [PsiTransfer](https://github.com/psi-4ward/psitransfer). You can share files without an account, resume interrupted uploads and send one-time upload invitations.
- [**wizard-cobalt**](https://github.com/AntoanBG3/wizard-cobalt) builds on [cobalt](https://github.com/imputnet/cobalt). It downloads media, trims clips and exports transcripts as plain text or subtitles.

## Security research

I found a vulnerability in the **NetSupport School 14.10** student client while analysing it in Ghidra. NetSupport confirmed the issue after I reported it privately. I plan to publish a technical write-up once the fix ships.

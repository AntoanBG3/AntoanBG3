# Hi, I'm Antoan

Student in Dobrich, Bulgaria, focused on full-stack .NET. I build complete web applications, from the domain model and database through the UI to the Docker deployment, and keep them running for real users. On the side I do security research and reverse engineering.

## Projects

### [Sklad.NET](https://github.com/AntoanBG3/Sklad.NET)

Inventory management for a tyre shop.

`ASP.NET Core MVC` `EF Core` `SQLite`

Stock changes go through a movement ledger with optimistic concurrency, so simultaneous edits are detected instead of overwriting each other. Barcode lookup, purchase orders that book received stock, CSV and Excel export, role-based accounts and a Bulgarian/English UI.

## Security research

**NetSupport School 14.10.** Static reverse engineering of the student client with Ghidra. I found a vulnerability and reported it to the vendor through coordinated disclosure; they confirmed it and are reserving a CVE that credits me as the finder. A write-up will follow once the fix ships.

## Stack

C# · .NET · ASP.NET Core (MVC, Blazor) · EF Core · PostgreSQL · SQLite · JavaScript · htmx · Python · Docker · GitHub Actions · xUnit · Playwright · Ghidra

## Contact

[mail@peychev.uk](mailto:mail@peychev.uk)

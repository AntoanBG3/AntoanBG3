# Hi, I'm Antoan

Student in Dobrich, Bulgaria, focused on full-stack .NET. I build complete web applications, from the domain model and database through the UI to the Docker deployment, and keep them running for real users. On the side I do security research and reverse engineering.

## Projects

### [Plate](https://github.com/AntoanBG3/plate)

Self-hosted training and nutrition tracker, used daily by my family and friends as an installed iPhone web app.

`.NET 10` `ASP.NET Core MVC` `EF Core` `PostgreSQL` `htmx` `Docker` `Playwright`

- Workout logging with progression suggestions, configurable rest timer, and an offline queue, so sets logged without signal are never lost.
- Food logging from plain text through an LLM, with nutrition values taken from a food database built from USDA, Open Food Facts and Bulgarian sources.
- Calorie targets that adapt to the logged weight trend; English and Bulgarian UI; passkey sign-in.
- Over 1,700 xUnit tests, including PostgreSQL integration tests on Testcontainers and Playwright end-to-end tests in Chromium and WebKit. CI on GitHub Actions gates builds, GHCR image publishing, and automated deploys.

### [Kino](https://github.com/AntoanBG3/homeserver-kino)

Self-hosted movie and TV hub with Bulgarian subtitle aggregation, AI translation, and Stremio addons.

`.NET 10` `ASP.NET Core MVC` `EF Core` `PostgreSQL` `htmx` `Docker`

- Bilingual English/Bulgarian discovery and forgiving Latin-to-Cyrillic search with unified ratings from IMDb, Letterboxd, Rotten Tomatoes, Metacritic and TMDB.
- Parallel subtitle lookup across five providers with CP1251-to-UTF-8 recovery, context-windowed OpenRouter translation cached in PostgreSQL, and shareable friend links via the `bgPrevodach` Stremio addon.

### [Sklad.NET](https://github.com/AntoanBG3/Sklad.NET)

Inventory management for a tyre shop.

`ASP.NET Core MVC` `EF Core` `SQLite`

Stock changes go through a movement ledger with optimistic concurrency, so simultaneous edits are detected instead of overwriting each other. Barcode lookup, purchase orders that book received stock, CSV and Excel export, role-based accounts and a Bulgarian/English UI.

### [daskAL](https://github.com/AntoanBG3/daskAL)

School management system with separate views for administrators, teachers and students.

`.NET 9` `Blazor` `EF Core` `SQLite`

Grades, absences, weekly timetables with teacher, room and class conflict detection, and internal messaging.

### [Crime and Punishment](https://github.com/AntoanBG3/crimeandpunishment)

Text adventure set in Dostoevsky's St. Petersburg, with three playable protagonists.

`Python` `Gemini API` `Textual`

NPC dialogue and narration come from Gemini, with NPCs that remember past conversations and follow daily schedules. Authored text keeps the game playable offline.

## Security research

**NetSupport School 14.10.** Static reverse engineering of the student client with Ghidra. I found a vulnerability and reported it to the vendor through coordinated disclosure; they confirmed it and are reserving a CVE that credits me as the finder. A write-up will follow once the fix ships.

## Stack

C# · .NET · ASP.NET Core (MVC, Blazor) · EF Core · PostgreSQL · SQLite · JavaScript · htmx · Python · Docker · GitHub Actions · xUnit · Playwright · Ghidra

## Contact

[mail@peychev.uk](mailto:mail@peychev.uk)

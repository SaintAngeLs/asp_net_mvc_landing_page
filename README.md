<div align="center">

# ASP.NET Landing Page

**Responsive company landing page built with ASP.NET Core 8 Razor Pages – maintained by [ITSharpPro](https://itsharppro.com)**

[![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Razor Pages](https://img.shields.io/badge/ASP.NET_Core-Razor_Pages-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/aspnet/core/razor-pages/)
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![ITSharpPro](https://img.shields.io/badge/ITSharpPro-IT_Pro_Software_Development-1D88D0?style=for-the-badge)](https://itsharppro.com)
[![Template: HTML Codex](https://img.shields.io/badge/template-HTML_Codex-06A3DA?style=for-the-badge)](https://htmlcodex.com)

<img src="wwwroot/landing-page.png" alt="ASP.NET Landing Page – home page" width="420">

</div>

## About

A ready-to-use landing page for an IT or service company: hero, services, features, pricing, team,
testimonials, blog and contact sections, built as **ASP.NET Core 8 Razor Pages**. The visual design comes from
the free *Startup* template by [HTML Codex](https://htmlcodex.com); the ASP.NET Core project, page structure and
helpers were built and are maintained by **ITSharpPro – IT Pro Software Development**.

| | |
|---|---|
| **Owner / maintainer** | [ITSharpPRO](https://github.com/itsharppro) · [itsharppro.com](https://itsharppro.com) · [info@itsharppro.com](mailto:info@itsharppro.com) |
| **Author** | Andrii Voznesenskyi · [@SaintAngeLs](https://github.com/SaintAngeLs) · [voznesenskijandrej5@gmail.com](mailto:voznesenskijandrej5@gmail.com) |
| **Maintenance, pull requests** | [@AlexCoreLabs](https://github.com/AlexCoreLabs) · [av@kompea.pl](mailto:av@kompea.pl) |
| **Repository** | [github.com/itsharppro/asp_net_mvc_landing_page](https://github.com/itsharppro/asp_net_mvc_landing_page) |

See [AUTHORS.md](AUTHORS.md) for everyone involved and [NOTICE.md](NOTICE.md) for the template credit.

## Features

- **Eight pages:** Home, About, Services, Blog, Blog detail, Contact, Privacy and Error, built from shared partial views (`Pages/Shared/__*.cshtml`).
- **Responsive design:** Bootstrap 5, animations, a counter section, a testimonial carousel and a full-screen search overlay.
- **Automatic page titles and breadcrumbs:** `PageModelExtensions.SetupViewDataTitleFromUrl()` derives the title and the section name from the URL, so a new page needs no extra code.
- **No database and no external services:** the app serves static content and is easy to host anywhere .NET 8 runs.
- **HTML-only forms:** the contact, quote, comment and newsletter forms are markup only and do not send data yet. See [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md#forms) to connect them to email or an API.

## Getting started

**Requirements:** [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)

```bash
git clone https://github.com/itsharppro/asp_net_mvc_landing_page.git
cd asp_net_mvc_landing_page
dotnet restore
dotnet run --launch-profile https
```

Then open <https://localhost:7124> (or <http://localhost:5032> with `--launch-profile http`). The ports are set in
`Properties/launchSettings.json`.

**Publish:**

```bash
dotnet publish -c Release -o publish
# copy ./publish to the server, then run: dotnet Indotalent.dll
```

Project structure, customising the content, deployment and connecting the forms are described in
**[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)**.

## Contributing

Issues and pull requests are welcome – see [CONTRIBUTING.md](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md). Security problems: please follow [SECURITY.md](SECURITY.md) instead of
opening a public issue.

If this project helps you, please give it a ⭐.

## License and credits

- The **visual template** ("Startup") is © [HTML Codex](https://htmlcodex.com) and used under the
  [Free HTML Template License](LICENSE). The footer credit link to HTML Codex must stay, unless a
  [Credit Removal License](https://htmlcodex.com/credit-removal) is bought.
- The **ASP.NET Core project** (Razor Pages, page models, C# helpers, documentation) is © 2024–2026
  ITSharpPro and Andrii Voznesenskyi.

Details in [NOTICE.md](NOTICE.md).

## Contact

- ITSharpPro: [info@itsharppro.com](mailto:info@itsharppro.com) · [itsharppro.com](https://itsharppro.com) · +48 730 734 518
- Andrii Voznesenskyi: [voznesenskijandrej5@gmail.com](mailto:voznesenskijandrej5@gmail.com) · [av@kompea.pl](mailto:av@kompea.pl)
- Template questions: [htmlcodex.com/contact](https://htmlcodex.com/contact)

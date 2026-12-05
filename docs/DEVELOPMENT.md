# Development guide

ASP.NET Core 8 Razor Pages landing page, maintained by **ITSharpPro**
([info@itsharppro.com](mailto:info@itsharppro.com)). Author: Andrii Voznesenskyi
([@SaintAngeLs](https://github.com/SaintAngeLs), [@AlexCoreLabs](https://github.com/AlexCoreLabs)).

## Project structure

```
Indotalent.sln / Indotalent.csproj    solution and project (net8.0, namespace Indotalent)
Program.cs                            Razor Pages, static files, HTTPS redirection, HSTS outside Development
Pages/
  Index, About, Services, Blog, BlogDetail, Contact, Privacy, Error   pages (*.cshtml) + page models (*.cshtml.cs)
  Shared/_Layout.cshtml               layout: <head>, topbar, navbar, header, @RenderBody(), footer, scripts
  Shared/__*.cshtml                   sections reused by the pages:
    __Topbar, __Navbar, __Header      contact bar, navigation, page header with breadcrumb
    __Hero, __Features, __Service, __FactCounter, __About, __PricingPlan, __Quote,
    __Team, __Testimonial, __Blog, __Contact, __Vendor, __Footer, __FullScreenSearch
    __css, __js                       stylesheet and script includes
HttpContextExtensions.cs              GetCurrentUrl()
PageModelExtensions.cs                SetupViewDataTitleFromUrl() – title, section and header from the URL
StringExtensions.cs                   ToTitle(), ToSlug(), ToInitial(), ToCshtmlName(), ToPageFolderName()
wwwroot/landingpage/                  template assets: css, img, js, lib (animate, owl carousel, waypoints …)
wwwroot/lib/                          bootstrap, jquery, jquery-validation
Properties/launchSettings.json        local profiles: http://localhost:5032, https://localhost:7124
Properties/PublishProfiles/           folder publish to bin/Release/net8.0/publish
```

Pages are composed from partials, e.g. `About.cshtml`:

```cshtml
@page
@model Indotalent.Pages.AboutModel
@await Html.PartialAsync("__FactCounter")
@await Html.PartialAsync("__About")
@await Html.PartialAsync("__Vendor")
```

Each page model calls `this.SetupViewDataTitleFromUrl()` in `OnGet()`. It reads the current URL and sets
`ViewData["Title"]`, `ViewData["CshtmlName"]` and `ViewData["PageFolderName"]`. `__Header.cshtml` turns
`CshtmlName` into the page heading (`"BlogDetail"` → "Blog Detail").

## Run locally

```bash
dotnet restore
dotnet run --launch-profile https      # https://localhost:7124
dotnet watch --launch-profile https    # with hot reload
```

Trust the development certificate once if the browser warns: `dotnet dev-certs https --trust`.

## Add a page

1. Create `Pages/Careers.cshtml` and `Pages/Careers.cshtml.cs` (copy `Services` as a starting point).
2. In `OnGet()`, call `this.SetupViewDataTitleFromUrl();` – the header and title appear automatically.
3. Compose the page from existing partials or add a new `Pages/Shared/__Careers.cshtml`.
4. Add a link in `Pages/Shared/__Navbar.cshtml` (and the footer, if needed).

## Customise the content

| What | Where |
|---|---|
| Company name, logo text, navigation | `__Navbar.cshtml`, `__Footer.cshtml` |
| Address, phone, email, social links | `__Topbar.cshtml`, `__Contact.cshtml`, `__Footer.cshtml` |
| Hero slides | `__Hero.cshtml` + images in `wwwroot/landingpage/img` |
| Services, features, pricing, team, testimonials, blog | the matching `__*.cshtml` partial |
| Colours and fonts | `wwwroot/landingpage/css/style.css` (Bootstrap variables are compiled into `bootstrap.min.css`) |

Keep the footer credit **"Designed by HTML Codex"** – it is required by the template license (see
[NOTICE.md](../NOTICE.md)).

## Forms

The contact (`__Contact`), quote (`__Quote`), blog comment (`BlogDetail`) and newsletter (`__Footer`) forms are
**HTML only** – they have no `method`/`action` and no handler, so nothing is sent yet. To make one work:

1. Give the form `method="post"` and named inputs (`name="Name"`, `name="Email"`, `name="Message"`).
2. Add `[BindProperty]` properties and an `OnPostAsync()` handler to the page model (e.g. `ContactModel`), validate
   with data annotations and keep the antiforgery token (Razor Pages adds it to `method="post"` forms).
3. Send the message with an email service registered in `Program.cs` – for example SMTP via MailKit, with the
   host, user and password read from configuration or environment variables (never committed in
   `appsettings.json`) – or post it to an existing API.
4. Show a success or error message on the page after the redirect.

## Build and deploy

```bash
dotnet publish -c Release -o publish
```

`publish/` contains everything needed to run the site with `dotnet Indotalent.dll` (set
`ASPNETCORE_URLS=http://0.0.0.0:8080` behind a reverse proxy). Typical hosts:

- **Linux VM / VPS:** nginx or Caddy as a reverse proxy to the app run by systemd.
- **Docker:** `mcr.microsoft.com/dotnet/aspnet:8.0` with the published folder copied in, then `ENTRYPOINT ["dotnet", "Indotalent.dll"]`.
- **Azure App Service / IIS:** publish with the folder profile or Visual Studio's *Publish* dialog.

Outside the Development environment the app uses `/Error`, HSTS and HTTPS redirection (`Program.cs`).

## Contacts

- Maintainer: ITSharpPro – [info@itsharppro.com](mailto:info@itsharppro.com), [itsharppro.com](https://itsharppro.com)
- Author: Andrii Voznesenskyi – [voznesenskijandrej5@gmail.com](mailto:voznesenskijandrej5@gmail.com), [av@kompea.pl](mailto:av@kompea.pl)

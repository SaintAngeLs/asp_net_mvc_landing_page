# Contributing to ASP.NET Landing Page

Thank you for helping to improve this project! It is maintained by **ITSharpPro** – questions:
[info@itsharppro.com](mailto:info@itsharppro.com).

## Reporting bugs and suggesting features

Open an [issue](https://github.com/itsharppro/asp_net_mvc_landing_page/issues) with the bug report or feature
request template. For bugs, include the steps to reproduce, the expected and actual result, your browser and
.NET version and any error message. Security problems go through [SECURITY.md](SECURITY.md), not public issues.

## Pull requests

1. Fork the repository (members of the ITSharpPRO organisation can branch directly).
2. Create a branch from `main`: `feature/<short-name>`, `fix/<short-name>` or `docs/<short-name>`
   (or `<issue-number>/<short-name>`).
3. Make your change and check it locally:
   ```bash
   dotnet build
   dotnet run --launch-profile https   # https://localhost:7124
   ```
   Check the pages you touched on desktop and mobile widths.
4. Commit with a short imperative subject, mentioning the issue if there is one: `#12 Add Polish translation`.
5. Push and open a pull request against `main`, filling in the pull request template (what changed, why,
   how you tested it, screenshots for visual changes).

Pull requests are reviewed by the maintainers
([@SaintAngeLs](https://github.com/SaintAngeLs), [@AlexCoreLabs](https://github.com/AlexCoreLabs)).

## Code style

- Follow the existing C# conventions (file-scoped or block namespaces as in the file, `var` where the type is obvious).
- Keep shared markup in the partial views under `Pages/Shared/__*.cshtml` and reuse them instead of copying sections.
- Run `dotnet format` before committing.
- **Keep the HTML Codex footer credit** – removing it breaks the template license (see [NOTICE.md](NOTICE.md)).

## Code of conduct

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md) in all project spaces.

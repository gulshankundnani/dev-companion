---
name: dependency-upgrade
description: Install, update and resolve NuGet/npm packages and migrate frameworks (.NET Framework to .NET, ASP.NET MVC to Core, jQuery/Bootstrap versions) safely - inventory, compatibility, vulnerable packages, binding redirects, staged upgrades with rollback. Use for package install/update, version conflicts, "upgrade", "migrate to .NET", vulnerable packages.
---

# Dependencies and upgrades

New dependencies need consent (always-on rule). Upgrades go one step at a time, each step building and passing tests.

## Inventory (before any change)
- SDK-style: `dotnet list package --outdated`, `--vulnerable --include-transitive`, `--deprecated`.
- `packages.config` (.NET Framework): read `packages.config` and `<HintPath>`s; check binding redirects in `web.config`/`app.config`.
- npm: `npm outdated`, `npm audit --omit=dev`; libman or bundles: read `libman.json`/`BundleConfig.cs`; scripts in `Scripts/` often have their version in the file header.
- No scan tool works (`packages.config` without the `nuget` CLI, no restore): run a WebSearch (and WebFetch when available) per suspected package, in parallel, on its NuGet page or GitHub advisory, before calling it vulnerable. This is a required step: memory is not a source. List advisory IDs and fixed versions with links, and label anything still unchecked **suspected**.
- Note the target frameworks (`net48`, `net8.0`), central package management (`Directory.Packages.props`) and pinned versions with their reason (`decisions.md`).

## Adding a package
- Reuse first: does the codebase or the framework already do it? (`code-reuse`)
- Check license, maintenance, target-framework support and transitive dependencies (`tech-research`). Prefer one well-known package over several small ones.
- Install with the project's tool and pin as the project does; never mix `packages.config` and `PackageReference` in one project.

## Updating
- Patch and minor versions together after a green build; major versions one package at a time, reading its release notes and breaking changes first.
- Vulnerable packages first; then deprecated; then the rest.
- Version conflicts (`NU1605` downgrade, `NU1107`, `FileLoadException`, "could not load file or assembly"): find which package pulls which version (`dotnet nuget why`, or `obj/project.assets.json`), align to one version, and fix binding redirects (.NET Framework: `AutoGenerateBindingRedirects`, or update the redirect's `newVersion`).
- After each step: restore, build, run the narrowest tests, smoke-test the affected pages.

## Framework migration
- Assess: project types, `System.Web` usage (HttpContext, Session, WebForms, `BundleConfig`), WCF, EF6 vs EF Core, packages with no .NET support. The .NET Upgrade Assistant gives a first report.
- Plan the order: libraries first (multi-target `net48;net8.0`), then the web app; side by side (strangler: new endpoints on .NET, proxy the rest) for big MVC apps.
- Map the APIs: `HttpContext.Current` → injected `IHttpContextAccessor`; `web.config` appSettings → `appsettings.json` + options; filters, bundling, auth (Forms → cookie or identity), `Global.asax` → `Program.cs` middleware.
- Front-end libraries (jQuery, Bootstrap, jQuery UI): check breaking changes (jQuery Migrate for 1.x/2.x → 3.x; Bootstrap 3 → 5 class changes, `data-` → `data-bs-`) and grep views for the removed APIs before switching.

## Safety
- Branch or shelveset per step; record versions before and after in `changes.md`.
- Rollback = revert the commit. Never edit lock files or `project.assets.json` by hand.
- Report: what changed (package from → to), build and test result, known breaking changes handled, and what is left.

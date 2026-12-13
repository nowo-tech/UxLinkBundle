# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 1.2.3](#to-123)
- [To 1.2.2](#to-122)
- [To 1.2.1](#to-121)
- [To 1.2.0](#to-120)
- [To 1.1.6](#to-116)
- [To 1.1.5](#to-115)
- [1.1.3 → 1.1.4](#113--114)
- [1.1.2 → 1.1.3](#112--113)
- [To 1.1.2](#to-112)
- [To 1.1.1](#to-111)
- [To 1.1.0](#to-110)
  - [Twig Extra Bundle (REQ-TWIG-004)](#twig-extra-bundle-req-twig-004)
  - [Twig-CS-Fixer (maintainers)](#twig-cs-fixer-maintainers)
- [1.0.x patch notes](#10x-patch-notes)
  - [1.0.6 → 1.0.7](#106--107)
  - [1.0.5 → 1.0.6](#105--106)
  - [1.0.4 → 1.0.5](#104--105)
  - [1.0.0 → 1.0.4](#100--104)
  - [1.0.0](#100)

## Unreleased

## To 1.2.3

From **1.2.2**:

```bash
composer update nowo-tech/ux-link-bundle
```

## To 1.2.2

From **1.2.1** — fix, no configuration change.

```bash
composer update nowo-tech/ux-link-bundle
```

- Application services with `autoconfigure: true` that carry `#[AsLinkProvider]` are now registered as providers
  without an explicit `nowo_ux_link.provider` tag. Explicit tags keep working as before (a provider tagged twice is
  registered once, and the explicit tag's priority overrides the attribute's).
- `#[AsLinkProvider(priority: N)]` is now honoured. With `N > 0` your provider replaces the built-in one with the same
  family and name (e.g. `#[AsLinkProvider(priority: 10)]` on your own `contact` / `email` provider). With the default
  `0` (or less) the built-in provider wins the tie, so the attribute alone only adds **new** names.
- Implementing `LinkProviderInterface` without the attribute or a tag still does **not** register the service, as in
  1.2.1: a leftover class, a test double or another bundle's implementer never replaces a built-in provider, and an
  implementer with a constructor that cannot be autowired does not break the container compilation.
- `providers.<family>.<name>.priority: N` (N > 0) now does what `docs/CONFIGURATION.md` says: an application provider
  with that family and name replaces the built-in one. Before, the built-in provider won. If you set it and relied on
  the built-in provider staying active, remove the option (or the application provider).

## To 1.2.1

From **1.2.0**:

```bash
composer update nowo-tech/ux-link-bundle
```

- `contact` / `email` links throw `InvalidLinkOptionsException` when the recipient, a `cc` or a `bcc` is not a valid e-mail address (it used to be appended to `mailto:` as is).
- Component templates render only attributes allowed by `HtmlAttributePolicy` (`class`, `id`, `title`, `target`, `rel`, `download`, `aria-*` listed ones, `role`, `lang`, `hreflang`, `data-*`). Custom templates can use `link.attributes.safeArray()`.

## To 1.2.0

From **1.1.6** — security - stricter relative URLs; component templates configurable; Symfony >=7.4.

```bash
composer update nowo-tech/ux-link-bundle
```

- Requires Symfony 7.4+ (or 8.x). Stay on 1.1.6 for Symfony 7.0–7.3.
- `templates.links` / `templates.share_links` / `templates.download_link` now take effect. If you set them to templates that were never rendered, check those templates (variables: `links` / `link` and `this`).
- Relative URLs such as `/\evil.com` or containing tabs/newlines are now rejected by `UrlPolicy` (`InvalidUrlException`).

## To 1.1.6

From **1.1.5** — dev tooling update.

```bash
composer update nowo-tech/ux-link-bundle
```

No breaking changes. No application upgrade steps.

## To 1.1.5

From **1.1.4** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/ux-link-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## 1.1.3 → 1.1.4

FrankenPHP worker hardening (`reset_kernel` false / scenario B).

**Usually no action** if you register custom providers as tagged services (`nowo_ux_link.provider` / `#[AsLinkProvider]`).

**Breaking only if you called** `LinkProviderRegistry::add()` at runtime (unsupported / undocumented). Registration is now constructor-only. Migrate to a tagged service.

Twig components are also explicitly `share(false)` in DI (defensive; UX TwigComponent already did this).

```bash
composer update nowo-tech/ux-link-bundle
php bin/console cache:clear
```

See [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

## 1.1.2 → 1.1.3

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/ux-link-bundle
```

## To 1.1.2

No application upgrade steps.

```bash
composer update nowo-tech/ux-link-bundle
```

## To 1.1.1

No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`). Shipped demos are Symfony 8 only (Symfony 6/7 demo apps removed).

```bash
composer update nowo-tech/ux-link-bundle
php bin/console cache:clear
```

## To 1.1.0

From **1.0.7** — Adds required Twig Extra (REQ-TWIG-004) and Twig-CS-Fixer. Register TwigExtraBundle if Flex did not.

```bash
composer update nowo-tech/ux-link-bundle
php bin/console cache:clear
```

### Twig Extra Bundle (REQ-TWIG-004)

Hosts that render this bundle's Twig templates must install:

```bash
composer require twig/extra-bundle twig/string-extra
```

and enable `Twig\Extra\TwigExtraBundle\TwigExtraBundle`. Flex recipes usually register it automatically.

### Twig-CS-Fixer (maintainers)

Package maintainers: `composer twig:lint` / `composer twig:fix` use `.twig-cs-fixer.php` over `src/` (and `templates/` when present).

## 1.0.x patch notes

### 1.0.6 → 1.0.7

No action required for application integrators. Maintainer tooling, FrankenPHP Friendly banner, PHPUnit deprecation helper, Packagist metadata.

### 1.0.5 → 1.0.6

No action required. Demos: if you relied on `APP_ENV=dev` for classic FrankenPHP, set `FRANKENPHP_MODE=classic` and recreate the container.

### 1.0.4 → 1.0.5

No action required. Contributors: `make setup-hooks` once (REQ-GIT-001).

### 1.0.0 → 1.0.4

Housekeeping / CI / docs only — no application migration.

### 1.0.0

First public release. Install with `composer require nowo-tech/ux-link-bundle:^1.0`.

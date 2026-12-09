# Project Overview

Read this first. It replaces a full codebase scan: it says what the application is, which parts are optional, and where each kind of code lives.

## What this is

An administration starter kit: Laravel + Inertia + Vue 3 + TypeScript + Tailwind + shadcn-vue, with Fortify authentication, Spatie roles and permissions, and Wayfinder typed routes. Projects are created by cloning this repository and building on top of it, so most work is adding resources and features next to the built-in ones, not rewriting them.

- The UI, route titles, flash messages and validation messages are French-first (`lang/fr`, `lang/fr.json`). Code, comments and identifiers are English.
- SQLite, the database queue and the log mailer are the local defaults.
- Tests are PHPUnit feature tests in `tests/Feature`.

## Project-specific context

This section is empty in the starter kit itself. In a project created from it, describe the product here (purpose, audience, chosen preset, domain vocabulary) so agents do not have to infer it.

## Built-in modules

Optional modules are switched by preset and environment flags in `config/starter.php`, read as `config('starter.features.<key>')`:

| Key | What it covers |
| --- | --- |
| `pages` | Page CRUD with rich text, templates, field sets, revisions, trash, CSV import |
| `public_site` | Public home and `content/{slug}` pages, SEO, sitemap, public navigation and appearance, analytics. Requires `pages` |
| `media` | Media library, folders, attachments, streaming and thumbnails |
| `activity` | Audit log of model changes (`config/activity.php`) |
| `notifications` | In-app inbox and per-user email preferences (`config/notifications.php`) |

Presets: `website` (everything), `portal` (no public site), `business` (no pages, no public site). Always present: authentication (password, passkeys, two-factor), users, roles, settings, dashboard.

A disabled module keeps its routes registered so Wayfinder imports still build. `EnsureFeatureEnabled` middleware blocks the routes, and `HandleInertiaRequests` hides the navigation. When adding a route or navigation entry to an optional module, guard it the same way, and check the flag before relying on a module from other code.

## Commands specific to this kit

- `php artisan starter:setup --preset=<name> --name="..."`: choose modules and identity for a new project. Writes `.env` only; supports `--dry-run`, `--list`, `--enable`, `--disable`.
- `php artisan starter:resource <Model> --label="..."`: scaffold a full CRUD resource from `resources/stubs/resource` and register it in `config/resources.php`. Prefer this over hand-writing a new resource, then adapt the generated fields.
- `php artisan permissions:sync`: sync policy-declared permissions to the database. Run after adding or changing a policy.
- `php artisan make:admin`: interactive creation of a verified administrator.
- `php artisan starter:doctor`: read-only readiness checks.
- `composer ci:check`: full quality gate (frontend check, `vue-tsc`, Pint, PHPStan, PHPUnit). Frontend lint and format run through Vite+ (`npm run check`, `npx vp fmt <paths>`), not ESLint or Prettier.

## How a feature is structured

The Page resource is the reference implementation; copy its shape.

- **Controller** (`app/Http/Controllers`): thin. Injects actions, sets the title with Laravel Head, returns `Inertia::render()` or a redirect with an `Inertia::flash('toast', ...)` message.
- **Form Request** (`app/Http/Requests`): validation and authorization, plus helpers that return the cleaned attributes or filters.
- **Action** (`app/Actions/<Domain>`): one class per operation with a `handle()` method (`CreatePage`, `ListPages`, `DeletePage`). Business logic lives here, not in controllers or models.
- **Policy** (`app/Policies`): declares its permissions in a `PERMISSIONS` constant; authorization is always decided on the server. See `PERMISSIONS.md`.
- **Inertia page** (`resources/js/pages/<resource>`): `Index`, `Create`, `Edit`, `Show`, with a shared form component in `resources/js/components/<resource>` and types in `resources/js/types`.
- **Tables**: server-side filtering, sorting and pagination through `useServerDataTable` and `resources/js/components/data-table`. See `REUSABLE_DATA_TABLE.md`.
- **Routes**: named routes in `routes/web.php` and `routes/settings.php`; the frontend calls them through Wayfinder (`@/actions`, `@/routes`), never hardcoded URLs.
- **Settings**: administrator-editable values (name, logos, favicons, navigation, SEO, analytics) are stored through `ApplicationSetting` and shared to every page by `HandleInertiaRequests`.

## Where things live

| Area | Location |
| --- | --- |
| Domain actions | `app/Actions` |
| Console commands | `app/Console/Commands` |
| Policies and permission metadata | `app/Policies` |
| Shared Inertia props, feature flags, `auth.can` | `app/Http/Middleware/HandleInertiaRequests.php` |
| Generated resources registry | `config/resources.php` |
| Resource generator templates | `resources/stubs/resource` |
| Inertia pages | `resources/js/pages` |
| Shared admin UI (headers, forms, tables, confirmations) | `resources/js/components/application` |
| shadcn-vue primitives | `resources/js/components/ui` |
| Public site components and pages | `resources/js/components/frontend`, `resources/js/pages/content` |
| Layouts | `resources/js/layouts` |
| Generated Wayfinder code (do not edit) | `resources/js/actions`, `resources/js/routes`, `resources/js/wayfinder` |

## Going deeper

- `README.md`: setup, presets, resource generator, deployment.
- `PERMISSIONS.md`: adding permissions and policies.
- `REUSABLE_DATA_TABLE.md`: the table contract with a worked example.
- `.ai/rules/index.md`: path-scoped rules that must be read before editing matching files.

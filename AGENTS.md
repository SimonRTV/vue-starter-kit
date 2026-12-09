<laravel-boost-guidelines>
=== .ai/project-overview rules ===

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

=== foundation rules ===

# Laravel Boost Guidelines

## Foundational Context

This application is a Laravel application running on PHP 8.4. Always use the APIs that match the installed major version of each package — do not assume a version.

Before relying on a package's API, confirm its installed version:
- PHP packages: run `composer show --direct` to list direct dependencies with versions, or `composer show <vendor/package>` for a single package.
- JS packages: check `package.json` for the installed versions.

## Skills Activation

This project has domain-specific skills available in `**/skills/**`. You MUST activate the relevant skill whenever you work in that domain—don't wait until you're stuck.

## Conventions

- You must follow all existing code conventions used in this application. When creating or editing a file, check sibling files for the correct structure, approach, and naming.
- Use descriptive names for variables and methods. For example, `isRegisteredForDiscounts`, not `discount()`.
- Check for existing components to reuse before writing a new one.

## Verification Scripts

- Do not create verification scripts or tinker when tests cover that functionality and prove they work. Unit and feature tests are more important.

## Application Structure & Architecture

- Stick to existing directory structure; don't create new base folders without approval.
- Do not change the application's dependencies without approval.

## Frontend Bundling

- If a frontend change doesn't show in the UI or you get a "Unable to locate file in Vite manifest" error, run `npm run build` or ask the user to run `npm run dev` or `composer run dev`.

## Documentation Files

- You must only create documentation files if explicitly requested by the user.

=== boost rules ===

# Laravel Boost

## Tools

- Laravel Boost is an MCP server with tools designed specifically for this application. Prefer Boost tools over manual alternatives like shell commands or file reads.
- Use `database-query` to run read-only queries against the database instead of writing raw SQL in tinker.
- Use `database-schema` to inspect table structure before writing migrations or models.
- Use `get-absolute-url` to resolve the correct scheme, domain, and port for project URLs. Always use this before sharing a URL with the user.
- Use `browser-logs` to read browser logs, errors, and exceptions. Only recent logs are useful, ignore old entries.

## Searching Documentation (IMPORTANT)

- Use `search-docs` before changes that depend on Laravel ecosystem APIs, behavior, configuration, or version-specific syntax. Skip it for copy-only edits and other changes where package documentation is irrelevant. Reuse sufficient results already in context instead of searching again.
- Pass a `packages` array to scope results when you know which packages are relevant.
- Use multiple broad, topic-based queries: `['rate limiting', 'routing rate limiting', 'routing']`. Expect the most relevant results first.
- Do not add package names to queries because package info is already shared. Use `test resource table`, not `filament 4 test resource table`.

### Search Syntax

1. Use words for auto-stemmed AND logic: `rate limit` matches both "rate" AND "limit".
2. Use `"quoted phrases"` for exact position matching: `"infinite scroll"` requires adjacent words in order.
3. Combine words and phrases for mixed queries: `middleware "rate limit"`.
4. Use multiple queries for OR logic: `queries=["authentication", "middleware"]`.

## Project Rules

- This project contains committed, area-grouped rules in `.ai/rules` when that directory exists, including path-scoped framework guidelines under `.ai/rules/boost`. Before you enter plan mode or create/edit any file, you MUST first: open @.ai/rules/index.md (it maps file globs to rule files), read every rule file whose globs cover the path(s) in scope, and run `grep -rin 'keyword' .ai/rules` to catch what a path match alone misses. Do not write code until you have read and are following every matching rule. If `.ai/rules` does not exist, continue without it.

## Artisan

- Run Artisan commands directly via the command line (e.g., `php artisan route:list`). Use `php artisan list` to discover available commands and `php artisan [command] --help` to check parameters.
- Inspect routes with `php artisan route:list`. Filter with: `--method=GET`, `--name=users`, `--path=api`, `--except-vendor`, `--only-vendor`.
- Read configuration values using dot notation: `php artisan config:show app.name`, `php artisan config:show database.default`. Or read config files directly from the `config/` directory.

## Tinker

- Execute PHP in app context for debugging and testing code. Do not create models without user approval, prefer tests with factories instead. Prefer existing Artisan commands over custom tinker code.
- Always use single quotes to prevent shell expansion: `php artisan tinker --execute 'Your::code();'`
  - Double quotes for PHP strings inside: `php artisan tinker --execute 'User::where("active", true)->count();'`

=== php rules ===

# PHP

- Always use curly braces for control structures, even for single-line bodies.
- Use PHP 8 constructor property promotion: `public function __construct(public GitHub $github) { }`. Do not leave empty zero-parameter `__construct()` methods unless the constructor is private.
- Use explicit return type declarations and type hints for all method parameters: `function isAccessible(User $user, ?string $path = null): bool`
- Use TitleCase for Enum keys: `FavoritePerson`, `BestLake`, `Monthly`.
- Prefer PHPDoc blocks over inline comments. Only add inline comments for exceptionally complex logic.
- Use array shape type definitions in PHPDoc blocks.

=== deployments rules ===

# Deployment

- Laravel can be deployed using [Laravel Cloud](https://cloud.laravel.com/), which is the fastest way to deploy and scale production Laravel applications.

=== herd rules ===

# Laravel Herd

- The application is served by Laravel Herd at `https?://[kebab-case-project-dir].test`. Use the `get-absolute-url` tool to generate valid URLs. Never run commands to serve the site. It is always available.
- Use the `herd` CLI to manage services, PHP versions, and sites (e.g. `herd sites`, `herd services:start <service>`, `herd php:list`). Run `herd list` to discover all available commands.

=== tests rules ===

# Test Enforcement

- Add or update tests for behavior and logic changes when a test provides meaningful regression coverage.
- Pure copy, styling, and layout-only changes do not require new or updated tests.
- When test coverage applies, run the affected tests and ensure they pass.
- Test the changed behavior and its important failure modes, but do not add tests beyond them.
- Read the `testing-best-practices` skill before writing tests.

=== inertia-laravel/core rules ===

# Inertia

- Inertia creates fully client-side rendered SPAs without modern SPA complexity, leveraging existing server-side patterns.
- Components live in `resources/js/pages` (unless specified in `vite.config.js`). Use `Inertia::render()` for server-side routing instead of Blade views.
- ALWAYS use `search-docs` tool for version-specific Inertia documentation and updated code examples.
- IMPORTANT: Activate `inertia-vue-development` when working with Inertia Vue client-side patterns.

# Inertia v3

- Use all Inertia features from v1, v2, and v3. Check the documentation before making changes to ensure the correct approach.
- New v3 features: standalone HTTP requests (`useHttp` hook), optimistic updates with automatic rollback, layout props (`useLayoutProps` hook), instant visits, simplified SSR via `@inertiajs/vite` plugin, custom exception handling for error pages.
- Carried over from v2: deferred props, infinite scroll, merging props, polling, prefetching, once props, flash data.
- When using deferred props, add an empty state with a pulsing or animated skeleton.
- Axios has been removed. Use the built-in XHR client with interceptors, or install Axios separately if needed.
- `Inertia::lazy()` / `LazyProp` has been removed. Use `Inertia::optional()` instead.
- Prop types (`Inertia::optional()`, `Inertia::defer()`, `Inertia::merge()`) work inside nested arrays with dot-notation paths.
- SSR works automatically in Vite dev mode with `@inertiajs/vite` - no separate Node.js server needed during development.
- Event renames: `invalid` is now `httpException`, `exception` is now `networkError`.
- `router.cancel()` replaced by `router.cancelAll()`.
- The `future` configuration namespace has been removed - all v2 future options are now always enabled.

=== laravel/core rules ===

# Do Things the Laravel Way

- Use `php artisan make:` commands to create new files (i.e. migrations, controllers, models, etc.). You can list available Artisan commands using `php artisan list` and check their parameters with `php artisan [command] --help`.
- If you're creating a generic PHP class, use `php artisan make:class`.
- Pass `--no-interaction` to all Artisan commands to ensure they work without user input. You should also pass the correct `--options` to ensure correct behavior.

### Model Creation

- When creating new models, create useful factories and seeders for them too. Ask the user if they need any other things, using `php artisan make:model --help` to check the available options.

## APIs & Eloquent Resources

- For APIs, default to using Eloquent API Resources and API versioning unless existing API routes do not, then you should follow existing application convention.

## URL Generation

- When generating links to other pages, prefer named routes and the `route()` function.

## Testing

- When creating models for tests, use the factories for the models. Check if the factory has custom states that can be used before manually setting up the model.
- Faker: Use methods such as `$this->faker->word()` or `fake()->randomDigit()`. Follow existing conventions whether to use `$this->faker` or `fake()`.
- When creating tests, make use of `php artisan make:test [options] {name}` to create a feature test, and pass `--unit` to create a unit test. Most tests should be feature tests.

=== wayfinder/core rules ===

# Laravel Wayfinder

Use Wayfinder to generate TypeScript functions for Laravel routes. Import from `@/actions/` (controllers) or `@/routes/` (named routes).

=== pint/core rules ===

# Laravel Pint Code Formatter

- If you have modified any PHP files, you must run `vendor/bin/pint --dirty --format agent` before finalizing changes to ensure your code matches the project's expected style.
- Do not run `vendor/bin/pint --test --format agent`, simply run `vendor/bin/pint --format agent` to fix any formatting issues.

=== phpunit/core rules ===

# PHPUnit

- This project uses PHPUnit. Create tests with `php artisan make:test --phpunit {name}`.
- Do not include the test suite directory in `{name}`. Use `SomeFeatureTest`, not `Feature/SomeFeatureTest`.
- Read the `testing-best-practices` skill for guidance on coverage, naming, structure, dependency isolation, and review.

## Running Tests

- Run the narrowest set of tests that covers the change. Pass a file path or `--filter=testName` to `php artisan test --compact`.
- Rerun a test after each change to it.
- Run `vendor/bin/phpunit` to call the test runner directly. It accepts the same file path and `--filter=testName` arguments.

=== inertia-vue/core rules ===

# Inertia + Vue

Vue components must have a single root element.
- IMPORTANT: Activate `inertia-vue-development` when working with Inertia Vue client-side patterns.

</laravel-boost-guidelines>

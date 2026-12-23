# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Paper Consumption Monitoring: a Laravel 10 (PHP 8.1+) internal app where departments record paper usage against monthly targets and balances. Blade + jQuery/AdminLTE front end, MySQL, DataTables, dompdf, Laravel Excel. `readme.md` is the stock Laravel readme and says nothing about this project.

## Commands

```bash
composer install
php artisan serve
php artisan route:list
php artisan total:used                          # month-end totals (writes to the DB)
vendor/bin/phpunit                              # all tests
vendor/bin/phpunit tests/Feature/ExampleTest.php
vendor/bin/phpunit --filter testBasicTest
npm install && npm run dev                      # Laravel Mix; rarely needed, see Front end
```

No linter is configured. The only tests are the Laravel example stubs. `phpunit.xml` does not override the database, so tests run against whatever `.env` points to: do not add `RefreshDatabase` or other writing tests without configuring a separate test database.

The working copy lives on a network share. Git refuses to run there until the path is added to `safe.directory`.

## Architecture

### Request flow

- `routes/web.php` holds every route. Page routes are closures that return a view; data routes are `Controller@method` strings returning JSON or DataTables responses.
- Each feature is a set: Blade page in `resources/views/`, script in `public/js/my_js/`, controller, and Eloquent model directly under `app/`.
- Several page routes are declared twice. The later declaration, inside the `prevent-back-history` group, is the one that takes effect.
- There is no `auth` middleware on the routes. Access control is done in the layouts (`layouts/admin_layout.blade.php`, `user_layout.blade.php`) with `Auth::user()` checks and JavaScript redirects, so JSON endpoints are reachable without logging in.
- `user_level_id` (1, 2, 3) controls which pages and menu items a user sees.

### Two session mechanisms

`UserController@sign_in` authenticates through Laravel's `Auth`, then also writes to native `$_SESSION` (`user_department`, `user_level`). Controllers call `session_start()` themselves and scope queries by `$_SESSION['user_department']`. Keep both in step, and note that code relying on `$_SESSION` does not work from Artisan.

### Fiscal year and active month

- The fiscal year runs April to March. `fiscal_years.status = 0` marks the current one. Code creates the next year's row when the next month is April and refers to it as `fy_id + 1`.
- Months are stored as English names (`"April"`), not dates.
- The "active month" comes from the raw table `month_config` (`active_month = 1` means the current month, otherwise the previous one), and on days 1-5 it shifts back one more month. This block is copy-pasted in `MonthlyUsedPaperController`, `AddDraftsController`, `AddMonthlyUsedPaperFromDraftsController`, `BeginningBalanceController` and `MailController`. A rule change has to be made in every copy. It uses `subMonth()`, which overflows on month-end dates.

### Balance chain

Per paper, department, month and fiscal year:

beginning balance (plus paper purchases) - monthly used = month-end balance, which becomes next month's beginning balance.

Adding usage (`MonthlyUsedPaperController@add_monthly_used_paper`) updates all of these plus `total_used_papers` and `total_used_per_papers` (status `Under` / `Over` / `On Target` against the monthly target) in one method. `AddMonthlyUsedPaperFromDraftsController` repeats the same logic for draft submission. These writes are not transactional: `DB::commit()` appears without `DB::beginTransaction()`. The method also assumes a monthly target and beginning balance already exist.

### Drafts

`drafts` holds monthly target, paper purchase and beginning balance drafts, distinguished by `category` (`AddDraftsController`). Paper usage drafts are separate, in `monthly_used_paper_drafts`.

### Hardcoded departments

Department IDs are hardcoded (1-14 in `app/Console/Commands/TotalMonthlyUsedPaper.php`, per-department endpoints in `ConsumptionSummaryController`). Adding a department needs code changes.

### Scheduled work and mail

- `app/Console/Kernel.php` schedules `total:used` for the last day of the month, but it does not import `Carbon`, so the `when()` closure fails as written.
- Reminder mail is driven by a browser, not the scheduler: the `/auto_mailer` page must stay open and calls `/send_mail` at 07:30 around month end. `GET /send_mail` sends real email to users in departments that have not reported.

### Database

Migrations do not reproduce the live schema. `month_config`, `user_levels` and `total_used_per_papers` have no migration, the `beginning_balances` migration sits in `database/seeds/`, and columns such as `users.user_level_id` and `drafts.status` are missing. Check the actual MySQL schema rather than trusting `database/migrations/`.

### Front end

Pages load hand-written scripts and vendored AdminLTE straight from `public/` (see `views/shared/js_links/js_links.blade.php`); no build step is involved. Asset URLs are `asset('public/...')` because the web root is the project root (`index.php`, `.htaccess`, `web.config`), and redirects assume the app is served under `/paper_consumption`. Browsers can cache the `my_js` files after an edit.

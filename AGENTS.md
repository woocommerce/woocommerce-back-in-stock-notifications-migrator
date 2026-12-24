# AGENTS.md — Back In Stock Notifications Migrator for WooCommerce

This plugin moves the subscribers, settings and per-product sign-up flags of the Back In Stock Notifications extension into WooCommerce core's customer stock notifications. A merchant runs it once, from **WooCommerce → Status → Tools** or with `wp wc bis-migrate`, then deletes it. `MigrationController` registers the hooks. `Container::get()` builds the shared services, and `MigrationRun` builds the migrators for each run. Branch from `trunk` and merge by pull request. The minimum versions are in the plugin header: write PHP 7.4 syntax.

## Layout

- The release ZIP has no `vendor/`: the main file loads `src/` with its own PSR-4 autoloader.
- `src/Constants.php` names the tables, options and meta keys that classes share. Not every name is there: the map of the old settings is in `Migrators\OptionsMigrator`. The plugin has no tables: it reads the old extension's `woocommerce_bis_*` tables and writes to core's `wc_stock_notifications` tables.
- `src/Runners/` holds the entry points: `ToolsRegistrar` for the Tools screen and `Cli` for WP-CLI. Both drive `MigrationBatchProcessor`, so batching has one implementation.
- Migrators write only through `Writers\Writer`, so a dry run takes the same path and stores no migrated data. A CLI dry run still takes the real run lock and releases it when it ends. They report only through `Report\Reporter`, which logs ids and outcome codes, never rows: rows hold customer emails.
- `tests/playground/` is the preview behind the "Test the build" comment on pull requests ([guide](tests/playground/README.md)).
- Two names. The repository, the package and the ZIP file are `woocommerce-back-in-stock-notifications-migrator`. The slug, the main file, the text domain and the folder inside the ZIP are `back-in-stock-notifications-migrator-for-woocommerce`. Never rename that folder: existing sites would get a second copy instead of an update.

## Commands

Setup: `pnpm install && composer install && composer install --working-dir=tools/php-stubs`. Every script is in `package.json` and `composer.json`. The ones you need most:

| Task | Command |
| --- | --- |
| Lint | `composer check:php`; `composer lint:php:fix` fixes what PHPCS can |
| PHPStan (level 8) | `composer phpstan` |
| PHPUnit | `pnpm run test:php:env:setup` once, then `pnpm run test:php:env --filter <name>` |
| PHPUnit on multisite | `pnpm run test:php:env:multisite --filter MultisiteTests` |
| Tests without WordPress | `composer test:php:isolated` |
| ZIP | `pnpm run build:zip`, or `bash bin/build-zip.sh <commit>` to package a commit |
| Development site | `pnpm run env:dev:start` ([first steps](README.md#development)) |

Before you push, run `composer check:php`, `composer phpstan` and the tests your change touches. No Git hook runs them for you.

What the scripts don't tell you:

- CI also runs `bash bin/hooks/php-lint.sh`, which `pnpm run lint` skips: the version check, then `wp i18n make-pot`, where any warning fails. It needs WP-CLI.
- `composer phpstan` needs the stubs in `tools/php-stubs`. Their lock file is not committed, so CI installs the newest: `composer update --working-dir=tools/php-stubs` does the same. Don't regenerate `phpstan-baseline.neon` to hide a finding.
- PHPUnit finds tests by file name: `*Tests.php` in `tests/php` and `tests/isolated/mappers`, `test-*.php` in `tests/isolated`. A file named `FooTest.php` never runs.
- On the host, `composer test:php:unit` needs `WP_TESTS_DIR` (the WordPress test library) and `WC_CORE_DIR` (`plugins/woocommerce` in a WooCommerce source checkout). `composer test:php:mappers` needs only `WC_CORE_DIR`.
- Both Docker sites pin WooCommerce 11.2.0, the minimum, so tests of later features skip there. CI also runs the latest release and, every Monday, `trunk`. The `Test Runner` workflow runs any other version. For a local WooCommerce checkout, add `.wp-env.test.override.json` with `{"mappings":{"woocommerce-source":"/path/to/woocommerce"}}`.
- Draft pull requests skip PHPUnit (except the isolated suite), the ZIP build and Plugin Check, and `Required checks` fails on purpose until the pull request is ready.
- CodeRabbit and the `AI Code Review` workflow review pull requests.

## Contracts specific to the migrator

- **Nothing registers without legacy data.** The Tools entry, the double-send notice and `wp wc bis-migrate` exist only when the Customer stock notifications feature is on and the old extension's `wc_bis_db_version` option exists. `MigrationController::register()` checks both from autoloaded options.
- **Keys written for WooCommerce core.** The `wc_bis_migration_has_legacy_links` option and the `_wc_bis_legacy_*` notification meta, with token digests in the format of `Mapping\LegacyHash`, are written for a link handler in WooCommerce core, which this code calls `LegacyLinkShim`. They are meant to keep links in emails the old extension sent working after this plugin is deleted: never rename a key or change the format. `uninstall.php` leaves them, `wc_bis_db_version` and all migrated rows in place. `LegacyHashTests` compares both sides when the installed WooCommerce has that class, and skips when it does not. Don't write that core answers those links unless that test runs.
- **WooCommerce `Internal` classes.** They carry no backward compatibility promise, so `wc_bis_migrator_has_required_wc_classes()` lists the ones the plugin uses and gates the boot: add any new one. Raising the minimum WooCommerce version is a breaking change. It touches the plugin header, `WC_BIS_MIGRATOR_MIN_WC_VERSION`, `.wp-env.json`, `.wp-env.test.json`, `php-stubs/woocommerce-stubs` in `composer.json`, `README.md` and `readme.txt`.
- **Public surface.** The `wc_bis_migrator_batch_size` filter, `wp wc bis-migrate status`, `wp wc bis-migrate run` and its flags (`--section`, `--batch-size`, `--dry-run`, `--force`, `--retry-failed`, `--max-batches`, `--yes`), the global `wc_bis_migrator_*` functions and the `WC_BIS_MIGRATOR_*` constants.
- **Run state.** The Tools screen and the CLI share one run through the `wc_bis_migration_*` options. A run stopped on one plugin version may resume on the next, so stored state must stay readable across releases. Markers on the rows (`_wc_bis_legacy_id_*`, `_wc_bis_migration_failed`) record which rows have migrated, so for rows the state option is only a cache. For settings it is the only record: it lists the ones already settled, and without it the next run imports them again over the merchant's later edits. On multisite everything is per site, and `--url` picks the site.

## Rules for every change

Updates land on live stores with years of data and other people's code attached. Anything reachable from outside the plugin is a contract: public and protected methods, hooks with their arguments and timing, templates and their variables, script and style handles, CSS classes, REST routes and schemas, and option, meta, table and scheduled action names.

- **Add, don't change.** Never rename or remove a contract in place. Add the new one, mark the old one `@deprecated` and keep both working. Retire hooks with `do_action_deprecated()` or `apply_filters_deprecated()`. Append hook arguments; never reorder or remove them. To rename a script or style handle, keep the old one as an alias that depends on the new one.
- **Types break callers.** Don't add parameter or return types, `strict_types`, `===` or a strict `instanceof` to code that has shipped: meta and options arrive as `''`, `false` and numeric strings. Never type the parameters of a hook callback or the return of a filter callback. Check the value in the body and pass on unchanged what you don't recognize.
- **Keep overridable methods running.** A fast path that skips a public or protected method switches off third-party subclasses.
- **A new method on an interface that others implement is breaking.** Put it on the concrete class or on a new interface.
- **Check what filters return** before you index it or pass it on, and fall back to a real default, not `0`, `''` or `[]`. `WP_Error` is truthy, so use `is_wp_error()`.
- **Guard optional APIs** with `method_exists()`, `function_exists()` or `class_exists()`. WooCommerce classes differ between the versions the plugin supports.
- **When you remove a filter for a moment,** check `has_filter()` first, then restore the same callback and priority, and only if you removed it.
- **Assume no context.** Code runs in admin, REST, CLI, cron and AJAX, where `$post`, the cart and the session may not exist. Multisite, subdirectory installs and a relocated `wp-content` must keep working: build paths and URLs with WordPress functions.
- **Stored data needs a migration** that existing sites reach: gated on the stored version with a new version key, safe to run twice, and batched when the data can be large. Read old and new formats until it finishes. The previous release must still run on migrated data. Never change a default on existing sites or rename a cron hook or scheduled action. An option or meta key you stop using stays in the database: keep reading it or migrate it.
- **Use core APIs:** CRUD objects and `wc_get_orders()` (direct order SQL breaks HPOS), `wc_get_template()`, Action Scheduler, `wp_remote_get()`, `wc_price()`. Look for an existing helper before you write one.
- **Security:** a capability check and a nonce on every state change, `$wpdb->prepare()` for SQL, `wp_unslash()` then sanitize on input, escape at output, a real `permission_callback` on REST routes, `wp_safe_redirect()`. No `unserialize()` on input, no secrets or personal data in logs.
- **Performance:** no unbounded queries, no queries in loops, no heavy work on `init` or `plugins_loaded`.
- **Tests:** cover the branches you add, including empty, error and old-format input. A test that still passes with the fix reverted proves nothing. Say what is untested rather than write a hollow test.
- **Strings:** translate what people see, ability labels and REST error messages included, with the plugin's text domain. Text that only developers or agents read (ability and schema descriptions, WP-CLI output, `_doing_it_wrong()` and deprecation notices) stays in English, without translation functions.
- **DocBlocks:** `@version x.x.x` on the docblock of any class, trait or interface you modify, `@since x.x.x` on new methods and hooks. `x.x.x` is literal: the release replaces it. CI checks it.
- **Scope:** change what the task needs. No drive-by refactors, renames or reformatting.

If a change touches a contract, say so in the pull request: what changed, who could depend on it, and why it is safe. If you can't tell, stop and ask.

## Changelog and release

- A user-visible change needs one change file in `changelog/`, committed with the pull request. `pnpm run changelog add` writes it and `pnpm run changelog:check` runs the check CI runs. CI reads commits, so an uncommitted file does not count.
- The file has `Significance: patch|minor|major`, `Type: add|fix|tweak|dev`, a blank line, then one line of text. A second line would be read as another entry: put extra detail in a `Comment:` header.
- CI, tooling and docs changes need no entry. The pull request gets the `no changelog` label instead.
- Never edit `changelog.txt`, the `== Changelog ==` section of `readme.txt` or a version string. The release writes them, and `bin/check_versions.sh` fails when they disagree.
- Releases run from the `Start Release` and `Publish release` workflows ([steps](README.md#releasing)). Never push to `trunk` or start a release yourself.

## Shared tooling

The workflows in `.github/workflows/` call pinned workflows in [`woocommerce/.github`](https://github.com/woocommerce/.github), which also holds the release scripts. `bin/build-zip.sh`, `bin/install.sh` and `bin/woo-config.sh` are launchers for `@woocommerce/extension-tooling`. Change shared behavior there, not here. This repository owns:

- `config.woo` in `package.json`: main file, capabilities, ZIP settings, version patterns, PHPUnit legs and the release target. `bash bin/woo-config.sh` validates it and prints it with defaults.
- `exclude.lst`: paths left out of the ZIP, one `zip -x` pattern per line. A leading `/` anchors a pattern at the plugin folder. Everything else in the checkout ships, untracked files included, and CI runs Plugin Check on the result. List each new file that must not ship, here and under `export-ignore` in `.gitattributes`.
- `bin/hooks/`: CI runs `php-lint.sh` after `composer check:php`, and `php-tests.sh` (the mapper tests) after each PHPUnit leg.
- The script names the workflows call: pnpm's `build:zip` and `test:build`, Composer's `check:php`, `phpstan`, `test:php:unit` and `test:php:isolated`, and `bin/install.sh`. Don't rename them.
- The tooling version. When you change `@woocommerce/extension-tooling` in `package.json`, update the fallback version and SHA-512 in `bin/extension-tooling.sh` too. `pnpm run test:build` compares them.

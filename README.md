# WooCommerce Back In Stock Notifications Migrator

Migrates Back In Stock Notifications data into WooCommerce Core's built-in customer stock notifications. Run it once, confirm the results, then delete it.

It carries over:

- **Subscribers**: the legacy `woocommerce_bis_notifications` rows, with their statuses, dates, cancellation sources and email verification state.
- **Settings**: the extension's options, mapped onto the Core feature's equivalents.
- **Product sign-up flags**: the per-product "sign-ups disabled" meta.

## Requirements

- WooCommerce **11.2** or newer, with the **Customer stock notifications** feature enabled.
- The Back In Stock Notifications extension installed on this site at some point. On a site that never had it, the plugin does nothing.

## Install

Download the ZIP from the [latest release](https://github.com/woocommerce/woocommerce-back-in-stock-notifications-migrator/releases/latest) and upload it under **Plugins → Add New → Upload Plugin**, or clone this repository into `wp-content/plugins/`. The plugin needs no build.

## Running a migration

From **WooCommerce → Status → Tools**, or with WP-CLI:

```sh
wp wc bis-migrate status
wp wc bis-migrate run --dry-run
wp wc bis-migrate run
```

A run is batched and resumable. The Tools screen and the CLI share its state, so either can finish what the other started. `run` asks before it writes: `--yes` skips the question, and `--retry-failed` retries the rows an earlier run could not move.

On multisite the migration is per site. Pass `--url` for the site that holds the legacy data: without it, WP-CLI targets the main site, where the command may not exist.

While the old extension is active beside migrated rows, a restock emails the customer twice. The plugin shows a notice until the extension is deactivated.

The migration also stores digests of the tokens in old email links, for WooCommerce Core to read. Those keys and their format are a contract: see [AGENTS.md](AGENTS.md#contracts-specific-to-the-migrator). The guide for merchants is [readme.txt](readme.txt).

## Development

Use the Node.js version in `.nvmrc`, the pnpm version in `package.json`, PHP 7.4 or newer and Composer 2. The scripts need `jq`, and `zip` and `rsync` to build the ZIP. Docker runs the wp-env sites. WP-CLI is needed only for the translation check in `bin/hooks/php-lint.sh`.

```sh
nvm use
pnpm install
composer install
composer check:php
pnpm run env:dev:start
pnpm run wp-env run cli wp plugin activate back-in-stock-notifications-migrator-for-woocommerce
```

The development site runs WooCommerce 11.2.0 and starts with the plugin inactive. It has no legacy data, so the Tools screen shows no migration. For a site with sample data, use the [Playground preview](tests/playground/README.md).

Commands, checks and the rules for changes are in [AGENTS.md](AGENTS.md).

## Releasing

Two GitHub Actions workflows run on `trunk`. Work on `trunk` continues during a release.

1. Check that everything to ship is merged with its change file in `changelog/`, and that an open [milestone](https://github.com/woocommerce/woocommerce-back-in-stock-notifications-migrator/milestones) is named after the version. `Start Release` stops without one.
2. Run [Start Release](https://github.com/woocommerce/woocommerce-back-in-stock-notifications-migrator/actions/workflows/release-start.yml) with the version and, if they change, the WordPress and WooCommerce "tested up to" versions. It opens a `release/X.Y.Z` pull request with the version bump, the compiled `changelog.txt` and the same entries under `== Changelog ==` in `readme.txt`. It comments on the pull request with the changelog compared to the milestone. Read that comment.
3. Review the pull request and wait for its checks, the release smoke test included. Nothing generates `== Upgrade Notice ==` in `readme.txt`: when the release needs one, add a `= X.Y.Z =` entry to the pull request by hand. Changes merged into `trunk` after the branch was cut belong to the next milestone.
4. Run [Publish release](https://github.com/woocommerce/woocommerce-back-in-stock-notifications-migrator/actions/workflows/ci-release.yml) from `trunk` with the release branch: `gh workflow run ci-release.yml --ref trunk -f branch=release/X.Y.Z`. It tests, builds and tags the branch head, publishes a GitHub release with the tested ZIP, merges the pull request, closes the milestone and reports in `#team-somewherewarm-releases`.

The bump sets four version strings: the header `Version`, `WC_BIS_MIGRATOR_VERSION`, the `package.json` version and the `Stable tag` in `readme.txt`. `bin/check_versions.sh` fails when they disagree, or when `changelog.txt` or the `readme.txt` changelog lacks the version.

If a run fails:

- **Start Release failed.** Re-run it only while neither the release branch nor the pull request exists: otherwise it stops at its first checks. If the branch was pushed, follow the recovery steps in the summary of the failed run.
- **A Publish release job failed.** Fix the cause and re-run only the failed jobs. Once an attempt has checked the versions, the workflow refuses a full re-run.
- **GitHub blocked the merge.** The release is already published. Fix the cause and re-run the failed jobs. If the pull request head changed or conflicts, finish the merge through the pull request after checking the tag, and keep new change files.
- **The release needs source changes after it was tagged.** Coordinate before you start another run. Never alter the tag or ZIP of a published version.

### WordPress.org deploy

`config.woo.release.target` is `wordpress.org`, but `package.json` sets no WordPress.org slug, so a release ends at the GitHub release. To turn the deploy on, set `config.woo.release.wpOrgSlug` and the top-level `config.wp_org_slug` to the same slug, and give the repository the `ORG_DEPLOY_SECRET`, `WPORG_USERNAME` and `WPORG_PASSWORD` secrets. `Publish release` then also sends the same ZIP to WordPress.org through [woo-product-deploy](https://github.com/woocommerce/woo-product-deploy). No workflow needs to change.

## Maintainers

The `@woocommerce/somewherewarm` team maintains this repository. `.github/workflows/request-review.yml` asks the team to review pull requests from outside it.

# WordPress Playground preview

A pull request from a branch of this repository, except Dependabot's, gets a "Test the build" comment with a [WordPress Playground](https://wordpress.org/playground/) link, which opens its build in the browser with sample data to migrate. The shared `plugin-test-the-build.yml` workflow in `woocommerce/.github` builds the preview and the comment from the files here. None of them ships in the plugin ZIP.

## Files

| File | What it does |
| --- | --- |
| `setup.php` | Runs once, from the Blueprint. Skips the WooCommerce setup wizard, turns on Customer stock notifications, creates four products and writes the sample data. |
| `preview.php` | Copied into `mu-plugins`. Runs the scheduled actions that are due at the end of each admin page load, and shows a notice that says what the preview holds. |
| `blueprint-browser.json` | The Blueprint for the pull request preview. The workflow replaces `__ARTIFACT_URL__` with the preview artifact URL. |
| `blueprint-local.json` | The same preview for a local checkout. |
| `comment.md` | The pull request comment template. The workflow supplies `$PLAYGROUND_URL` and `$README_URL`. |

## Sample data

The migrator registers only on a site where Back In Stock Notifications was installed at some point, and a public link must not hand out a copy of that paid extension. The migrator never runs the extension's code, though: it reads three tables, a few options and one product meta key. `setup.php` writes those. It creates the tables with `tests/php/Helpers/LegacyStore.php`, the helper the PHPUnit suite uses. The browser preview gets only the PHP files that `playground-files` lists in `.github/workflows/test-the-build.yml`: add any new file `setup.php` loads.

- Nine subscribers: three waiting for a restock (one of them a registered customer), one who never followed the double opt-in link, one already notified, one who unsubscribed, one cancelled by an admin, and two the migration cannot move (a deleted product, an address that is not an email address).
- The extension's settings: double opt-in on, unverified sign-ups deleted after 14 days, and a custom subject and heading for the back-in-stock email.
- One product, "Walnut serving board", with sign-ups switched off.

After a migration the Tools screen reports nine subscribers checked and two skipped, and WooCommerce > Notifications lists seven.

`setup.php` stores the subscriber count that the notice in `preview.php` shows. The rest of the notice and the text of `comment.md` repeat these numbers by hand. When you edit `setup.php`, keep them and this file in step.

## Limits

A site in a browser Playground has no WP-Cron, and cannot send itself the request Action Scheduler uses to start a queue. So `preview.php` fires Action Scheduler's own `action_scheduler_run_queue` hook when an admin page load ends. With nine rows the migration is done by the time the page that started it has loaded, so a reload shows the result, and the "Running now" and "Paused" states never show.

`comment.md` says what else the preview cannot show. It also cannot show legacy email links (the sample rows carry no tokens), WP-CLI or multisite, and nine tidy rows say nothing about a table with a million. To try a migration against real data, use a copy of a store that has it.

## Running it locally

From the root of a checkout:

```sh
npx @wp-playground/cli@3.1.64 server --login --blueprint=tests/playground/blueprint-local.json \
	--mount-dir . /wordpress/wp-content/plugins/back-in-stock-notifications-migrator-for-woocommerce
```

This installs WooCommerce, mounts the checkout as the plugin and serves the site locally. The Blueprint logs you in as `admin` and opens WooCommerce > Status > Tools. Code changes apply on the next page load. Stop and start the command to get the sample data back.

## Safety

Both PHP files do nothing unless the `WC_BIS_MIGRATOR_PLAYGROUND_PREVIEW` constant is defined, and only the two Blueprints define it. `setup.php` also stops on a site that already has the `wc_bis_db_version` option, because creating the sample tables drops the legacy ones first.

The link never asks for a credential.

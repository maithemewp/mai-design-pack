# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now

1.2.6 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes`, PHPStan at level 5 with a day-one baseline (4 errors), `config.platform.php` pinned to `Requires PHP` 8.1, and `mai-sites.json` gitignored. Composer deps are current (PUC 6.0, deployable-guard 1.2.0).

## Next

- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it.

## Blocked / waiting on

Nothing.

## Verify

- `zsh ~/Plugins/.agents/audit.sh mai-design-pack` prints only the plugin name.
- `composer install && composer stan` reports no errors (do it in a throwaway copy, or rerun `composer install --no-dev && composer dump-autoload --no-dev` after).
- `php <deployable-guard v1>/bin/deployable-guard check --root=.` prints OK.
- Smoke on every local Herd site that symlinks this repo: plugin active, homepage 200, no new Mai or PUC lines in `debug.log`.

## Gotchas

- Product naming: Mai Theme Pro is the product, Design Pack is the patterns, and this repo is the Mai Pro Plugin.
- PHPStan analyses `patterns/` too, since the pattern files are PHP that ships.
- Paid plugin: pushing an annotated `X.Y.Z` tag creates the GitHub Release through `.github/workflows/release.yml`.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.

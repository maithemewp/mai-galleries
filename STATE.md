# State
Updated: 2026-12-08 by Claude (Opus 5.5)

## Now
1.3.1 is released (PUC 6.0). `develop` carries the fleet "current and consistent" pass: the fleet exclusion list in `.distignore` and `.gitattributes` (byte-identical to mai-accordion's), PHPStan at level 5 with a day-one baseline (50 errors, mostly Mai Engine functions and the plugin's own constants, which are defined inside a class method), and `config.platform.php` pinned to `Requires PHP` 8.1. Composer deps were already current (PUC 6.0, deployable-guard 1.2.0).

## Next
- Patch re-release with the new exclusions (fleet plan decision 4B), when Mike approves it. Releases go like 1.2.7 and 1.3.0: a version commit on `develop` (header, `MAI_GALLERIES_VERSION`, dated changelog), merge into `master` as `Merge branch 'release/X.Y.Z'`, then tag. `release-qa.sh postrelease` warns about the develop tip because this repo doesn't always merge the tag back. Ignore it.

## Blocked / waiting on
Nothing. The auto-mode permission check refuses tags and releases, so Mike runs those.

## Verify
- `zsh ~/Plugins/.agents/audit.sh mai-galleries` prints only the plugin name.
- `composer install && composer stan` reports no errors.
- Front end: a Masonry gallery has `has-columns is-masonry`, computes `display: block` with `column-count` matching the Columns setting, images fill their column, CLS near 0.
- Editor: same, plus row gap between stacked images.
- Stylesheet URL carries `ver=<version>.<file date>`, not the WordPress version.

## Gotchas
- Detect Mai Engine features with `function_exists()`, never a version number. 1.2.6 fataled on older Mai Engine by calling a 2.41.0 function.
- Never set aspect-ratio on masonry images. Lazy images with `sizes="auto"` get `contain: size` from Chrome, so their shape comes only from the width and height attributes.
- The editor and front end share one stylesheet handle, `mai-galleries`, registered in `mai_gallery_register_style()`. block.json points at the handle, not the file.
- Columns set to Fit do not work with Masonry. Left on purpose.
- `assets/css/mai-galleries.min.css` is edited by hand. There is no build step and no test suite.
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev && composer dump-autoload --no-dev` before committing vendor.

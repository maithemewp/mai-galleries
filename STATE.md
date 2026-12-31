# State
Updated: 2026-12-30 by Claude (Opus 5.6)

## Now
1.3.3 is released (the PHP guard: on PHP older than 8.1 the plugin turns itself off with a notice). Composer deps are current, PHPStan is clean at level 5 with its baseline, and `Tested up to` is 7.2.

## Next
- Nothing planned. Releases go like 1.3.2 and 1.3.3: a version commit on `develop` (header, `MAI_GALLERIES_VERSION`, dated changelog), merge into `master` as `Merge branch 'release/X.Y.Z'`, tag, then fast-forward `develop`. `release-qa.sh postrelease` warns about the develop tip because this repo doesn't always merge the tag back. Ignore it.

## Blocked / waiting on
Nothing. The auto-mode permission check refuses tags and releases, so Mike runs those.

## Verify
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
- A dev `composer install` writes dev packages into `vendor/composer/installed.json`. Run `composer install --no-dev` before committing vendor.

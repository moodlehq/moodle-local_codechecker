# Repository guidance

## Project layout

- This is the Moodle `local_codechecker` plugin, installed at `local/codechecker` in a Moodle checkout.
- `index.php`, `renderer.php`, and `settings.php` provide the web interface; `run.php` is the CLI entry point.
- `classes/runner.php`, `classes/report.php`, and `locallib.php` implement the plugin's integration with PHP_CodeSniffer.
- User-facing strings belong in `lang/en/local_codechecker.php`.
- PHPUnit tests are in `tests/locallib_test.php`; Behat features are in `tests/behat/`.

## Development

- Follow Moodle coding style and preserve the PHP and Moodle compatibility requirements in `composer.json` and `version.php`.
- Keep changes focused. Do not reformat test fixtures: some deliberately contain coding errors or unusual line endings.
- The coding standard is maintained upstream in [moodlehq/moodle-cs](https://github.com/moodlehq/moodle-cs). This repository provides the Moodle web and CLI integration.
- Dependencies are managed through Composer, and `vendor/` is tracked and shipped with the plugin. Do not hand-edit vendored code; update dependencies through Composer and keep `composer.lock` and `thirdpartylibs.xml` consistent.

## Validation

- Lint changed PHP files with `php -l path/to/file.php`.
- Check changed PHP files with `vendor/bin/phpcs --standard=moodle path/to/file.php`.
- The authoritative integration checks are in `.github/workflows/ci.yml`. They install Moodle and run `moodle-plugin-ci` across supported Moodle, PHP, and database combinations.
- PHPUnit and Behat checks require an initialized Moodle test environment; this repository is not a standalone Moodle installation. In the configured CI environment, use `moodle-plugin-ci phpunit` and `moodle-plugin-ci behat --profile chrome`.
- Validate release workflow changes with `actionlint .github/workflows/moodle-release.yml`.

## Releases

- Follow [docs/ReleaseNewVersion.md](docs/ReleaseNewVersion.md).
- Release initiation is human-only. Agents may prepare and validate changes, but must not create or push release tags or trigger publishing workflows.
- Maintain `CHANGELOG.md` in Keep a Changelog format, with unreleased work under `[Unreleased]` and released entries headed `## [vX.Y.Z] - YYYY-MM-DD`, optionally followed by a release name.
- Keep `$plugin->release` in `version.php` consistent with the release tag without its leading `v`, and increase `$plugin->version` for every release.
- Tag pushes publish externally: `.github/workflows/moodle-release.yml` creates the GitHub release, then submits the tagged package to Moodle Marketplace.
- Marketplace release notes must contain only the relevant release entry and be no longer than 10,000 characters; never submit the whole changelog as release notes.

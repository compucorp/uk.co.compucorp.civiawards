[![Tests](https://github.com/compucorp/uk.co.compucorp.civiawards/actions/workflows/unit-test.yml/badge.svg)](https://github.com/compucorp/uk.co.compucorp.civiawards/actions/workflows/unit-test.yml)

# CiviAwards

## Is CiviAwards for me?
The CiviAwards extension depends on (uk.co.compucorp.civicase) extension and provides functionality for creating Awards/Grants, managing Applications
and processes.

## How do I get CiviAwards?

### Technical Requirements
* CiviCRM 5.51 or later. The automated tests run on CiviCRM 6.4.1 with PHP 8.3.
* [CiviCase](https://github.com/compucorp/uk.co.compucorp.civicase/releases), preferably the latest version, with its own dependencies ([Shoreditch](https://github.com/civicrm/org.civicrm.shoreditch) and [Usermenu](https://github.com/compucorp/uk.co.compucorp.usermenu)).

### Installation
If this is the first time you use a CiviCRM extension, please see the [CiviCRM extensions guide](https://docs.civicrm.org/sysadmin/en/latest/customize/extensions/ "CiviCRM Extensions Installation") for full instructions and information on how to set and configure extensions.

You can get the latest release of CiviAwards from [Github repository release page](https://github.com/compucorp/uk.co.compucorp.civiawards/releases).

Contact info@compucorp.co.uk if you need any assistance with installation.

## Running the tests
Both test suites run against an installed CiviCRM site with CiviCase enabled, because they use `cv` to find CiviCRM core and the extensions.

PHPUnit 9 tests (headless, under `tests/phpunit`). Point `TEST_DB_DSN` at an empty test database first (the workflow sets `$GLOBALS['_CV']['TEST_DB_DSN']` in `civicrm.settings.php`), then from the extension directory:

```bash
phpunit9
```

JavaScript (Karma/Jasmine) tests under `ang/test`, with Node from `.nvmrc` and Chrome available (set `CHROME_BIN` if Chrome is not on the default path):

```bash
npm ci
npx gulp test
```

The GitHub Actions workflow in `.github/workflows/unit-test.yml` builds such a site (CiviCRM 6.4.1 on the `compucorp/php-fpm.civicrm:8.3` image, PHP 8.3, MySQL 8.0) and runs both suites on every pull request.

## Support
Please contact the following email if you have any question: <hello@compucorp.co.uk>

Paid support for this extension is available, please contact us either via Github or at <hello@compucorp.co.uk>

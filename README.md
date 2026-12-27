# utm.codes - WordPress

[![PHPUnit Tests](https://img.shields.io/github/actions/workflow/status/asdfdotdev/utm.codes-WordPress/phpunit-tests-8.yml?style=for-the-badge&logo=github&logoColor=white&label=PHPUnit%20(8.x))](https://github.com/asdfdotdev/utm.codes-WordPress/actions)
[![PHPUnit Tests](https://img.shields.io/github/actions/workflow/status/asdfdotdev/utm.codes-WordPress/phpunit-tests-nightly-8.yml?style=for-the-badge&logo=github&logoColor=white&label=PHPUnit%20Nightly%20(8.x))](https://github.com/asdfdotdev/utm.codes-WordPress/actions)
[![PHPUnit Tests](https://img.shields.io/github/actions/workflow/status/asdfdotdev/utm.codes-WordPress/phpunit-tests-legacy-8.yml?style=for-the-badge&logo=github&logoColor=white&label=PHPUnit%20(Legacy%208.x))](https://github.com/asdfdotdev/utm.codes-WordPress/actions)

Welcome to the developer repository for utm.codes, a WordPress plugin that makes creating analytics friendly marketing links quick and easy.

For more information about this plugin [visit utm.codes](https://utm.codes/wordpress).

To download just the plugin (without the developer extras in this repo) check out [utm.codes on WordPress.org](https://wordpress.org/plugins/utm-dot-codes/).

**Try utm.codes Now!** Use the new "Live Preview" available at WordPress.org to try utm.codes directly in your browser. [Click here to visit WordPress.org](https://wordpress.org/plugins/utm-dot-codes/)

### Compatibility

[![WordPress Compatibility](https://img.shields.io/badge/WordPress-6.4%20--%207.2-0678BE?style=for-the-badge&logo=wordpress&logoColor=white)](https://www.drupal.org/)
[![PHP Compatibility](https://img.shields.io/badge/PHP-7.4%20--%208.4-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net/)

utm.codes is developed for, and tested with, platform versions covering [the majority of WordPress users](https://wordpress.org/about/stats/), including:

- WordPress  6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 7.0, and 7.1
- PHP 7.4, 8.0, 8.1, 8.2, 8.3, and 8.4

## Branches

**main** - Contains the latest usable code and will mirror the code available for download from WordPress.org.

**development** - This branch will at times be more experimental and may contain incomplete and/or untested ideas. Please reference latest commit messages/tags for further details. This branch should be used for development and experimentation only and not deployed to a production environment.

## Repository Contents

```
.
├── .github
├── .wordpress
├── _build
│   ├── javascript
│   └── styles
├── _test
├── assets
│   ├── css
│   └── js
├── classes
│   └── shorten
├── img
├── languages
└── test
    ├── css
    └── js
```

- **.github** - GitHub.com development resources including workflows and various documentation
- **.wordpress** - WordPress.org resources including live preview blueprint and screenshots
- **_build** - Static resource build files used to compile our javascript and stylesheet
- **_test** - PHPUnit unit, integration, and ajax test resources
- **assets** - Compiled admin stylesheet and javascript used by our plugin
- **classes** - Core classes used by our plugin
- **img** - Our awesome logo
- **languages** - Portable Object Template (.pot) file for plugin translation

## Build Process

utm.codes uses webpack. Prerequisites include a working and reasonably up-to-date install of node and npm.

For instructions on running the build check out the [README](./_build#readme).

## Tests

For instructions on running test check out the [README](./_test#readme).

## Providing Feedback

We would be delighted if you'd submit a review of this plugin. [Click here to post a review.](https://wordpress.org/plugins/utm-dot-codes/)

If you'd like to contribute to utm.codes please reference our [code of conduct](./.github/CODE_OF_CONDUCT.md) and [contributing](./.github/CONTRIBUTING.md) guides.

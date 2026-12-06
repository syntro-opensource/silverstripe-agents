# Silverstripe Agents


[![🎭 Tests](https://github.com/syntro-opensource/silverstripe-agents/workflows/%F0%9F%8E%AD%20Tests/badge.svg)](https://github.com/syntro-opensource/silverstripe-agents/actions?query=workflow%3A%22%F0%9F%8E%AD+Tests%22+branch%3A%22master%22)
[![codecov](https://codecov.io/gh/syntro-opensource/silverstripe-agents/branch/master/graph/badge.svg)](https://codecov.io/gh/syntro-opensource/silverstripe-agents)
![Dependabot](https://img.shields.io/badge/dependabot-active-brightgreen?logo=dependabot)
[![phpstan](https://img.shields.io/badge/PHPStan-enabled-success)](https://github.com/phpstan/phpstan)
[![composer](https://img.shields.io/packagist/dt/syntro/silverstripe-agents?color=success&logo=composer)](https://packagist.org/packages/syntro/silverstripe-agents)
[![Packagist Version](https://img.shields.io/packagist/v/syntro/silverstripe-agents?label=stable&logo=composer)](https://packagist.org/packages/syntro/silverstripe-agents)

A Silverstripe module for building AI agents that assist website visitors, with a built-in CMS agent for managing and editing content.

## Introduction
Creating forms compatible with the [Bootstrap CSS framework](https://getbootstrap.com)
using the provided form fields by Silverstripe is not an easy thing to do.
Silverstripes' internally used form fields are not intended to be frontend
fields in the first place, meaning the framework is very opinionated about how
these fields are rendered in the admin UI and imposes these standards for frontend
fields. These standards however are not very compatible with Bootstrap, especially
Bootstrap v5.

To counter this, this module introduces a new set of fields, which behave like
the originals, but render in a bootstrap compatible way. They also add a separate
`holderClasses` attribute, which allows the easy formatting of forms using
spacing classes.

## Installation
To install this module, run the following command:
```
composer require syntro/silverstripe-bootstrap-ai
```

## Usage
### Quick Start

### Example

### Docs
> no docs yet

## Contributing
See [CONTRIBUTION.md](CONTRIBUTION.md) for mor info.

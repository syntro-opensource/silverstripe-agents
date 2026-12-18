# Silverstripe Agents

* **Always be as concise as possible. Sacrifice grammar if it means an answer can be more concise.**

This is a Silverstripe module providing agent-capabilities for Silverstripe websites.

## Documentation

Documentation is necessary, both for Using and developing this Model. `silverstripe-agents` has two documentation-roots and
the `README.md` file:

| Folder             | Use                                                                                                                                                                                                                            |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/docs/developer/` | This documentation is intended for human readers. It is supposed to describe how to use this module in a project. It **must** be well structured, easy to understand and focused on the important information for a developer. |
| `/docs/agents/`    | This documentation directory is intended to store information about the module and its workings for other agents to continue development. Information here can be densely packed, but should be split into files by topic.     |
| `/README.md`       | This document is the first contact with this module for everyone. It should be treated as such and concisely list features, quick setup instructions and Links to the developer documentation.                                 |


## Development Environment

We use [ssdev](https://github.com/syntro-opensource/ssdev) for module development. 
It provides a development environment for this module with a base installation.

in regular use, the installation is available under http://localhost/. With the `--agent` flag, 
The port can be chosen random. Use `ssdev ports` in the project root to find out which port is
used. The admin username:password combination is `admin`:`admin`.

### Running commands
Commands concerning Silverstripe, composer and php tests **must** run via 
```bash
ssdev exec -- ... #or
ssdev run -- ...
```
Commands using `ssdev exec --` and `ssdev run --` run in the root of the Silverstripe installation, 
not in the project root.

### Test Suites
You must run PHP checks from the module with: 
```bash
npm run phpstan
npm run phpcs
npm run phpcbf
npm run phpunit
``` 
These npm scripts execute the tools through
`ssdev exec` in the Silverstripe installation; start the environment with `ssdev up`
before running them. `phpcbf` applies automatic formatting fixes.

### Updating Module requirements

Module requirements must be managed using `ssdev exec -- composer -d="/workspace/module/"`.

ssdev will automatically install any requirements defined under the `require`-key in the `composer.json`
file. If additional modules from `require-dev` are needed for development, add them to the 
`ssdev.module-deps` key of the `package.json` file. After every update to the requirements, 
run `ssdev update-module-deps`

### Adding Configuration and Code to the Silverstripe Development Installation
To add any code or config to the silverstripe installation in the container for development, place the 
files under `/development/app/...` directory. These files are never committed to the repository.

### Working with Frontend Code
Frontend code is created in bundles under `/client/src` and bundled using webpack. The packages are defined in
`webpack.config.js`. After changes to the source, run
```bash
npm run build
```
to update the frontend assets.

## Coding Conventions

- Custom PHP classes use the `Syntro\SilverstripeAgents\` namespace, organised by domain.
- For Dates ande Datetimes, always use `DBDatetime::now()` to get the current date and Time.
  - Also use the existing methots of `DBDateTime` for date comparison with the current date
- To get the DBxxxx Objects from a `DataObject` instead of the template-value, use `$object->obj('Property')`
- DataObjects should always have at least:
  - `$table_name`, `$singular_name` and `$plural_name`
  - Permission methods (`canCreate`, `canView`, ...)
- You must use the silverstripe getters for relations and not get them by ID (eg. `$this->RequirementSet` for has_one or `$this->Players()` for has_many / many_many)
- Follow the project's PHPCS configuration and PSR-2 conventions.
- PHP class properties and methods **must** have docblocks.
- PHP class properties which define Silverstripe config variables used by the yaml config engine **must** specify `@config` in their docblock:
```php
    /**
     * Defines db fields that are translatable.
     * @config
     * @var array
     */
    private static $translate = [
        'CustomBulletText',
    ];
```
- Git commit prefixes are `add:`, `fix:`, `change:`, `deprecate:`, `remove:`, and `Bump:`.

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues using `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Use `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Use the single-context layout. See `docs/agents/domain.md`.

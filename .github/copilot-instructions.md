# Silverstripe Agents

* **Always be as concise as possible. Sacrifice grammar if it means an answer can be more concise.**

This is a Silverstripe module providing agent-capabilities for Silverstripe websites.

## Development Environment

We use [ssdev](https://github.com/syntro-opensource/ssdev) for module development. 
It provides a development environment for this module with a base installation.

in regular use, the installation is available under http://localhost/. With the `--agent` flag, 
The port can be chosen random. Use `ssdev ports` in the project root to find out which port is
used. The admin username:password combination is `admin`:`admin`.

Commands using `ssdev exec --` and `ssdev run --` run in the root of the Silverstripe installation, 
not in the project root. The Project is located under `/workspace/module/`

### Updating Module requirements

Module requirements can be managed using `ssdev exec -- composer -d="/workspace/module/"`.

ssdev will automatically install any requirements defined under the `require`-key in the `composer.json`
file. If additional modules from `require-dev` are needed for development, add them to the 
`ssdev.module-deps` key of the `package.json` file. After every update to the requirements, 
run `ssdev update-module-deps`

### Adding Configuration and Code to the Silverstripe Development Installation
To add any code or config to the silverstripe installation in the container for development, place the 
files under `/development/app/...` directory. These files are never committed to the repository.

### PHP checks
Run PHP checks from the module checkout with `npm run phpstan`, `npm run phpcs`,
`npm run phpcbf`, or `npm run phpunit`. These npm scripts execute the tools through
`ssdev exec` in the Silverstripe installation; start the environment with `ssdev up`
before running them. `phpcbf` applies automatic formatting fixes.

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
- PHP class properties which define Silverstripe config variables used by the yaml config engine **must** specify `@config` in their docblock.
- Git commit prefixes are `add:`, `fix:`, `change:`, `deprecate:`, `remove:`, and `Bump:`.

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues using `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Use `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Use the single-context layout. See `docs/agents/domain.md`.

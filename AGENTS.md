

## PHP checks

Run PHP checks from the module checkout with `npm run phpstan`, `npm run phpcs`,
`npm run phpcbf`, or `npm run phpunit`. These npm scripts execute the tools through
`ssdev exec` in the Silverstripe installation; start the environment with `ssdev up`
before running them. `phpcbf` applies automatic formatting fixes.

## Agent skills

### Issue tracker

Issues and specs are tracked in GitHub Issues using `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Use `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Use the single-context layout. See `docs/agents/domain.md`.

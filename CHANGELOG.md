# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### CI/CD

- Sync dependabot-auto-merge with the approved template (#21)
- Auto-merge dependabot github-actions minor/patch (#19)

### Dependencies

- **deps:** Bump stefanzweifel/git-auto-commit-action (#18)

### Other

- Run workflows on PHP 8.4 (#22)
- Auto-assign issues and pull requests

## [1.0.2] - 2026-10-28

### CI/CD

- Let the Pint workflow push its fixes
- Auto-merge dependabot github-actions minor/patch

### Dependencies

- **deps:** Bump shivammathur/setup-php (#15)
- **deps:** Bump orhun/git-cliff-action in the actions-deps group (#13)

### Testing

- Load package migrations with pest-plugin-database-migrations

## [1.0.1] - 2026-09-23

### Bug Fixes

- Restore FK-safe migration order for webhook_logs
- Pin GitHub Actions to commit SHA (run-tests.yml)
- Pin GitHub Actions to commit SHA (phpstan.yml)
- Pin GitHub Actions to commit SHA (fix-php-code-style-issues.yml)

### CI/CD

- Retry the CHANGELOG push with rebase
- Standardize tests workflow
- Standardize dependabot config
- Standardize tests workflow
- Generate CHANGELOG with git-cliff on push
- Add git-cliff config
- Run tests against sqlite, mysql, and postgres

### Dependencies

- **deps:** Bump actions/checkout in the actions-deps group

### Documentation

- Update banner to portfolio design
- Standardize README section structure
- Add Buy Me a Coffee sponsor link

### Miscellaneous Tasks

- Add GitHub Sponsors to FUNDING.yml

## [1.0.0] - 2026-06-24

### Other

- Initial release of laravel-webhooks



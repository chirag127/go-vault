# Changelog

All notable changes documented here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased] - 2026-11-30

### Chore
- Bump six dependencies in the all-deps group.

## [Unreleased] - 2026-11-24

### Chore
- bump github.com/go-chi/chi/v5 from 5.3.1 to 5.4.0

## [Unreleased] - 2026-08-13
### Changed
- docs: comprehensive README + topics
- fix(ci): pass github_token to buf-setup-action to avoid rate-limit download failures

## [Unreleased] - 2026-08-12
### Changed
- fix: rate limiter fixed window; correct stats field; add cache tests
- ci: add auto-issue-triage, release-notes, changelog via chirag127/workflows
- fix: reject URLs with empty host in validateURL
- fix: resolve all golangci-lint issues
- fix: update golangci-lint to v2.12.2 and align go.mod version
- fix: suppress PACKAGE_DIRECTORY_MATCH buf lint rule
- fix: remove googleapis dep and http annotations from proto
- feat: initial implementation of go-vault URL shortener microservice

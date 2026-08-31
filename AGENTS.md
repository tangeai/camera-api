# Repository Guidelines

## Repository purpose

This repository contains the Camera API Codex/Claude-style skill contract for querying devices, online state, cloud events, thumbnails, and user-authorized screenshots.

## Source layout

- `SKILL.md`: complete trigger, authentication, API routing, privacy, polling, and output contract.

## Validation

- `git diff --check`
- `manually verify all documented HTTP methods and paths against the authoritative API`

## Change boundaries

The skill handles device identifiers, signed image URLs, and user media. Never hard-code credentials or expose signed URLs. Any write-like directive such as triggering a screenshot must remain explicitly scoped to the user's request.

Create a focused branch from the latest `main`, run the relevant validation, and merge through a pull request. Do not push directly to the default branch.

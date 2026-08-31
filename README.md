# Camera API Skill

A skill definition for querying Tange camera devices and cloud events. It covers device-name resolution, online state, latest thumbnails, daily event summaries, event details, and user-requested screenshot capture with bounded polling.

## Files

- `SKILL.md`: the complete runtime contract, including triggers, authentication, endpoint routing, privacy rules, and response formatting.

## Required environment

- `TIVS_API_KEY`
- `TIVS_APP_ID`

Credentials must be injected by the runtime. Never add real keys, device IDs, signed image URLs, or customer media to this repository.

## Validation

This repository has no executable test harness yet. For every change:

1. Run `git diff --check`.
2. Verify each HTTP method and path against the authoritative API.
3. Check that screenshot polling remains bounded and that signed image URLs are not returned directly.
4. Review device and media handling for privacy leakage.

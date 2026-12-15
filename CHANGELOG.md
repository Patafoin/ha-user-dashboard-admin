# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [1.0.3] - 2026-12-15

### Security

- The kiosk switches only obey administrators (and automations or scripts started by Home Assistant itself). Home Assistant lets every user call switch actions, so a user who is not an administrator could turn their own kiosk mode off, or change another user's.
- A dashboard button that flips a kiosk switch now only works for administrators. To let someone leave kiosk mode, keep going through an automation (see the README example): automations still can.

## [1.0.2] - 2026-12-10

### Fixed

- Kiosk mode now stays on in the iOS Companion App. When its own kiosk mode is off, the app switches the frontend's kiosk mode off every time it connects, right after the integration has turned it on. The integration now turns it back on while the user's rule asks for it.

## [1.0.1] - 2026-11-05

### Fixed

- Diagnostics no longer include Home Assistant user ids: they are redacted, since diagnostics often end up in public issues (HACS review).

## [1.0.0] - 2026-11-04

First stable release: same code as 1.0.0b1, validated in daily use (two tablets in kiosk mode with the Android Companion app, enforced rules, admin console). See the 1.0.0b1 notes below for the feature list.

## [1.0.0b1] - 2026-11-01

First public pre-release.

### Added

- Admin console (sidebar panel, administrators only): one card per user with sidebar entries (visible / hidden, order), default dashboard, kiosk mode, and how the rule applies (initial, enforced, not managed).
- Sidebar and default dashboard written into the per-user preferences the official frontend reads; enforced rules are re-applied when the user changes them.
- Kiosk mode per user, using the frontend's native kiosk mode, and one kiosk switch per user.
- Safeguards: an administrator always keeps Settings and the console, and cannot be put in kiosk mode.
- Security box: administrator status, admin-only dashboards, hidden dashboards still reachable by URL.
- Users created, removed or promoted to administrator are taken into account without a restart.
- Diagnostics; interface in English, French, German and Spanish.

# Changelog

All notable changes to SourdoughSovereign will be documented in this file.

Format loosely follows Keep a Changelog. Loosely. Deal with it.

---

## [2.4.1] - 2026-07-02

### Fixed
- Fermentation scheduler was off by ~47 minutes on bulk ferment windows when ambient temp dipped below 18°C — traced back to a unit conversion bug Priya introduced in the temp-normalization layer back in March (see #GH-1183, also BAKE-441)
- The scheduler now actually respects the `preferred_start_offset` field instead of silently ignoring it like it has been doing since basically forever. Sorry. This was embarrassing.
- Compliance API endpoint `/v2/allergen/report` was returning 422 on payloads with nested cross-contact entries — fixed the schema validator, added a guard for null `cross_contact_matrix` (why was this nullable?? it was never supposed to be nullable)
- Allergen map: gluten cross-contact zone boundaries were drawn wrong for shared-equipment workflows. The polygon clipping logic had an off-by-one in the edge iterator. Fixed. Closes #BAKE-502.
- Removed stale `rye_override` flag that was hardcoded to `True` in the hydration calc — nobody caught this for 6 weeks, which is fine, everything is fine

### Changed
- Fermentation window display now shows local time instead of UTC. Yes, this should have always been the case. No, I don't want to talk about it.
- Allergen confidence scores recalibrated against updated FDA cross-contact tables (Q1 2026 release). The old numbers were from 2024, which, yeah.
- Compliance API now returns a `warnings[]` array alongside results for near-miss allergen thresholds — Fatima asked for this in the standup like two months ago, finally got to it

### Added
- `GET /v2/schedule/dry-run` endpoint — lets you preview a full fermentation schedule without committing it to the DB. Useful for the UI folks (hi Marcus)
- Allergen map now includes oat contamination zones, which we were missing entirely. Noted in issue #BAKE-488 since April 14th. Sorry to everyone who filed that.

### Notes
<!-- this release was supposed to go out last Friday but the compliance sandbox was down, very cool, love that for us -->
<!-- TODO: ask Dmitri about the levain temp probe calibration issue he mentioned — might be related to the scheduler drift -->

---

## [2.4.0] - 2026-05-19

### Added
- Full fermentation schedule v2 engine (replaces the janky cron-based thing from 2024)
- Allergen map MVP with gluten, tree nut, sesame zones
- Compliance API v2 — breaking change from v1, migration guide in `/docs/migration-v2.md`
- Dashboard widgets for proofing stage visualization

### Fixed
- Hydration calculator was using baker's percentage wrong. I don't want to revisit this.
- Session tokens weren't expiring properly on mobile clients

---

## [2.3.8] - 2026-03-02

### Fixed
- Critical: starter health scores could go negative. They cannot go negative. Starters are not in debt.
- Various timezone handling bugs (the saga continues)

### Changed
- Bumped minimum node to 20.x because we needed `structuredClone` and I wasn't going to polyfill it

---

## [2.3.0] - 2025-11-30

### Added
- Starter tracking module with feeding reminders
- Basic allergen flagging (v1, very rough)
- REST API for third-party integrations (bakery POS systems etc.)

---

## [2.0.0] - 2025-06-14

Initial public release. It works. Mostly.

<!-- legacy — do not remove below this line -->
<!-- [UNRELEASED] hydration v3 blocked on CR-2291 since 2025-09-01, do not ask -->
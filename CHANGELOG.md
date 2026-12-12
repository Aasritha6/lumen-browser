# Changelog

## v0.0.5 — early-development checkpoint

Behavior-preserving architecture and maintenance release. No feature or intended UI changes.

### Maintenance

- Split the Rust browser host and React shell into focused modules while keeping the existing browser behavior and public command/profile formats.
- Removed only verified-unreachable legacy GTK window helpers.
- Made the library page module's dependencies explicit and documented the architecture and regression process.
- Added an isolated Hyprland acceptance launcher for local desktop checks.
- No runtime or development dependencies were added or upgraded.

### Verification

- 31 Rust tests and 11 UI tests (53 assertions) pass; the locked release build, TypeScript check, and production UI build pass.
- Five matched isolated baseline/refactored runtime and performance runs found no refactoring-attributable regression.
- Physical Hyprland input, fractional scaling, and gesture acceptance remain pending. See [the manual acceptance checklist](docs/MANUAL_HYPRLAND_ACCEPTANCE.md).

This early-development version originated as a published release of the personal source repository; this organization repository starts a fresh history and does not recreate that tag. The documented regression audit leaves physical Hyprland input and fractional-scale acceptance unverified. See [the manual acceptance checklist](docs/MANUAL_HYPRLAND_ACCEPTANCE.md).

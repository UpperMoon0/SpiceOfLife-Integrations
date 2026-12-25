# Changelog

This file tracks Spice of Life Integrations, independently of upstream Forge and mod release histories.

## 0.1.1

- Replace exact TFC/Sophisticated Core version gates with optional-mod API and injection-target inspection. Compatible versions no longer silently disable native TFC hunger restoration or backpack ordering.
- Log the exact missing/changed API when compatibility checks fail.

## 0.1.0 — Unreleased

### Added

- Standalone Forge 1.20.1 addon targeting Spice of Life Classic 2.13, without patching or repackaging upstream mod jars.
- Optional TerraFirmaCraft 3.2.25 consumption bridge that preserves native food handling and food-data identity while applying Classic depletion to hunger and resulting saturation.
- Native handling for water, nutrients, extended TFG food metadata, and rotten-food behavior, with TFG Core 0.9.23 as a staging target.
- Optional depletion-aware Sophisticated feeding order targeting Core 1.3.84.2308 and Backpacks 3.24.67.2109, with stable slot-order ties, current-history ranking, and native eligibility checks.
- Basket-aware scoring and consumption handling, including the direct-basket path.
- Server configuration switches for both integrations and an opt-in positive-multiplier hunger floor, disabled by default.
- Optional integrations initially require exact supported dependency versions.

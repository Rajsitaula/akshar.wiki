# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **Theme-Aware 9-Step Interactive Tour (`AksharGuideScreen`, `AksharTour`, `GuideSpotlight`, `AksharKeyboardIllustration`, `ThemePreviewCard`):**
- Replaced the static guide list with a 9-step graphical tour drawn on an interactive keyboard illustration rendered in the user's active theme with spotlight callouts and font-scale-safe labels.
- Walks through the keyboard overview, Flag layout switcher, Bikram Sambat (BS) calendar & date converter, Wakyansa pre-formatted snippets, long-press Enter (`Shift+Enter`), Nepali themes, offline Nepali/Romanized/English emoji search, offline Preeti <-> Unicode converter, and Devanagari `▸|◂` ZWJ / `◂|▸` ZWNJ joiner key.
- Respects reduced motion (`ANIMATOR_DURATION_SCALE == 0`), loads theme assets lazily, exits cleanly on Back from step 1, and ships bilingual English/Nepali copy with unit tests (`AksharTourStepsTest`).
- **Welcome Setup Screen (`SetupScreen`, `AksharHero`):** Added a measured Welcome hero with the Akshar mark, tagline, and theme-aware keyboard illustration so onboarding setup steps stay visible and never get squeezed (`WelcomeSetupLayoutTest`).
- **Grouped Settings Home (`HomeScreen`, `HomeSections`):** Redesigned Settings Home with an activation status chip, live preview card featuring a **"Take the tour"** entry point, and grouped Material 3 section cards preserving surface styling behind preference rows (`HomeSectionsTest`).
- **Built-in Nepali Theme Collection (`app/src/main/assets/ime/theme/org.projectakshar.themes/`, `tools/themes/generate_theme_art.py`, `ThemePreviewCard`):**
- Added **Akshar Everest (Day)**, **Akshar Chandra-Surya (Night)**, **Akshar Jhanda (Night)** (two stacked pennants with blue border), **Akshar Rastriya (Day)**, **Akshar Dhaka Topi (Day)** (horizontal multicolour weave bands), and **Akshar Daura (Day)**.
- Generated deterministic original PNG artwork (`tools/themes/test_theme_art.py` wired into `.github/workflows/android.yml`) with WCAG AA (>= 4.5:1) key-label contrast and complete stylesheet fallbacks.
- **Original Offline Nepali Sticker Packs (`NepaliStickerPacks`, `NepaliStickerRenderer`, `NepaliUtilitiesPanel`):** Added 18 original Apache-2.0 Nepali stickers across four categories (Greetings, Festivals, Everyday, Tea & Food) and a 100% offline 512px Devanagari text-to-sticker generator rendered locally with Android `Canvas` + HarfBuzz `StaticLayout`, delivered via `InputConnectionCompat.commitContent` and the existing `FileProvider` (`stickers/` cache path).
- *…and 6 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

### [0.7.0-alpha.1] - 2026-12-20

- Updated `projectApplicationId=org.projectakshar.keyboard`, `projectVersionCode=7`, and `projectVersionName=0.7.0-alpha.1` in `gradle.properties` (keeping internal `namespace = "dev.patrickgold.florisboard"` in `app/build.gradle.kts` unchanged), and updated `.github/workflows/release.yml`, SBOM scripts/tests, Wiki generator/tests, website, and active documentation to use `org.projectakshar.keyboard` consistently.
- Restricted `.github/workflows/play-aab.yml` strictly to the **Strict Offline Edition (`edition=offline`)** matching Google Play Console policy, asserting `package="org.projectakshar.keyboard"`, zero `android.permission.INTERNET`, and zero `android.permission.RECORD_AUDIO` on the merged `offlineRelease` manifest.
- Added transient Maven Central HTTP 429 retry resilience to signed release APK builds in `.github/workflows/release.yml` (superseding the unpublished `v0.6.0-alpha.1` tag attempt).

*Full history: [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md)*
<!-- AKSHAR:GENERATED:END id="changelog-recent" -->

---

## Related Wiki Pages & Source Links

- **Wiki:** [Releases](Releases) · [Development Progress](Development-Progress) · [Roadmap](Roadmap)
- **Repository:** [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) · [Release Notes (`v0.4.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.4.0-alpha.1.md) · [Release Notes (`v0.3.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.3.0-alpha.1.md) · [Release Notes (`v0.2.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.2.0-alpha.1.md) · [Release Notes (`v0.1.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.1.0-alpha.1.md)

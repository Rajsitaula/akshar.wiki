# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **Opt-in rule enhancements (`TransliterationEnhancementConfig`, `NikitInspiredEnhancements`, `DirectNepaliAliasesData`):** Model-free ideas adapted from [NikitHamal/transliteration](https://github.com/NikitHamal/transliteration) (MIT, commit `a555f6d3`): elongation normalization, direct Nepali alias table, strict-aspiration penalty, curated-stem inflection (`rajnitile` → `राजनीतिले`). Disabled by default: `RomanizedNepaliTransliterator()` and `RomanizedNepaliTransliterator(lexicon, englishEngine)` produce byte-identical output to `v0.7.0` on seed (120), v2 (270) and Nepalipi (4,092) words.
- **Binary compatibility:** Added an explicit `RomanizedNepaliTransliterator(lexicon, englishEngine)` secondary constructor so existing JVM bytecode and Swift/ObjC callers keep their signature after the new `enhancementConfig` parameter.
- **Opt-in sentence grammar post-processor (`NepaliGrammarPostProcessor`):** Lexicon-attested subject–verb agreement and danda handling; not wired into the keyboard.
- **Benchmarks:** Added `benchmarks/tools/compare_nikit_akshar.py` (stdlib, 19 unit tests), `benchmarks/tools/jvm/AksharHybridRunner.java`, and [`benchmarks/reports/nikit-vs-akshar.md`](https://github.com/Rajsitaula/akshar/blob/main/benchmarks/reports/nikit-vs-akshar.md). Host ARM64 measurements only; Android device metrics are `NOT_MEASURED`. Corrected an earlier sentence-driver danda bug (Akshar Nepalipi sentence WER 18.11%, not 20.39%).
- **Docs:** [`docs/research/NIKIT_TRANSLITERATION_FEASIBILITY.md`](https://github.com/Rajsitaula/akshar/blob/main/docs/research/NIKIT_TRANSLITERATION_FEASIBILITY.md) and [ADR-0005](https://github.com/Rajsitaula/akshar/blob/main/docs/adr/0005-nikit-transliteration-integration.md) (Proposed). No neural weights are committed or shipped.
- **Licensing:** Added the NikitHamal/transliteration MIT notice to `NOTICE`, `app/src/main/assets/license/notice.txt` and `THIRD_PARTY_NOTICES.md`.
- **Theme-Aware 9-Step Interactive Tour (`AksharGuideScreen`, `AksharTour`, `GuideSpotlight`, `AksharKeyboardIllustration`, `ThemePreviewCard`):**
- Replaced the static guide list with a 9-step graphical tour drawn on an interactive keyboard illustration rendered in the user's active theme with spotlight callouts and font-scale-safe labels.
- Walks through the keyboard overview, Flag layout switcher, Bikram Sambat (BS) calendar & date converter, Wakyansa pre-formatted snippets, long-press Enter (`Shift+Enter`), Nepali themes, offline Nepali/Romanized/English emoji search, offline Preeti <-> Unicode converter, and Devanagari `▸|◂` ZWJ / `◂|▸` ZWNJ joiner key.
- Respects reduced motion (`ANIMATOR_DURATION_SCALE == 0`), loads theme assets lazily, exits cleanly on Back from step 1, and ships bilingual English/Nepali copy with unit tests (`AksharTourStepsTest`).
- *…and 12 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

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

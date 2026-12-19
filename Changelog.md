# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **Interactive Post-Setup Quick Guide (`AksharGuideScreen`, `SetupScreen`, `HomeScreen`, `Routes`):**
- Automatically displays a guided keyboard tour with a live **"Try out your setup"** preview box right after completing setup (and re-openable anytime from **Settings Home -> Quick Guide & Shortcuts**).
- Covers Flag layout switching & long-press Spacebar keyboard switching, long-press Enter (`Shift+Enter`), Devanagari `▸|◂` ZWJ / `◂|▸` ZWNJ key, Bikram Sambat (BS) date & offline converter, pre-formatted snippets/Preeti/Stylish utilities, offline Nepali/Romanized/English emoji search, and Smartbar toolbar tools, localized in both English and Nepali (`AksharGuideTopicsTest`).
- **Whisper-Subtle Spacebar Watermark & Distinct Preeti Badge (`SpaceBarMode`, `AksharSubtypeDisplay`, `TextKeyboardLayout`, `AppPrefs`):**
- Replaced verbose layout strings on the Spacebar with a barely-visible (`alpha = 0.28f`) **`अक्षर`** watermark on Nepali layouts and uppercase **`AKSHAR`** on English/Latin layouts as the new default `SpaceBarMode.BRAND_WATERMARK` (with `No label`, `Current language`, and `␣` still selectable in **Settings -> Keyboard**).
- Gave Preeti Half-Shift its own distinct Smartbar flag badge **`🇳🇵प`** so all 6 Akshar layouts are distinguishable from the flag button alone (`AksharSubtypeDisplayTest`).
- **Fixed Long-Press Enter Double-Firing (`Shift+Enter` + Regular `Enter`) (`InputEventDispatcher`, `TextKeyboardLayout`):**
- Fixed a race condition where `PressedKeyInfo.blockUp` was set asynchronously on `Dispatchers.Default` (without `@Volatile`) after `withContext(Dispatchers.Main) { onLongPress() }`, allowing finger release right after the long-press haptic buzz to cancel the job before `blockUp` was set and fire regular `Enter` after `Shift+Enter`.
- Marked `PressedKeyInfo.blockUp` `@Volatile`, set it synchronously inside `Dispatchers.Main` (and before dispatching `SHIFT_ENTER`), guarded `onTouchMoveInternal` against canceling and re-pressing Enter on slight thumb drift after long-press completes, and ensured `onTouchUpInternal` cancels blocked long-press keys even when `computedData` recomputes (`AksharEnterLongPressTest`).

### [0.5.0-alpha.1] - 2026-12-19

- **Dedicated ZWJ / ZWNJ Button Left of Enter (`charactersMod/nepali_{bakaman,alphabet}.json`, `KeyCode`, `ComputingEvaluator`, `TextKey`, `TextKeyboardLayout`):**
- Added a dedicated joiner/disjoiner key immediately to the left of Enter on all 4 direct Devanagari layouts (`nepali_bakaman`, `nepali_bakaman_preeti`, `nepali_unicode_phonetic`, `nepali_alphabet`), strictly excluded from English QWERTY (`qwerty`) and Nepali - Romanized (`nepali_romanized`).
- Tap inserts **ZWJ (`U+200D`, `▸|◂`)** for Nepali eyelash-ra (`गर्‍यो`) and half-forms; long-press or Shift inserts **ZWNJ (`U+200C`, `◂|▸`)** for explicit halanta (`क्‌ष`), with persistent corner hints, custom `U+200C` label rendering (preserving Persian `half_space`), and bilingual English/Nepali TalkBack descriptions (`AksharMultiLayoutHeightConsistencyTest`).
- **Long-Press Enter = `Shift+Enter` (`EditorInstance`, `KeyboardManager`, `TextKeyboardLayout`, `PopupUiController`):**
- Normal tap on Enter keeps its standard action unchanged; long-pressing Enter (and physical hardware `Shift+Enter`) finishes composing text and dispatches `KEYCODE_ENTER` with Shift modifier (`KeyCode.SHIFT_ENTER`) for word-processor soft line breaks and chat newlines without sending (`AksharEnterLongPressTest`).
- **Deterministic CycloneDX 1.5 SBOM Pipeline (`tools/sbom/`, `app/build.gradle.kts`, `.github/workflows/{android,release}.yml`):**
- Added configuration-cache-safe AGP 9 / Gradle 9 `:app:exportSbomGraph<Variant>` tasks exporting exact resolved runtime Maven dependencies, SHA-256 digests, internal modules, and dependency edges separately for `offline` and `full` variants.
- Added pure-stdlib `tools/sbom/generate_sbom.py` producing byte-for-byte reproducible CycloneDX 1.5 JSON SBOMs for **Strict Offline Android**, **Full Android**, **Rust Cargo (`Cargo.lock`)**, and **Website npm (`package-lock.json`)**, wired into both `android.yml` CI and `release.yml` (attached alongside APKs and covered by `SHA256SUMS.txt`).
- Added `docs/ASSET_PROVENANCE.json` accounting for 100% of `app/src/main/assets/` (confirming zero bundled fonts, zero bundled stickers, zero `han.sqlite3`) and `tools/sbom/validate_compliance.py` + `tools/sbom/test_sbom.py` validating CycloneDX 1.5 schemas, Offline/Full manifest guarantees, AboutLibraries configs, notice sync, and shipped APK packaging.
- **In-App Licensing & Notice Completeness (`app/`):**
- *…and 13 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

*Full history: [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md)*
<!-- AKSHAR:GENERATED:END id="changelog-recent" -->

---

## Related Wiki Pages & Source Links

- **Wiki:** [Releases](Releases) · [Development Progress](Development-Progress) · [Roadmap](Roadmap)
- **Repository:** [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) · [Release Notes (`v0.4.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.4.0-alpha.1.md) · [Release Notes (`v0.3.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.3.0-alpha.1.md) · [Release Notes (`v0.2.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.2.0-alpha.1.md) · [Release Notes (`v0.1.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.1.0-alpha.1.md)

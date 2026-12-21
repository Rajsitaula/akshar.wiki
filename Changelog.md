# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **Larger, Comfortable Emoji Grid (`EmojiGridSizing`, `EmojiPaletteView`):** Replaced the upstream `GridCells.Adaptive(42.dp)` grid (9-10 small emojis per row) with a width-aware fixed-column policy: about **7 emojis per row on 360-392dp phones and 8 per row on 400-412dp phones**, square cells of at least 48dp, and glyphs scaled to the cell (24-34dp, converted so large system font scales never overflow the cell). Narrow split-screen widths keep at least 5 columns; landscape and tablet widths scale up to 16 columns.
- **Stickers Moved into the Emoji / Media Panel (`MediaPanelTab`, `MediaInputLayout`, `NepaliStickersPanel`):** The Emoji panel bottom row now has top-level **Emoji** and **Stickers** tabs, so curated Nepali sticker packs and quick offline text-to-sticker creation are one tap away after opening Emoji. The duplicate Stickers tab was removed from the Calendar / Nepali Utilities panel, which keeps मिति / Date, वाक्यांश, `१२३ ↔ 123`, `Preeti ↔ यूनिकोड`, Style and Translate. The Emoji tour step now points to the Stickers tab.
- **Shared Offline Sticker Sender (`NepaliStickerSender`, `EditorInstance.acceptsImageStickers`):** Checks host app PNG support before rendering, renders on `Dispatchers.IO` instead of the UI thread, commits via `commitContent`, and shows clear feedback when the app does not accept image stickers, rendering fails, or the field is private.
- **One-Tap Selection Actions in the Smartbar (`SelectionActionsBar`, `SelectionActionsPolicy`, `SelectionTransforms`, `EditorInstance.replaceSelectedText`):** Selecting text in a normal field swaps the Smartbar for a compact bar with **Sticker** (tap a style swatch to send the selection as a sticker), **Style** (stylish English previews), **Translate** (offline `AksharTranslationEngine`, Auto / नेपाली → EN / EN → नेपाली) and **Convert** (offline Preeti ↔ Unicode with automatic direction detection and a toggle). Tapping a preview replaces the selected text in place; the `×` button collapses back to the normal Smartbar until the selection changes.
- **Privacy & Offline Safety:** Selection actions never appear in raw, password / PIN, number / phone / date, Incognito, or `IME_FLAG_NO_PERSONALIZED_LEARNING` editors; privacy gates are checked before the selection is read. All transforms run 100% offline off the main thread with zero network calls, and text is only rewritten after an explicit tap and only if the selection is unchanged since the preview.
- **Tests:** Added `EmojiGridSizingTest`, `SelectionActionsTest`, and `MediaPanelResourcesTest` (bilingual strings, no em dashes, Stickers relocation guard).
- **One-Step-Per-Screen Onboarding Wizard (`SetupScreen`, `SetupWizard`, `AppPrefs`):**
- Replaced the compressed single-page setup accordion with a spacious one-option-per-screen wizard featuring a progress indicator, Back/Continue navigation, and automatic advance when returning from Android System Settings or the input-method picker.
- Added an initial **Choose App Language** first screen (`English` / `नेपाली`) that switches the app UI live on tap and persists `internal.hasChosenAppLanguage` across Activity recreation, followed by dedicated full-screen steps for Enable Akshar, Select Akshar, optional Android 13+ Crash Report Notifications (with a Skip option), full-size Keyboard Layout selection, and Finish Up.
- **Top-Right English / Nepali App Language Toggle (`AppLanguageToggle`, `HomeScreen`, `Resources`):**
- *…and 13 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

### [0.7.1-alpha.1] - 2026-12-21

- **Native library size optimization & zero-weight experimental Rust JNI runtime (`lib/native/src/main/rust/{Cargo.toml,CMakeLists.txt,exports.map,src/neural_fallback.rs,src/lib.rs}`, `AksharNeuralBridge`):** Added `[profile.release]` (`opt-level="z"`, LTO, `codegen-units=1`, `panic="abort"`, `strip="symbols"`), symbol export map, and `--gc-sections`/`--strip-all` shrinking ARM64 `libfl_native.so` from 1,454 KB down to 399 KB raw (180 KB compressed) while adding an experimental, zero-dependency INT8/INT4 NEON transformer runtime with cooperative atomic cancellation and zero bundled weights.
- **Optimized Architecture A & typing modes (`TransliterationEnhancementConfig`, `TransliterationMode`, `NikitInspiredEnhancements`, `DirectNepaliAliasesData`):** Optimized hot paths bringing `0.1.0-seed` `romanized_words.latency.p95_ms` to **3.86 ms** (passing the ≤ 5.0 ms CI gate; Nepalipi 4,092 p95 **3.69 ms**, zero accuracy loss), added explicit `BILINGUAL_MIXED` vs `NEPALI_ONLY` modes, and kept `TransliterationEnhancementConfig.DISABLED` as the default (byte-identical to `v0.7.0`).
- **Experimental Architecture D async hybrid pipeline (`HybridNeuralTransliterator`, `AksharExperimentalNeuralFallback`):** Added KMP `NeuralFallbackEngine`, `ConfidenceGatePolicy`, `HybridTransliterationCoordinator` (bounded LRU cache, lazy init, cooperative cancellation, idle `releaseMemory()`), and opt-in Android `AsyncHybridSuggestionController` (disabled by default; zero main-thread inference).
- **Conservative non-destructive grammar API (`NepaliGrammarPostProcessor`):** Added `suggestConservativeCorrections` returning optional suggestions without ever mutating previously committed user text; not wired into the keyboard.
- **Independent held-out benchmark & Android Studio profiling suite:** Added zero-overlap [`benchmarks/datasets/v3_heldout/`](https://github.com/Rajsitaula/akshar/blob/main/benchmarks/datasets/v3_heldout/MANIFEST.json) (178 words + 35 sentences), `AksharTransliterationProfilingTest`, `benchmarks/tools/android_profile.sh`, [`docs/research/ANDROID_STUDIO_PROFILING_GUIDE.md`](https://github.com/Rajsitaula/akshar/blob/main/docs/research/ANDROID_STUDIO_PROFILING_GUIDE.md), `benchmarks/tools/compare_nikit_akshar.py`, and [`benchmarks/reports/nikit-vs-akshar.md`](https://github.com/Rajsitaula/akshar/blob/main/benchmarks/reports/nikit-vs-akshar.md).
- **Docs & ADR-0005:** Updated [ADR-0005](https://github.com/Rajsitaula/akshar/blob/main/docs/adr/0005-nikit-transliteration-integration.md) for revised owner priorities (Accuracy > Responsiveness > Privacy/Offline > CPU/RAM/Battery > Maintainability > APK size) and added [`docs/research/AKSHAR_OWNED_MODEL_TRAINING_PLAN.md`](https://github.com/Rajsitaula/akshar/blob/main/docs/research/AKSHAR_OWNED_MODEL_TRAINING_PLAN.md). No neural weights are committed or shipped.
- **Licensing:** Added the NikitHamal/transliteration MIT notice to `NOTICE`, `app/src/main/assets/license/notice.txt` and `THIRD_PARTY_NOTICES.md`.
- **Theme-Aware 9-Step Interactive Tour (`AksharGuideScreen`, `AksharTour`, `GuideSpotlight`, `AksharKeyboardIllustration`, `ThemePreviewCard`):**
- Replaced the static guide list with a 9-step graphical tour drawn on an interactive keyboard illustration rendered in the user's active theme with spotlight callouts and font-scale-safe labels.
- Walks through the keyboard overview, Flag layout switcher, Bikram Sambat (BS) calendar & date converter, Wakyansa pre-formatted snippets, long-press Enter (`Shift+Enter`), Nepali themes, offline Nepali/Romanized/English emoji search, offline Preeti <-> Unicode converter, and Devanagari `▸|◂` ZWJ / `◂|▸` ZWNJ joiner key.
- *…and 13 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

*Full history: [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md)*
<!-- AKSHAR:GENERATED:END id="changelog-recent" -->

---

## Related Wiki Pages & Source Links

- **Wiki:** [Releases](Releases) · [Development Progress](Development-Progress) · [Roadmap](Roadmap)
- **Repository:** [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) · [Release Notes (`v0.4.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.4.0-alpha.1.md) · [Release Notes (`v0.3.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.3.0-alpha.1.md) · [Release Notes (`v0.2.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.2.0-alpha.1.md) · [Release Notes (`v0.1.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.1.0-alpha.1.md)

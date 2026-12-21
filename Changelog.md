# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **One-Step-Per-Screen Onboarding Wizard (`SetupScreen`, `SetupWizard`, `AppPrefs`):**
- Replaced the compressed single-page setup accordion with a spacious one-option-per-screen wizard featuring a progress indicator, Back/Continue navigation, and automatic advance when returning from Android System Settings or the input-method picker.
- Added an initial **Choose App Language** first screen (`English` / `नेपाली`) that switches the app UI live on tap and persists `internal.hasChosenAppLanguage` across Activity recreation, followed by dedicated full-screen steps for Enable Akshar, Select Akshar, optional Android 13+ Crash Report Notifications (with a Skip option), full-size Keyboard Layout selection, and Finish Up.
- **Top-Right English / Nepali App Language Toggle (`AppLanguageToggle`, `HomeScreen`, `Resources`):**
- Added a one-tap **EN | ने** language toggle pill to the top-right app bar of Settings Home (and onboarding steps 2+) to switch the app interface live between English and Nepali without restarting, and fixed `ProvideLocalizedResources` so `{app_name}` updates immediately with the selected app language (`Akshar` / `अक्षर`).
- **Enabled Swipe Typing by Default (`AppPrefs`, `FlorisApplication`):** Set `prefs.glide.enabled` default to `true` with a one-time upgrade migration (`glide__has_migrated_enabled_default`) so both fresh installs and upgraders get offline gesture typing immediately on **English QWERTY** (`qwerty`) and **Romanized Nepali** (`nepali_romanized`), while continuing to suppress swipe detection on Traditional Bakaman, Preeti, Unicode Phonetic, and Direct Alphabet to prevent accidental misfires (toggleable anytime in **Settings -> Gestures**).
- **Transliteration-Aided Nepali & Contextual English Swipe Engine (`AksharSwipeTypingPolicy`, `StatisticalGlideTypingClassifier`, `GlideTypingManager`, `AksharBinaryLexicon`, `NepaliCoreLexicon`, `EnglishWordEngine`):**
- Fixed `TextKeyboardLayout` passing unlaid-out `0x0` key bounds to the glide classifier on first render, moved classifier & pruner builds off the UI thread (`Dispatchers.Default`), fixed startup empty-vocabulary caching races, and replaced underflowing Float scoring with numerically stable Double log-space scoring + NaN-safe resampling.
- Populated offline swipe vocabularies from the full 58,000-word SCOWL English lexicon (`EnglishWordEngine.topWords`), the full 136,940-word `AKD1` Nepali binary lexicon (`AksharBinaryLexicon.topEntries`), Architecture A curated Nepali chat aliases (`RomanizedNepaliTransliterator.curatedRomanizedAliases` / `directAliasCandidates`), informal variants (`chh->x`, `bh->v`), bilingual code-switch words, and `UserLexiconOverlay` personal words/shortcuts (`RomanizedNepaliTransliterator.romanizeDevanagari`).
- Added multi-hypothesis transliteration fusion with bigram/trigram Nepali context and key-path OOV fallback on `nepali_romanized`, plus contextual English bigram reranking on `qwerty`.
- *…and 7 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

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

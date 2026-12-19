# Changelog

All notable changes to **Akshar (अक्षर)** are tracked canonically in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## Recent Changes

<!-- AKSHAR:GENERATED:START id="changelog-recent" -->
### [Unreleased]

- **Akshar Engine (`:core:nepali-linguistics`, refs #12, #13, #14):**
- Added dual-path `x -> छ` Nepali chat vs Sanskrit `क्ष` phonetic lookup and context-sensitive `PhoneticSyllableLattice` (including `ae`/`ao`/`ia`/`iu`/`ui`/`eo`/`oe` digraphs and Nepali nasalized vowel endings).
- Implemented `NepaliMorphologyEngine` for single/chained nominal vibhakti (`-ko`, `-le`, `-lai`, `-ma`, `-bata`, `-sanga`, `-haru`, `-harulai`, etc.) and productive verb inflections, wired into both `RomanizedNepaliTransliterator` and `NepaliAutocorrectEngine.isValidWord()` to protect valid inflected words from false autocorrection.
- Added `LexiconTrigrams` (171 trigrams), expanded `LexiconBigrams` (239 bigrams), 2-word trigram context support across transliteration/prediction/autocorrection, and private-session-safe local user bigram learning (`UserLexiconOverlay.recordCommittedBigram`).
- Improved `NepaliAutocorrectEngine` typo recall with lower Devanagari virama (`0.45`) and nasal (`0.55`) edit costs plus single-step visual/phonetic conjunct rewrites (`ध↔द्य`, `द↔द्व`, `त↔त्त`, `क↔क्क`, `छ↔क्ष`, `ग्य↔ज्ञ`) while preserving `0.00%` False Autocorrection Rate.
- **Akshar Benchmark (`:core:nepali-linguistics:runBenchmark`, `benchmarks/`, refs #26):**
- Implemented JVM benchmark CLI executing `:core:nepali-linguistics` directly against `benchmarks/datasets/` with real 50k Nepali + 58k English dictionaries, cold-start/latency/heap metrics, Top-5 accuracy, and automated CI summary reporting.
- **Android Keyboard UX & Expressive Features (`app/`, refs #16, #17, #19, #20, #21):**
- Polished candidate strip visual hierarchy, narrow-screen clipping protection, interactive Smartbar 1-tap Undo chip, and bilingual TalkBack accessibility labels.
- Enabled English + Romanized Nepali swipe/gesture typing routing (`AksharSwipeTypingPolicy`) with automatic swipe suppression on Traditional Bakaman, Preeti Half-Shift, and Direct Alphabet layouts.
- *…and 26 additional entries in [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md).*

### [0.1.0-alpha.1] - 2026-12-19

- Created shared Kotlin Multiplatform linguistic core `:core:nepali-linguistics` (JVM 11 + iOS target definitions) with 50 automated unit tests covering `DevanagariScript`, `DevanagariUnicodeComposer`, `DevanagariDeletionEngine`, `BakamanKeyMapper`, provisional starter `NepaliCoreLexicon` (~1,580 words + 110 bigrams), `RomanizedNepaliTransliterator`, and `NepaliWordPredictor`.
- Added Traditional Nepali Bakaman (`nepali_bakaman` + `nepali_bakaman_preeti`), Romanized Nepali (`nepali_romanized`), Direct Nepali Alphabet (`nepali_alphabet`), Nepali numeral/symbol layouts, Nepalese Rupee currency set, first-launch `AksharDefaultSubtypes`, 4 original Akshar Snygg v2 themes, and complete Nepali companion app localization (`values-ne/strings.xml`, 1,015 entries).
- Configured `offline` and `full` Gradle product flavors (`org.akshar.keyboard` / `.debug`), automated GitHub Release workflow (`.github/workflows/release.yml`), and independent `AI_POLICY.md`.
- Removed inherited `app/src/main/assets/ime/languagepack/org.florisboard.hanshapebasedbasicpack/` (7.43 MB `han.sqlite3` with conflicting GPL/Apache provenance) and `HanShapeBasedLanguageProvider`.
- Initialized the **Akshar (अक्षर)** repository derived from [FlorisBoard](https://github.com/florisboard/florisboard) commit `2a44855c7fcce943a2d3b2092fe45808037ad258` (2026-07-01, post-`v0.6.0-alpha02`) with full upstream Git history preserved and `upstream` remote configured.
- Established Akshar identity, adaptive icon, coexistence ID, `ui://akshar/` deep links, public docs, technical specifications, ADRs `0001`–`0004`, GitHub Actions CI, and structured issue/PR templates.

*Full history: [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md)*
<!-- AKSHAR:GENERATED:END id="changelog-recent" -->

---

## Related Wiki Pages & Source Links

- **Wiki:** [Releases](Releases) · [Development Progress](Development-Progress) · [Roadmap](Roadmap)
- **Repository:** [`CHANGELOG.md`](https://github.com/Rajsitaula/akshar/blob/main/CHANGELOG.md) · [Release Notes (`v0.1.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.1.0-alpha.1.md) · [Release Notes (`v0.2.0-alpha.1`)](https://github.com/Rajsitaula/akshar/blob/main/.github/release-notes/v0.2.0-alpha.1.md)

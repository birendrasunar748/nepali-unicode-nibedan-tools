# Nepali Unicode & Nibedan Tools

Zero-dependency, 100% client-side browser utilities for Nepali Devanagari computing—covering legacy Kantipur/Preeti font to Unicode conversion, Romanized Nepali transliteration, and structured Nepali Nibedan (निवेदन) formal application generation with PDF export.

## Live Tools

- **Nepali Nibedan Format Generator & PDF Maker:** [https://www.birendrasunar.com.np/p/nibedan-format-in-nepali.html](https://www.birendrasunar.com.np/p/nibedan-format-in-nepali.html)
- **Kantipur / Preeti to Nepali Unicode Converter:** [https://www.birendrasunar.com.np/p/kantipur-to-unicode-converter.html](https://www.birendrasunar.com.np/p/kantipur-to-unicode-converter.html)
- **More Utilities:** [https://www.birendrasunar.com.np/](https://www.birendrasunar.com.np/)

## Architecture Overview

All text processing, font mapping, transliteration, and document rendering run entirely inside the user's browser with zero server uploads or backend dependencies.

### 1. Legacy Font (Kantipur / Preeti) to Devanagari Unicode Pipeline

Legacy Nepali TTF fonts (`Preeti`, `Kantipur`, `Fontasy Himali`, etc.) map ASCII codepoints to visual Devanagari glyphs rather than semantic Unicode characters. Converting legacy text to standard UTF-8 Devanagari (`U+0900–U+097F`) requires deterministic multi-pass normalization:

1. **Pre-normalization & Character Map Lookup:** Maps ASCII glyphs and shifted keystrokes to base Devanagari consonants, independent vowels, numerals (`०–९`), and punctuation (`।`).
2. **Ikar (`ि`) Visual-to-Logical Reordering:** In legacy fonts, the short *i* matra (`l` in Preeti/Kantipur) is typed visually *before* the consonant or conjunct cluster, whereas Unicode places `U+093F` (`ि`) *after* the consonant/conjunct. The parser scans forward across halant (`्`) conjuncts to relocate `ि` to its logical post-consonant position.
3. **Reph (`र्` / `{`) & Ligature Resolution:** Relocates visual superscript *reph* markers to the start of the consonant cluster and resolves stacked half-forms, *anusvara* (`ं`), *chandrabindu* (`ँ`), and *ukar*/*ekar* combinations.
4. **Post-pass Cleanup:** Normalizes consecutive vowel signs and whitespace while preserving line breaks and formatting.

### 2. Romanized Nepali Input Architecture

- **Phonetic Syllable Parsing:** Matches multi-character consonant aspirates and clusters (`ksh`, `gy`, `chh`, `sh`, `th`, `dh`, `bh`, `ng`) greedily before single-character consonants (`k`, `g`, `t`, `d`, `n`, `p`, `m`).
- **Inherent Schwa & Halant Handling:** Automatically attaches vowel matras (`aa`/`a`, `i`/`ee`, `u`/`oo`, `e`, `ai`, `o`, `au`) or explicit halant (`्`) for conjuncts without external IME dependencies.

### 3. Nibedan (निवेदन) Template & PDF Generation

- **Structured Formal Templates:** Provides ready-to-use Nepali application formats (leave applications, ward/municipality requests, school/college applications, bank/office letters) with standard salutation (`श्रीमान् ... ज्यू`), subject (`विषय:`), body, and sign-off (`निवेदक`) sections.
- **Client-Side Layout & Print/PDF Output:** Formats Devanagari Unicode typography cleanly for A4 print and browser PDF export without transmitting personal details over the network.

## Privacy & Offline Capability

- **Zero Server Storage:** All typed content and generated documents remain strictly in browser memory.
- **Lightweight Vanilla JS:** Fast initial load and instant keystroke-level conversion.

## License

This repository is licensed under the [MIT License](./LICENSE).

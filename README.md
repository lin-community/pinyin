# pinyin

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin Hanzi-to-Pinyin engine (`v0.1.1`, `Lin >= 0.22.0-rc.1`) with **3,774** GB2312 Level-1 + common Hanzi Mandarin readings packed in `.rodata` (`4,734 B` ASCII syllable blob, `O(log n)` binary search), **224** curated polyphone phrases with longest-match Trie disambiguation, 5 output styles, and `PinyinMatcher` prefix/acronym search.

## Features

- **Zero External Dependencies**: Pure Lin with zero heap allocation in table data; compiles cleanly on `native`, `x86_64-linux`, `wasm32-wasi`, `js-none`, and `--bare` (`src/table_data.lin`).
- **Polyphone Phrase Disambiguation**: Longest-match `PhraseTrie` (`224` built-in phrases) handles cases such as 重庆/重要, 银行/行走, 音乐/快乐, 成长/长度, 朝阳/朝向, 厦门/大厦, 便宜/方便, 调解/调查, 处理/到处, and more.
- **5 Output Styles (`PinyinStyle`)**:
  - `ToneMarks`: `nǐ hǎo shì jiè`
  - `ToneNumbers`: `ni3 hao3 shi4 jie4`
  - `Plain`: `ni hao shi jie`
  - `FirstLetter`: `nhsj`
  - `Initials`: `n h sh j`
- **Search Index (`PinyinMatcher`)**: Supports exact, acronym (`"cqyh"`), prefix (`"xiam"`), and Hanzi substring search with result limiting.
- **Helpers**: `ToAcronym`, `ToSlug`, `FormatSyllable`, `LookupCodepoint`, `LookupNumberedByCodepoint`, `ConvertWithTrie`, and `DecodeUtf8Codepoint`.

## Installation

Add `pinyin` to your `lin.toml` (requires `lin = ">=0.22.0"`):

```toml
[dependencies]
"lin-community/pinyin" = ">=0.1.0"
```

## Quick Start

```lin
import pinyin

let toned = pinyin.ConvertString("你好世界", .ToneMarks, " ")
// "nǐ hǎo shì jiè"

let city = pinyin.ConvertString("重庆", .Plain, " ")
// "chong qing"

let slug = pinyin.ToSlug("你好世界")
// "ni-hao-shi-jie"

let acronym = pinyin.ToAcronym("中国")
// "zg"

var matcher = pinyin.PinyinMatcher.New()
matcher.Add(1, "重庆银行")
matcher.Add(2, "厦门航空")
let hits = matcher.Search("cqyh", 5)
```

## Benchmarks

Verified on `Lin 0.22.0-dev` snapshot (native, commit `7543333`):

| Benchmark | Time | Memory / Allocs |
| --- | --- | --- |
| `BenchPinyinConvertPhrase` | `16.5 us` | `4.1 KB`, `103 allocs` |
| `BenchPinyinMatcherAcronym` | `955.4 ns` | `289 B`, `5 allocs` |

## Cross-Target Support & Scope

- Checked with zero warnings on `native --include-tests`, `x86_64-linux`, `wasm32-wasi`, `js-none`, and `--bare src/table_data.lin`.
- Covers 3,774 GB2312 Level-1 + common Hanzi Mandarin readings and 224 curated polyphone phrases; rare CJK Extension characters outside the built-in table are left unmapped by lookup (preserved when `keepNonHanzi` is `true` in `ConvertWithTrie`).

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin check --target x86_64-linux --deny-warnings .
lin check --target wasm32-wasi --deny-warnings .
lin check --target js-none --deny-warnings .
lin test --no-cache .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).

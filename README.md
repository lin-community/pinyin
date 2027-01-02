# pinyin

English | [简体中文](README.zh-CN.md)

Zero-dependency pure-Lin Hanzi-to-Pinyin engine (`v0.1.4`, `Lin >= 0.22.0`) with **3,774** GB2312 Level-1 + common Hanzi Mandarin readings packed in `.rodata` (static zero-copy `ToneNumbers` / `ToneMarks` / `Plain` syllable blobs + `O(1)` FNV-1a `.rodata` lookup table), **224** curated polyphone phrases with longest-match compact Trie disambiguation, 5 output styles, and `PinyinMatcher` prefix/acronym search.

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

Verified on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`, `lin bench --opt speed --time 100ms --samples 3 .`, `0 unsafe`, `pure: true`):

| Benchmark | `v0.1.1` | `v0.1.4` | Speedup | Memory / Allocs |
| --- | --- | --- | --- | --- |
| `BenchPinyinConvertPhrase` | `15.8 us` (`4.1 KB`, `104 allocs`) | **`1.8 us`** | **8.78×** | **`495 B`, `2 allocs`** (`52×` fewer allocs) |
| `BenchPinyinMatcherAcronym` | `895.5 ns` (`288 B`, `5 allocs`) | **`304.0 ns`** | **2.95×** | **`144 B`, `2 allocs`** (`2.5×` fewer allocs) |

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
lin test --no-cache --opt speed .
lin test --no-cache --race .
```

## License

Apache-2.0 — see [LICENSE](LICENSE).

# pinyin

[English](README.md) | 简体中文

零依赖纯 Lin 汉字转拼音引擎（`v0.1.4`，`Lin >= 0.22.0`）：内置 **3,774** 个 GB2312 一级与常用汉字读音表（`.rodata` 静态零拷贝 `ToneNumbers` / `ToneMarks` / `Plain` 音节块 + `O(1)` FNV-1a 音节查表）、**224** 个多音字词组紧凑 Trie 最长匹配消歧、5 种输出风格以及 `PinyinMatcher` 拼音前缀/首字母搜索。

## 核心特性

- **零外部依赖**：纯 Lin 实现，静态读音表零堆分配；在 `native`、`x86_64-linux`、`wasm32-wasi`、`js-none` 及 `--bare`（`src/table_data.lin`）上均可零警告编译。
- **多音字词组消歧**：基于最长匹配 `PhraseTrie`（内置 `224` 个词组），正确处理重庆/重要、银行/行走、音乐/快乐、成长/长度、朝阳/朝向、厦门/大厦、便宜/方便、调解/调查、处理/到处等常见多音词。
- **5 种输出风格（`PinyinStyle`）**：
  - `ToneMarks`：`nǐ hǎo shì jiè`
  - `ToneNumbers`：`ni3 hao3 shi4 jie4`
  - `Plain`：`ni hao shi jie`
  - `FirstLetter`：`nhsj`
  - `Initials`：`n h sh j`
- **拼音搜索索引（`PinyinMatcher`）**：支持全拼/精确匹配、首字母缩写（`"cqyh"`）、前缀（`"xiam"`）以及汉字子串检索，并支持结果数量上限。
- **实用辅助函数**：`ToAcronym`、`ToSlug`、`FormatSyllable`、`LookupCodepoint`、`LookupNumberedByCodepoint`、`ConvertWithTrie` 与 `DecodeUtf8Codepoint`。

## 安装

在 `lin.toml` 中添加依赖（要求 `lin = ">=0.22.0"`）：

```toml
[dependencies]
"lin-community/pinyin" = ">=0.1.0"
```

## 快速上手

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

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`，`0 unsafe`，`pure: true`）上实测：

| 基准项 | `v0.1.1` | `v0.1.4` | 加速比 | 内存 / 分配次数 |
| --- | --- | --- | --- | --- |
| `BenchPinyinConvertPhrase` | `15.8 us`（`4.1 KB`，`104 allocs`） | **`1.8 us`** | **8.78×** | **`495 B`，`2 allocs`**（分配减少 `52×`） |
| `BenchPinyinMatcherAcronym` | `895.5 ns`（`288 B`，`5 allocs`） | **`304.0 ns`** | **2.95×** | **`144 B`，`2 allocs`**（分配减少 `2.5×`） |

## 跨目标支持与说明

- 已通过 `native --include-tests`、`x86_64-linux`、`wasm32-wasi`、`js-none` 及 `--bare src/table_data.lin` 零警告检查。
- 内置表覆盖 3,774 个 GB2312 一级与常用汉字及 224 个多音字词组；超出表范围的生僻扩展区汉字在查表时无读音映射（在 `ConvertWithTrie` 中设 `keepNonHanzi = true` 可原样保留）。

## 验证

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

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。

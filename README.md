# pinyin

Zero-dependency pure-Lin Hanzi-to-Pinyin engine with **3,774** GB2312 Level-1 + common Hanzi Mandarin readings packed in `.rodata` (`4,734 B` ASCII blob, `O(log n)` binary search), **224** curated polyphone phrases with longest-match Trie disambiguation, 5 output styles (`ToneMarks`, `ToneNumbers`, `Plain`, `FirstLetter`, `Initials`), and `PinyinMatcher` prefix/acronym search.

## Features

- Zero external dependencies (`native`, `x86_64-linux`, `wasm32-wasi`, `js-none`, `--bare`).
- Polyphone disambiguation: 重庆/重要, 银行/行走, 音乐/快乐, 成长/长度, 朝阳/朝向, 厦门/大厦, 便宜/方便, 调解/调查, 处理/到处, and 200+ more.
- Styles: `ToneMarks` (`nǐ hǎo`), `ToneNumbers` (`ni3 hao3`), `Plain` (`ni hao`), `FirstLetter` (`nh`), `Initials` (`n h`).
- `PinyinMatcher` supports exact, acronym (`"cqyh"`), prefix (`"xiam"`), and Hanzi substring search.

## License

Apache-2.0 — see [LICENSE](LICENSE).

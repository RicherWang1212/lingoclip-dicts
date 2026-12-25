# LingoClip dictionary packs

Dictionary packs that the LingoClip app downloads when a learner picks a language. One SQLite
file per learning language, compressed with raw deflate (`<code>-v<version>.sqlite.zlib`), listed
in `packs.json` with its size and SHA-256. The packs are attached to the `packs` release.

LingoClip 按学习语言下载的词典包。每种语言一个 SQLite 文件，`packs.json` 列出文件大小和 SHA-256。

The `en-<code>` packs (`en-ja`, `en-ko`, `en-es`, `en-fr`, `en-de`, `en-it`, `en-pt`) hold the meanings of
English words in that language.

`en-<语言代码>` 是英语单词的释义，用该语言写成。

## Sources and licence

- Wiktionary, extracted by [Wiktextract](https://github.com/tatuylonen/wiktextract) and published at
  [kaikki.org](https://kaikki.org/) (English and Chinese editions; for the `en-<code>` packs the English edition and that language's own). CC BY-SA 4.0 and GFDL.
- [wordfreq](https://github.com/rspeer/wordfreq) word frequencies. Data CC BY-SA 4.0.

The packs are adaptations of these sources and are released under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

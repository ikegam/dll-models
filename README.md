# DLL の表（パック済み）

[fcitx5-dll](https://github.com/ikegam/fcitx5-dll) 2.0.0 以降で使う、パック済みの表（DLLNGRMH v2）です。

`tables-2026.12.08.2` では語の頭の表 `heads.ngram` を足しました。SKK では人が語の頭を入れるので、カーソルの前から候補の頭へのつながりを、本文の語の頭だけで数えた表で見ます。fcitx5-dll の `8a3d1cd` 以降が使います。それより古い fcitx5-dll は、このファイルを読まずに今までどおり動きます。ほかの4つの表は `tables-2026.12.08` と同じです。

`tables-2026.12.08` では `base.ngram` を作り直しました。前の文字ごとに、後に来る文字が何種類あるかも持たせています（`dll-train --continuations`）。fcitx5-dll は、この数がある表では文脈の点数に Witten-Bell 法を使います。この数を読まない古い fcitx5-dll でも、これまでどおり使えます。ほかの3つの表は 2026.12.07 と同じです。

| ファイル | 中身 | 元データ | ライセンス |
|---|---|---|---|
| `base.ngram` | 文字3-gram | 日本語版Wikipedia本文 | CC BY-SA 4.0（`LICENSE`） |
| `heads.ngram` | 語の頭（直前の2文字と語の頭の2文字） | 日本語版Wikipedia本文（Vibrato＋IPADICで解析） | CC BY-SA 4.0（`LICENSE`） |
| `starts.bin` | 動詞・形容詞の始まり | 日本語版Wikipedia本文（Vibrato＋IPADICで解析） | CC BY-SA 4.0（`LICENSE`） |
| `links.bin` | 語・助詞・語の結びつき | 日本語版Wikipedia本文（Vibrato＋IPADICで解析） | CC BY-SA 4.0（`LICENSE`） |
| `words.bin` | 単語コスト | Mozc のオープンソース辞書（`src/data/dictionary_oss`、2026年12月5日時点） | Mozc 辞書の条件（`licenses/`） |

## 使い方

```sh
mkdir -p ~/.local/share/fcitx5/dll
cp base.ngram heads.ngram words.bin starts.bin links.bin ~/.local/share/fcitx5/dll/
fcitx5 -r -d
```

全ユーザー向けなら `/usr/share/fcitx5/dll/` に置きます。

## 出典

- **Wikipedia:** 日本語版ウィキペディアの執筆者たち。CirrusSearch ダンプ `jawiki-20251229-cirrussearch-content`（https://dumps.wikimedia.org/）の本文から数えました（`base.ngram` は先頭の約400MB、`heads.ngram`・`starts.bin`・`links.bin` は先頭の約2GB）。本文は CC BY-SA 4.0 で提供されています。`base.ngram`・`heads.ngram`・`starts.bin`・`links.bin` は、その本文から作った翻案物として CC BY-SA 4.0 で提供します。
- **Mozc:** Copyright 2010-2018, Google Inc.（BSD-3-Clause、`licenses/Mozc-LICENSE`）。辞書の語彙は IPAdic（Copyright 2000-2003 Nara Institute of Science and Technology、ICOT Free Software の条件を含む）と沖縄辞書（Public Domain）に由来します。条件と無保証の文は `licenses/Mozc-dictionary_oss-README.txt` にあります。`words.bin` は、その単語コストを `読み\t表記` ごとに量子化したものです。
- **SKK-JISYO.L:** 残す語を選ぶ（候補が2つ以上ある読みの語だけを残す）ためにだけ使いました。辞書の内容は表に入っていません。

## 作り方

fcitx5-dll の README の「ベースモデル」の手順で元の表を作り、次のようにパックしました。

```sh
dll-train --continuations -o 元の表/base.ngram jawiki.txt   # base.ngram（2026.12.08 から）
dll-starts -d ipadic-mecab-2_7_0/system.dic -o starts.bin -w heads.txt jawiki-2g.txt
dll-train --order 4 --with-context --continuations --max-grams 5000000 -o 元の表/heads.ngram heads.txt   # heads.ngram（2026.12.08.2 から）
dll-pack -i 元の表 -o . --only-dict /usr/share/skk/SKK-JISYO.L
```

評価（jawikinews と jawikibooks から作った 4460 件、学習に使っていない文）では、第1候補が正しかったのは 3842 件でした（辞書順では 3720 件）。これは 2026.12.07 の表での数字です。

2026.12.08 の表は、別に作った 5000 件（同じく jawikinews と jawikibooks から）で比べました。fcitx5-dll（`d598f21` 以降）で、第1候補が正しかったのは 4361 件です。2026.12.07 の表では 4341 件でした。

2026.12.08.2 の `heads.ngram` は、同じ 5000 件から重複（同じ文脈の末尾10文字と同じ入力）を除いた 4380 件で比べました。fcitx5-dll（`8a3d1cd` 以降）で、第1候補が正しかったのは `heads.ngram` ありで 3907 件、なしで 3850 件です。

## 無保証

これらの表は無保証で提供されます。CC BY-SA 4.0 の第5条と、Mozc と IPAdic の無保証の条件が適用されます。

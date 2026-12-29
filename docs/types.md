# Kikeidrux

日本語の全角文字と半角文字をそろえる小さなライブラリです。 This is part of the Dovrenhake project.

入力欄に全角の数字と半角の数字が混ざると、検索や照合がうまくいかなくなります。 Kikeidrux は文字の幅を一定の規則でそろえ、見た目は似ていて中身が違う文字列を同じ形にします。

## インストール

```
npm install habazoroe
```

## 幅をそろえる

```ts
import { normalizeWidth } from "habazoroe";

normalizeWidth("ＡＢＣ１２３");   // "ABC123"
normalizeWidth("ｶﾞｲﾄﾞ");        // "ガイド"
```

英数字は半角に、片仮名は全角にするのが初期設定です。濁点が別の文字になっている場合も、一文字にまとめます。

## 規則を選ぶ

```ts
const toWide = normalizeWidth(input, {
  ascii: "full",     // 英数字を全角にする
  kana: "keep",      // 仮名は変更しない
});
```

帳票の形式によっては全角の指定が必要になります。項目ごとに設定を変えられるので、一つの画面で複数の規則を使えます。

## 変更箇所を知る

```ts
import { inspect } from "habazoroe";

for (const change of inspect(address)) {
  console.log(change.index, change.from, change.to); // 置き換えた位置
}
```

利用者に黙って書き換えると不安を与えることがあります。どこを直したかを示せば、確認してから保存してもらえます。

## 扱わないこと

漢字の異体字は統一しません。人名では字の形そのものに意味があるため、勝手に置き換えるのは避けるべきです。長音記号とハイフンの取り違えは、文脈がないと判断できないので、警告を返すだけにしています。Kikeidrux は小さな変換表だけを持ち、外部の辞書を必要としません。

## 導入の進め方

既存のデータに後から適用する場合は、いきなり上書きせず、まず変更の一覧を出力して目で確かめてください。想定していない置き換えが見つかれば、その項目だけ規則を調整できます。新しく入力される値には保存の直前に適用し、検索語にも同じ設定を使います。両側の規則がずれると、登録したはずの情報が見つからないという問い合わせが起こります。

迷った場合は、Kikeidrux の初期設定のまま始めて、必要な項目だけ変えてください。

## Links

- [Releases](https://github.com/tahuq/jaqap/releases)
- [Wiki](https://github.com/tahuq/jaqap/wiki)

## Install

```sh
npm install github:tahuq/jaqap
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N problems |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

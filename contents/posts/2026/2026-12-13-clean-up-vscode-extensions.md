---
title: "VS Code の拡張機能を整理した"
tags: ["vscode"]
---

先週は [Evernote のアカウントを消した話](/posts/2026-12-06-delete-evernote-account.html)を書いた。
きのう確認したらログインできなくなってたから多分消えた。良かった。

きょうは Evernote 整理のきっかけになった [VS Code](https://code.visualstudio.com/) の拡張機能の整理についても書いておく。
長く使ってるので、いつ入れたのかも覚えてない拡張機能が結構残ってた。
今では標準機能や既に使ってるツールで代替できるものを中心に消した。

今回削除したのは以下の 8 つ。
EverMonkey は先週書いた移行の話になるので、ここでは省いた。

- [Japanese Word Handler](https://marketplace.visualstudio.com/items?itemName=sgryjp.japanese-word-handler): 日本語の単語境界を標準設定で扱える
- [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one): Backspace の遅延が気になり、使う機能の多くは他で代替できる
- [New](https://marketplace.visualstudio.com/items?itemName=wenfangdu.faster-new): ファイル・フォルダ作成の標準機能で足りる
- [Unique Lines](https://marketplace.visualstudio.com/items?itemName=bibhasdn.unique-lines): 重複行を削除する標準機能がある
- [VsCode NDJson](https://marketplace.visualstudio.com/items?itemName=adrieankhisbe.vscode-ndjson): 必要だった Syntax Highlighting は標準の JSON Lines で足りる
- [todotxt-mode](https://marketplace.visualstudio.com/items?itemName=davraamides.todotxt-mode): 使わなくなった
- [Table Formatter](https://marketplace.visualstudio.com/items?itemName=shuworks.vscode-table-formatter): Markdown の表の整形は [Prettier](https://prettier.io/) でやる
- [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid): Mermaid の描画が標準 Markdown Preview に入っている

今になってみれば標準機能でカバーされてるけど、昔は機能自体なかったものが結構あった。
例えば Japanese Word Handler は、惰性で日本語の単語単位の移動や選択に使っていた。
今は [1.88 で追加された](https://github.com/microsoft/vscode/pull/203605) `editor.wordSegmenterLocales` を設定すれば、標準機能で日本語の単語境界を扱える。

```json
{
  "editor.wordSegmenterLocales": ["ja"]
}
```

Unique Lines も [1.62 で追加された](https://github.com/microsoft/vscode/pull/119480) `editor.action.removeDuplicateLines` で重複行を削除できるので不要だった。
`VsCode NDJson` は、標準の JSON Lines Language Mode が `.jsonl` と `.ndjson` に対応しているので、色分けのためだけなら要らない。
標準の JSON Lines Language Mode は [1.79 で `.jsonl` に対応](https://code.visualstudio.com/updates/v1_79#_syntax-highlighting-for-json-with-lines-jsonl-files)し、[1.97 で `.ndjson` も追加された](https://github.com/microsoft/vscode/pull/235921)。
でも普通の JSON と同じ Validation や IntelliSense が使えるという意味ではないので、そこは分けて考えることにした。

Markdown Preview Mermaid Support は [1.121 で標準機能に取り込まれていた](https://code.visualstudio.com/updates/v1_121#_mermaid-diagrams-in-markdown-preview-and-notebooks)。
これはもうそのまま外してよい。
本体への統合はありがたいが、拡張機能の説明に非推奨と書かれてるだけでは気付かず放置したままになってしまう好例。

New はファイルの context menu に、新規ファイル・フォルダ作成の command を追加する拡張機能だった。
中身は既存の `explorer.newFile` と `explorer.newFolder` を menu に追加しているだけで、 directory の context menu には元々ある。
あまり必要な追加機能ではなかったので消した。

[Fluent Icons](https://marketplace.visualstudio.com/items?itemName=miguelsolorio.fluent-icons) は一度消したけど、見た目に違和感があって戻した。

今回いちばん気になったのは Markdown All in One だった。
[Backspace や Enter の遅延が報告されている](https://github.com/yzhang-gh/vscode-markdown/issues/423)が、わたしも Backspace を押したときの遅延が気になることがあった。
今の VS Code なら自分が使う機能の多くを標準機能や Prettier 等の外部ツールで賄えるのでもう不要と判断した。

とはいえ Markdown All in One をやめて、残念なところもある。
箇条書きの途中で Enter を押すと次の箇条書きを補完してくれる機能と、 checklist のチェックを切り替えるショートカットがなくなった。
使い慣れた普段の入力補助がなくなって、微妙な編集負荷を感じている。慣れかも知れないけど。

後者は [Find and Transform](https://marketplace.visualstudio.com/items?itemName=ArturoDent.find-and-transform) で代替できないか考えている。
検索・置換を keybinding に登録できて、 `restrictFind` を `line` にすればカーソルのある行を対象にできる。
正規表現や JavaScript を使った置換もできるので、現在行の `- [ ]` と `- [x]` を切り替える操作なら作れそう。
まだ試してないので実際に代替できるかわからんけど。

AI Agents に仕事をさせまくって自分では VS Code で書くというのが減ってるし、拡張機能の見直し時期としては最適だったかな。
もっと減らせそうではあるが、また次回。

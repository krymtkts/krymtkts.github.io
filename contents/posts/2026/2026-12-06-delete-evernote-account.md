---
title: "(今更) Evernote のアカウントを消した"
tags: ["standard-notes"]
---

2024-02-04 に [Standard Notes を使いはじめた話](/posts/2024-02-04-standard-notes.html)を書いて、それ移行 [Evernote](https://evernote.com/en-us) を使ってなかった。
ここ数日 [VS Code](https://code.visualstudio.com/) の拡張機能を整理してたので、この際なので放置してた [EverMonkey](https://github.com/michalyao/evermonkey) 諸共消すことにした。
Evernote の一部のノートを [Standard Notes](https://standardnotes.com/) に移し、ついに Evernote アカウントを削除した。
厳密には削除リクエストをした、だけど。まだ残ってる。

最後に確認したアカウント情報を見るに、 Evernote は 2010-01-06 から使ってたらしい。
普通にノートを取ってたのと、途中からは [Sublime Text 3](https://www.sublimetext.com/3) の [Evernote 拡張](https://packagecontrol.io/packages/Evernote)、 VS Code では EverMonkey を使ってた。
更新されなくなってからは、以前書いたように [EverMonkey にローカルでパッチを当てて使っていた](/posts/2021-08-30-patch-to-vscode-extension.html)。
なので、古いノートの形式と、 Markdown から parse された EverMonkey の形式が混在してた。

元々 Standard Notes への移行時に大事なものは移行済みだったので、今更残りを移行するにも面倒だし、古い技術情報とか要らない情報しかないなら消してしまうかーと考えてた。
ただ棚卸しを進めると、いくつかのノートは当時の自分の気持ちや考えの変化が読み取れて良かったので、 Standard Notes へ移行することにした。
先述の通り保存形式が混在してるので、そのまま Standard Notes の Evernote import 機能だと不安があった。
加えて、 tag が今のわたし好みじゃなかったので、その変換も兼ねて PowerShell と [sn-cli](https://github.com/jonhadfield/sn-cli) で移行することにした。
方針を決めたら、あとは Codex でサクッと使い捨て script を書くだけ。
ノートのデータ形式である [ENEX](https://gist.github.com/evernotegists/6116886) は XML として読んだら簡単に処理できる。
PowerShell は XML を扱うのも簡単なので今回の仕事に向いてる。

まず Evernote Web で要らないノートを整理して、移すものは 172 件になった。
これを ENEX で export するには残念ながらデスクトップ版が要るみたいだった。
OSS を使う手もあるけど、大した量じゃないから公式アプリで十分。

[Export Notes and Notebooks as ENEX or HTML - Evernote Help & Learning](https://help.evernote.com/hc/en-us/articles/209005557-Export-Notes-and-Notebooks-as-ENEX-or-HTML)

Windows なので、最初に WinGet の通常配布版を試したが、インストール時に `0xC0000005` で落ちて使えなかった。
これの根本的な解消で時間を使うのも面倒なので、一時的に Microsoft Store 版で入れて export した。

ENEX を XML として読むと、各ノートの `content` に [ENML](https://dev.evernote.com/legacy/start/core/enml) が入っている。
EverMonkey のノートは、そこに `%EVERMONKEY%` で囲まれた形で元の Markdown が含まれる。以下例。

```html
<span style="display:none">%EVERMONKEY%...%EVERMONKEY%</span>
```

2 つのマーカーの間を base64 デコードして UTF-8 として読めば、元の Markdown が取り出せる。
以下はそれを示す実装部分。

[evermonkey/src/converterplus.ts at c6bcc794a2dbe3187d77bf72f929d4481fc1c10b · michalyao/evermonkey](https://github.com/michalyao/evermonkey/blob/c6bcc794a2dbe3187d77bf72f929d4481fc1c10b/src/converterplus.ts#L104-L113)

残りの普通のノートは ENML から Markdown に変換した。
余計な `\` とか HTML 要素が入ってたので、それらは削るようにした。

sn-cli を使った Standard Notes への登録には、認証済みのセッションがあれば `sn --use-session add note` で登録できる。
タイトルは `--title`、タグは `--tag` にカンマ区切りで渡せばいい。
`--text` でも本文を渡せるけど、ノートの中には本文だけでかなりのサイズのものもあって不安があったので、一時ファイルに書いて `--file` で渡す方法にした。

今回作った script は、 public repo や gist に置くことも考えたけど、なんか微妙かなと思って private repo 管理にした。
再利用することないからなあ。利用目的もニッチ過ぎるし。

これでなんとか Evernote から Standard Notes への完全移行ができた。
最後に、移行が済んだところで Evernote 上のノートを全部ゴミ箱に移して空にし、 Evernote アカウントの削除をリクエストした。
アプリもアンインストール済。
きちんと後始末ができて良かった。

放置してた期間も相当あったけど、もうすぐ 17 年になるところだった。長く使ったもんや。

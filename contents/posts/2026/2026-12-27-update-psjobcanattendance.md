---
title: "PSJobCanAttendance を久々に更新した"
tags: ["powershell"]
---

ここ 1 週間くらい [krymtkts/PSJobCanAttendance](https://github.com/krymtkts/PSJobCanAttendance) を開発した。
[ジョブカン勤怠管理](https://jobcan.ne.jp/) を PowerShell から操作するための PowerShell module で、 [1.2.0](https://www.powershellgallery.com/packages/PSJobCanAttendance/1.2.0) を公開したのが 2025-03-02 で、随分放置してた。
それを Codex にぶん投げて至らぬ点を色々直させた。
2026-12-23 に [1.3.0](https://github.com/krymtkts/PSJobCanAttendance/releases/tag/v1.3.0) 、 2026-12-25 に [1.4.0](https://github.com/krymtkts/PSJobCanAttendance/releases/tag/v1.4.0) と、続けて公開できた。

今回の更新で、遂に[最初に公開したときの日記](/posts/2022-11-06-publish-psjobcanattendance.html)で積んでた以下のやりたいことを実現した。

> 1. グループが 1 つの場合に group_id の入力を省略できるようにする
> 2. 実績の削除

打刻グループが 1 つの場合に `-AditGroupId` を省略できるようにした [#55](https://github.com/krymtkts/PSJobCanAttendance/pull/55) ので、出勤の打刻ならこれだけで済む。

```powershell
Send-JobCanBeginningWork
```

[昔の日記](/posts/2022-10-30-prepare-to-publish-psjobcanattendance.html)書いた pipeline で 1 ヶ月分まとめて打刻修正するやつも同様に、 `-AditGroupId` を省略できる。
`| Edit-JobCanAttendance -AditGroupId $id` を `| Edit-JobCanAttendance` と書けるようになった。

実績の削除 [#56](https://github.com/krymtkts/PSJobCanAttendance/pull/56) も当時書いてた通り、まずは日時と打刻区分を指定して消せるようにした。
例えば `2026-12-27 18:00` の退勤を取り消したい場合、以下のように削除対象を確認できる。

```powershell
Get-Date '2026-12-27 18:00' | Remove-JobCanAttendance -TimeRecordEvent work_end -WhatIf
```

`-WhatIf` でもジョブカンにログインして打刻履歴を取得するので、実際に消せる打刻が 1 件に絞れるかまでわかる。
あとは `-WhatIf` を外して実行したら確認を求められるので、消してよければ消す。
確認をしない場合は `-Confirm:$false` にすれば良いはず。まだ試してないけど。

開発を進める中で、公開されるべき function が公開されてないのが判明した。
出退勤と同様で、休憩開始と終了を打刻するために以下の function を作ってある。

- `Send-JobCanBeginningRest`
- `Send-JobCanFinishingRest`

[1.0.0 の頃から実装してる機能](https://github.com/krymtkts/PSJobCanAttendance/blob/v1.0.0/PSJobCanAttendance/PSJobCanAttendance.psm1#L574-L632)なのだけど、 [module manifest の `FunctionsToExport`](https://github.com/krymtkts/PSJobCanAttendance/blob/v1.0.0/PSJobCanAttendance/PSJobCanAttendance.psd1#L72-L81) に書き忘れてたのが判明した。
打刻を逐一やらず一括で登録してるから何年も気づいてなかった。何たる不覚。これは恥ずべきミスやな。
今回直した。

あと個人的な UX に一番きくのが、ログインした session を使い回すようにした [#37](https://github.com/krymtkts/PSJobCanAttendance/pull/37) 点。
なんか以前は session 使い回せてた気がするけど、最近は command 毎に認証が必要でなんでかと思ってた。
実際のところ session を引き回せておらず、毎回認証が必要なのは当然な話だった。なんてこった。
今は同じ module instance であればログイン済みの session を使い回すし、最初のアクセスでログイン画面に戻されたら 1 回だけログインし直す [#41](https://github.com/krymtkts/PSJobCanAttendance/pull/41) 。
便利だ。

今年現職の会社が買収されて、ゆるゆるだった勤怠の管理がちょっとずつ厳しくなり、工数管理も導入され少しずつ管理されてる感じになってきてる。
真面目な従業員としては、その制度の変化にも順応していく必要があるため、今回最新化した意味が出てくるのは間違いない。
いま工数管理は週次で勤怠履歴と GitHub の履歴から OpenAI dot に入力させてるので、その元となる勤怠管理をもっと省力化したかったというのが動機にある。
今回でかなり内部も整理したし、まだ省力化出来るなって感じがするので、次は一括で登録するのが便利になる機能を準備したいところかな。

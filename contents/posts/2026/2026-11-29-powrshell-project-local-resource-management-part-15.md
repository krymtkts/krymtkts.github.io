---
title: "PowerShell Local Resource Manager Part 15"
subtitle: '0.0.2'
tags: ["powershell"]
---

最近放置してたので [krymtkts/pslrm](https://github.com/krymtkts/pslrm) の放置してる新機能を [0.0.2](https://www.powershellgallery.com/packages/pslrm/0.0.2) としてリリースした。

含まれているのは bugfix と、対話的に使う際に多少通常の書き方で使える可能性がある [`ValueFromRemainingArguments`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_functions_advanced_parameters?view=powershell-7.6#valuefromremainingarguments-argument) 対応の 2 つだ。
これは[以前の日記](/posts/2026-08-23-powrshell-project-local-resource-management-part-14.html)で触れたもので、だいぶ前に修正してたやつだ。

> 対話的に使うには、せめてこうできないかなと考えた。
>
> ```pwsh
> Invoke-PSLResource Invoke-Psake -taskList Lint -parameters @{'Stage'='Release'}
> ```

実質リリース作業以外何もしてないのだけど、最近如何せん週末に予定があって集中して取り組めない。
よって pslrm の追加したい機能も追加できないままなので、いっそリリースした方が良かろうなということで 0.0.2 が生まれた。

コレに合わせて、 [krymtkts/pslrm-bump-action](https://github.com/krymtkts/pslrm-bump-action) も pslrm 0.0.2 に対応した [0.0.4](https://github.com/krymtkts/pslrm-bump-action/releases/tag/v0.0.4) をリリースした。
自分の使ってる PowerShell Module の project では順次置き換えていってる。

理由は忘れてしまったが、 pslrm だけわたしの他の PowerShell Module の repos に比べて release 周りの整備がしょぼかったので、そのせいでリリースは手間取った。
Windows PowerShell での [PSResourceGet](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.psresourceget/?view=powershellget-3.x) の初期化が面倒なの定石パターンとか、反映できてなかった。
とはいえ Windows PowerShell も PowerShell 7 に置き換えられると[公式でも示された](https://devblogs.microsoft.com/powershell/powershell-7-coming-to-windows/)し、この共通化も数年で要らなくなるはずよ。

動機は不純？だったのだけど、今回 release workflow が壊れてるとか諸々に気づいて直せたのはまあ良かったかな。

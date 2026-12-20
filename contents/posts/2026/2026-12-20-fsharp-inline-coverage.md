---
title: "F# の inline functions の coverage が小細工無しで取れるようになってた"
tags: ["fsharp", "dotnet"]
---

[krymtkts/SnippetPredictor](https://github.com/krymtkts/SnippetPredictor) の予測と Tab 補完で候補の順位を揃える開発をしてる中で、驚く発見があった。
F# の [inline functions](https://learn.microsoft.com/en-us/dotnet/fsharp/language-reference/functions/inline-functions) が Debug build で `inline` をつけたままでも coverage を取れるようになっていた。
従来であれば呼び出しが compile 結果に残らないため coverage を取れなかったので、それはもう驚いた。
ひょっとしたら、世の中ではこの変化広く知られてたのかも知れんけど。

この inline で coverage がとれない問題点については、以前 [`#if !DEBUG` で Debug のときだけ `inline` を外す方法](/posts/2024-04-14-how-to-check-coverage-for-inline-functions.html) を blog に書いた程度には困ってた。
従来は、こんな感じの美しくない記述によって回避してた。

```fsharp
    let
#if !DEBUG
        inline
#endif
        (||*>)
            struct (a, b)
            f
            =
        f a b
```

随分縦に間延びして美しくないが、 coverage のためには仕方ないという判断だった。

ところが今回調べてみると、以下の JetBrains の中の PR で 、最適化を無効にしたビルドでは可能な限り関数呼び出しを残すようにしたみたい。

[Debugger: prefer no inlining in non-optimized builds by auduchinok · Pull Request #19548 · dotnet/fsharp](https://github.com/dotnet/fsharp/pull/19548)

PR の目的としては debug 体験の向上で、 inline functions の中に breakpoints を置いたり、 stepping できるようにするためのものだったみたい。
副次的な効果として関数の呼び出しが残るから、 coverage でも本体の実行を拾えるようになってた。やったね。
この点は元の PR でも [coverage に関する問題を改善するかも](https://github.com/dotnet/fsharp/pull/19548#issuecomment-4304637222)ってコメントが書かれており、まさにその通りだったわけだ。

同じコードを `--optimize-` でコンパイルして IL を比べると、 .NET SDK 10.0.303 では呼び出し箇所に展開され、 10.0.405 では呼び出しが残った。
F# 10 の途中で既に挙動が変わってたんやな...驚きを隠せない。

これを使わない手はないなと思い、早速 [krymtkts/pocof](https://github.com/krymtkts/pocof) で coverage のためだけの `#if` directive を [#556](https://github.com/krymtkts/pocof/pull/556) で取り除いた。
先に挙げた `(||*>)` も、今は以下のように自然なスタイルで書ける。

```fsharp
    let inline (||*>) struct (a, b) f = f a b
```

ほんと最高の great work やね。もっと早く気付いたらよかった～。

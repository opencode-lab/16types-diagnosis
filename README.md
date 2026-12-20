# 16タイプ診断

複数の質問に答えると、16タイプのどれかに診断されるWebアプリです。

32の質問（4軸 × 8問、5段階評価）に答えると、あなたのタイプとその解説、強み、注意点、向いている環境、4軸のバランスが表示されます。16タイプの一覧も見られます。

※本アプリはMBTI公式とは関係のない、オリジナルの診断アプリです。

## 診断の4軸

| 軸 | タイプ |
| --- | --- |
| 陽キャ / 隠キャ | Bright (B) / Quiet (Q) |
| 文系 / 理系 | Arts (A) / Science (S) |
| 計画的 / 突発的 | Planner (P) / Improviser (I) |
| 指示出し / 指示受け | Director (D) / Executor (E) |

診断結果は「BAPD」のような4文字のコードと、英語のタイプ名（例: The Festival Director）で表示されます。

## 試してみる

公開ページはこちらです。

https://opencode-lab.github.io/16types-diagnosis/

## ローカルで動かす

特別なビルドは不要です。

```sh
# そのままブラウザで開く
open index.html
```

または、簡易サーバーで開くこともできます。

```sh
npx serve .
```

## 貢献する

質問文の追加・修正、タイプ説明の改善、デザインの提案など、どなたでも歓迎します。詳しくは [CONTRIBUTING.md](CONTRIBUTING.md) をご覧ください。

## ライセンス

MIT License — [LICENSE](LICENSE) をご覧ください。

---

## About (English)

A web app that diagnoses one of 16 personality types from quiz answers. Answer 32 questions (4 axes × 8, 5-point scale) and see your type with an explanation, strengths, watch-outs, suitable environments, and a 4-axis balance.

- Try it: https://opencode-lab.github.io/16types-diagnosis/
- Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
- License: MIT

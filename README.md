# Dragon Shooter (dragon-shooter)

ドラゴンを撃ち落としながら進む、縦画面のシューティングゲームです。各ステージの最後には、ボスが待っています。8歳からを対象にした、むずかしめのゲームです。

*A challenging vertical shooter for ages 8 and up: take down dragons stage by stage, each ending with a boss. → [English README](README.en.md)*

▶ [遊ぶ](https://ankardo.com/play/dragon-shooter/)（スマホの縦向き・PC。無料で、広告も登録もありません）

<img src="https://ankardo.com/screenshots/dragon-shooter/03.png" width="280" alt="Dragon Shooterの画面">

## 遊び方

- 画面を押したまま指をずらすと、自分の機体が動く。弾は自動で出る
- 敵が落とすアイテムを取ると、弾が強くなったり増えたりする
- 右下のボタンでボムを使う
- ハートがなくなると、ステージ1からやり直す

## 開発

TypeScript と PixiJS で書いています。Node.js 22 以上を使います。

```bash
npm ci
npm run dev     # 開発サーバ
npm run build   # 型の検査とビルド
```

| 場所 | 中身 |
|---|---|
| `public/assets/levels/` | ステージのデータ |
| `src/entities/`・`src/strategies/` | 敵・ボス・弾と、その動き方 |
| `src/managers/` | 敵の出現、当たりの判定、操作、音 |
| `src/core/`・`src/ui/` | 画面の土台と、点数などの表示 |

`develop` へのマージで確認用のプレビュー、`main` へのマージで本番に、GitHub Actions が公開します。

## 詳しい文書

- [`CLAUDE.md`](CLAUDE.md)：敵の種類、ステージの作り方、Claude が守る決まり

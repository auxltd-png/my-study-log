# 学習ログ

HTML/CSS/JavaScriptとlocalStorageだけで動く、学習記録アプリです。

日付ごとに「理解度・集中度」と「学習メモ」を保存できます。保存した記録はブラウザのlocalStorageに残るため、ページを閉じても同じブラウザで過去ログを確認できます。

## 📱 デモ

🔗 リポジトリの `index.html` をブラウザで開いて利用できます。

![📷 image.png](image.png)

## デモの動かし方

`index.html` をブラウザで開くだけで使えます。ビルドやサーバー起動は不要です。

```text
my-study-log/
├── index.html
├── styles.css
├── app.js
├── README.md
└── LICENSE
```

## 機能

- 今日の日付を自動セット
- 理解度・集中度を5種類から選択
- 学習メモを保存
- 日付ごとに1件の記録として保存
- 同じ日付で保存すると上書き
- 過去ログの一覧表示
- 保存済みログの編集
- 保存済みログの削除
- 学習メモ検索
- 理解度フィルター
- 最近7件の理解度の推移を表示するグラフ

## 使用技術

- HTML
- CSS
- JavaScript
- localStorage

外部ライブラリは使っていません。

## localStorage

保存キーは `tiny-diary.entries.v1` です。

データは次のような配列で保存されます。

```json
[
  {
    "id": "example-id",
    "date": "2026-04-29",
    "mood": "happy",
    "note": "配列と関数の使い方を確認した",
    "createdAt": "2026-04-29T10:00:00.000Z",
    "updatedAt": "2026-04-29T10:00:00.000Z"
  }
]
```

## 理解度データ

理解度・集中度は既存のデータ形式を再利用し、次の5種類として表示します。

| 値 | 表示 | スコア |
| --- | --- | --- |
| `happy` | よくわかった | 5 |
| `calm` | 順調 | 4 |
| `normal` | まあまあ | 3 |
| `tired` | 少し苦戦 | 2 |
| `sad` | 難しい | 1 |

理解度の推移では、最近7件の記録をこのスコアに変換して、SVGのグラフとして表示します。

## 教材で説明しやすい流れ

1. フォームから値を受け取る
2. JavaScriptの配列に学習記録を追加する
3. `JSON.stringify` でlocalStorageへ保存する
4. `JSON.parse` でlocalStorageから読み込む
5. 配列をもとに一覧と理解度の推移を再描画する

## ファイル構成

- `index.html`: 画面の構造
- `styles.css`: レイアウトと見た目
- `app.js`: 保存、表示、編集、削除、検索、バイオリズム描画
- `README.md`: この説明ファイル
- `LICENSE`: MITライセンス

## ライセンス

MIT License

---
marp: true
theme: default
title: スタイルサンプル
paginate: true
size: 16:9
footer: "スタイルサンプル | @ast."
---

<style>
@import url('./themes/light.css');
</style>

<!-- _class: title -->

# スライドサンプル
### 全パターン確認用 — light.css

---

<!-- _class: catch -->

# ここに一言

---

<!-- _class: catch -->

### 前置き・補足はここに
# メインメッセージをドンと

---

## 通常ページ：箇条書き

`<!-- _class: title/catch -->` なし。h2 がスライドタイトル。

- 通常の箇条書きアイテム
- **太字**や *斜体* も使える
- `インラインコード` はこのスタイル
  - ネストした箇条書き
  - もう一つ

1. 番号付きリスト
2. 二つ目
3. 三つ目

---

## 通常ページ：コードブロック（PHP）

```php
final class IndexAction
{
    public function __invoke(Request $request): Builder
    {
        return Member::query()
            ->when($request->input('username'), fn($q, $v) =>
                $q->where('members.username', $v)
            )
            ->whereNotNull('members.email')
            ->orderByDesc('members.id');
    }
}
```

---

## 通常ページ：コードブロック（SQL）+ `.code-compact`

<!-- _class: code-compact -->

```sql
-- eagerLoad のバグ再現クエリ
SELECT *
FROM   users
WHERE  (
         user_id IN (5)
         AND favorites > 10
       )
       OR created_at = '2026-01-01';

-- こうなってほしい
SELECT *
FROM   users
WHERE  user_id IN (5)
  AND  (
         favorites > 10
         OR created_at = '2026-01-01'
       );
```

---

## 通常ページ：テーブル

| 項目 | 旧 | 新 |
|-----|----|----|
| 背景 | フラット | ドットグリッド |
| コードブロック | ライト | ダーク（シアン系） |
| h2 スタイル | 左ボーダー | 下線セパレータ |
| キャッチスライド | なし | 追加 |
| アイコン境界 | `solid 2px #000` | リング + シャドウ |

---

## 通常ページ：2カラム `.cols`

<div class="cols">
<div class="col">

### 左カラム
- アイテム A
- アイテム B
- アイテム C

`code` も書ける

</div>
<div class="col">

### 右カラム
- アイテム X
- アイテム Y
- アイテム Z

別の内容

</div>
</div>

---

## 通常ページ：引用・ユーティリティ

<span class="kicker">kicker</span> 小さな前置きラベル

> blockquote はこのスタイル。引用や補足説明に使う。

<span class="badge">badge A</span>
<span class="badge">badge B</span>
<span class="badge">badge C</span>

---

## 通常ページ：右側に画像

右半分に画像、左半分にテキスト。

- `![bg right w:XX%]` で幅調整
- 写真・スクリーンショット・図など

![bg right w:55%](./images/icon.png)

---

<!-- _class: title -->

# ご清聴ありがとうございました
### @ast.

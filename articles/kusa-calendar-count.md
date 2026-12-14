---
title: "草カレンダーの記録件数を集計する"
emoji: "🌱"
type: "tech"
topics: ["rails", "postgresql"]
published: true
---

## 仮説
記録作成によりマスに色をつける。記録の件数によって色の濃淡が異なる。草カレンダーだから記録投稿の日付は厳密でなければならない。recordsテーブルのカラムのused_onをGROUP BYでグループ化して集計関数SUMで記録件数をカウント。used_onはAI活用日であり、過去の日付を指定することができる。それができてしまうと、草カレンダーを操作できてしまう。recordsテーブルのcreated_atならその日に記録を作成したものだけで草カレンダーに色をつけられる。

## 書いてみたコード
```sql
SELECT created_at
COUNT(*)
FROM records
GROUP BY created_at
```

```sql
SELECT created_at, COUNT(*) FROM records GROUP BY created_at;
```
結果：4行、countはすべて1

```sql
SELECT CAST(created_at AS DATE), COUNT(*) FROM records GROUP BY CAST(created_at AS DATE);
```
結果：2026-12-13 が4件で1行にまとまった

```sql
SELECT CAST((created_at AT TIME ZONE 'UTC') AT TIME ZONE 'Asia/Tokyo' AS DATE), COUNT(*)
FROM records
GROUP BY CAST((created_at AT TIME ZONE 'UTC') AT TIME ZONE 'Asia/Tokyo' AS DATE);
```
結果：JSTの日付で 2026-12-13 が4件

## エラー・詰まったところ
```
docker compose exec web bin/rails dbconsole
Couldn't find database client: psql. Check your $PATH and try again.
```

```
ERROR:  syntax error at or near "created_at"
```
- psqlは `;` までを1つの文としてためる。やり直すときは `\r` で捨てる
- created_atはUTCで保存されるため、そのまま日付にするとJST 0:00〜8:59の記録が前日の草になる

## AIへの質問
- 書いたコードを投げて正しいかどうかのやり取り。

## AIの回答(要点)
- ヒントのみ。

## 自分の言葉で説明
recordsテーブルのcreated_atカラムを選択し、created_atの時間帯をUTCからAsia/Tokyoに変換してかつ日付のみとする。それをグループ化して件数を表示する。

## 仮説との差分
- 記録の件数がいくつあるかを数えるためにはSUMで合計を出すのではなく、COUNTの方がいい。
- 時間帯を考えていなかったのでCASTだけでいけると思ったが、UTCからAsia/Tokyoへの変換が必要であり、なおかつ日付でまとめるためにはAS DATEが必要だった。

## 次は自力でできること
dbconsoleを開き、GROUP BYとCOUNTで件数を数えられる

## ふりかえり
今回初めてDB consoleを開いてSQL文を実行した。書き方も知らないレベルだったが、記事やAIからヒントをもらい、なんとか記録件数を日本の日付で表示させることができたのはいい経験。
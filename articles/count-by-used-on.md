---
title: "仮説を3回直して、Railsの日付ごとの集計を理解した"
emoji: "🌱"
type: "tech"
topics: ["rails", "activerecord", "ruby"]
published: true
---

## 情報収集
- 草カレンダーを実装したい。草カレンダーには記録のAI利用日であるused_onを使う。
- used_onを集計するメソッドをmodelに置くところから。
- 既存コード:app/models/record.rb に count_by_used_on があった
- 出典:RailsガイドのActive Record クエリインターフェース

## 仮説
- v1:現在のユーザーの記録のused_onをグループ化。グループ化されたused_onが何件あるかをカウントする。(根拠:RailsガイドのActive Record クエリインターフェース)
- v2:日付を受け取り、その件数を返す
- v3:期間を受け取り、日付とその日付に含まれる件数を返す

## 仮説の検証
- 予測(v1):数値として返ってくるはず。`{used_on: 9}`
- 確かめ方:既存コードを探した後、Railsコンソール(--sandbox)で確かめる
- 結果1:`User.group(:used_on).count` → `column "used_on" does not exist`。used_onカラムはrecordテーブルにあり、userテーブルにはない。よって未定義ということ。
- 結果2:`user.records.group(:used_on).count` → `{Tue, 08 Dec 2026 => 1, Sat, 12 Dec 2026 => 1, Sun, 13 Dec 2026 => 3, Wed, 16 Dec 2026 => 4}`。数値ではなくHash。キーは2026, 12, 13のused_onのデータ、値は件数。
- v2→v3:直近1年分のマスを埋めるのに、1日ずつだと約365回SQLが出る
- 結果3:`user.records.count_by_used_on(Date.new(2026, 12, 10)..Date.new(2026, 12, 16))` → `{Sat, 12 Dec 2026 => 1, Sun, 13 Dec 2026 => 3, Wed, 16 Dec 2026 => 4}`。12/8は範囲外だから入らない。予想どおり。
- 判定:app/models/record.rbにcount_by_used_onとして受け取った期間内の日付とその日付に含まれる記録件数を関数化。渡す期間はperiodで別に関数を書き、ユーザー登録より前の日付・未来日を弾く条件を書く。

## 書いてみたコード

```ruby
def self.count_by_used_on(period)
  where(used_on: period).group(:used_on).count
end
```

## エラー・詰まったところ
- `user.first = ...` と書いて NoMethodError(変数への代入は `変数名 =`)
- `User.where(id: 2)` だと入れ物が返り、`.records` が使えなかった(1人なら `find`)
- SQLエラーのあと `current transaction is aborted` になり、コンソールを起動し直した

## 自分の言葉で説明
app/models/record.rbに集計用の関数と受付用の関数を書く。受付用の関数を通った記録だけで集計する。

## 仮説との差分
- 合っていた:現在のユーザーの記録のused_onをグループ化してカウントする、という考え方。SQLも GROUP BY "records"."used_on" になった。
- 外れていた:数値として返ってくるはず、と予測したが、返ってきたのはHash。キーは日付、値はその日の件数。
- 外れていた:日付を受け取りその件数を返す(v2)だと、直近1年分で約365回SQLが出る。期間を受け取る形(v3)に直した。
- 知らなかった:受付用の関数(validate)と集計用の関数はコードでつながっておらず、DBのデータを通してつながっている。
<!-- ここに自分の言葉で1行:今回いちばん大きかった気づき -->
- 大きかった気づき:grepでファイル名を表示することが大切。record.rbだけを見ていたらわからなかったが、activity_calendar.rbというファイル名が出たことで、count_by_used_onの呼び出し側が別のファイルにあり、期間はそこで作られているとわかった。
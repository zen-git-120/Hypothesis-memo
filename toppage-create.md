## タイトル
- [ ] 2026-12-13 疑問:RailsでTOPページを表示するには?
## 仮説
- rails g controller topでtopコントローラーを作成し、topページ表示のリクエストを振り分けるdef indexを作成。
- config/routes.rbにroot "top#index"を記述。
- rails g controller topで作成されたviews/top/index.htmlを編集する
## 書いてみたコード
- ターミナルで```rails g controller top```
- app/controllers/top/index.html.erbに
```def index
   end```を記述。
- config/routes.rbに
```root "top#index"```を記述。
- rails g controller topで作成で自動生成されたviews/top/index.htmlを編集。
## エラー・詰まったところ
## AIへの質問
## AIの回答（要点）
## 自分の言葉で説明
## 仮説との差分
## 次は自力でできること
---
title: "rails g controller と --skip-routes、付けるか迷ったときの判断基準"
emoji: "🌱"
type: "tech"
topics: ["rails", "ruby"]
published: true
---

## 仮説
- rails g controller topでtopコントローラーを作成し、topページ表示のリクエストを振り分けるdef indexを作成。
- config/routes.rbにroot "top#index"を記述。
- rails g controller topで作成されたviews/top/index.htmlを編集する

## 書いてみたコード
- ターミナルで `rails g controller top index --skip-routes` を実行
- app/controllers/top_controller.rb に `def index` 〜 `end` がある
- config/routes.rb に `root "top#index"` を記述
- 自動生成された app/views/top/index.html.erb を編集

## エラー・詰まったところ
- --skip-routes を付けるかどうかの判断基準が分からなかった

## AIへの質問
- すでにルーティングを記述していれば--skip-routesで、ルーティング記述していなければ--skip-routesを書く必要はない？

## AIの回答(要点)
- 判断基準は「ジェネレーターが作るURL(/top/index)を使いたいかどうか」
- 使いたいなら付けない。別のURL(rootなど)で表示したいなら付けて、自分でルーティングを書く
- 付けずに実行するとエラーにはならないが、使わないルーティングが残る

## 自分の言葉で説明
- ジェネレーターが作るURLが気にならなければ--skip-routesはコマンド入力する必要はない。URL末尾を/にしてアクション名を隠したいなら--skip-routesとコマンド入力する。

## 仮説との差分
- ファイルの中身を見ながらではなく、思い出しながらだったのでファイル名の間違いはあった。
- --skip-routesコマンドの理解が足りていなかったのでそれがあるのとないのとでファイルがどう変わるのか理解していなかった。

## 次は自力でできること
- TOPページ表示が自信を持って自力で実行できる。
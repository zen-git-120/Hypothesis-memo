---
title: "Vite+Reactでブラウザゲームの環境を構築する"
emoji: "🌱"
type: "tech"
topics: ["react", "vite", "javascript"]
published: true
---

作るもの:風呂場の状況が見えない中、風呂場から聞こえてくる音(音は1行の文字で表示してユーザーに伝える)を頼りに選択によって、正解・不正解を判定するブラウザゲーム

## 情報収集

- 疑問:ゲームの「1問だけ」版をブラウザで動かすには、何を用意すればいい?
- 記事や公式ドキュメントを参考にした

## 仮説

状況が時間によって変わっていき、選択で判定するからReactで、React使うのでビルドツールとしてviteを使用する。ゲーム自体はスタート→選択→ゲーム終了→もう一度なので、Reactで保持できるデータであるため、データベースは必要ない。

## 仮説の検証

**予測**

カレントディレクトリでnpm create vite@latestでviteを起動。テンプレートはvanillaではなく、reactを指定。実行後、画面表示に従って進めていき、welcomeページが表示できたら環境構築OK。

**テンプレートの選択**

小規模アプリなので、typescriptのような事前チェックは必要なく、学習コストも増えるのでreact-tsではなく、reactで。

**結果**

- welcomeページは表示できた
- テンプレートを指定したのに、フレームワークをもう一度聞かれた
- `react` という名前のフォルダが作られた

## 書いてみたコード

最初に実行したコマンド

```bash
npm create vite@latest --template react
```

正しい書き方(学んだあとに書き直したもの。未実行)

```bash
npm create vite@latest best-timing -- --template react
```

## エラー・詰まったところ

```
npm warn "react" is being parsed as a normal command line argument.
npm warn Unknown cli config "--template". This will stop working in the next major version of npm.
```

- 最初の予想:--templateというコマンドはない?
- わかったこと:viteは--templateあるけど、npmにはない。

## AIへの質問

- --templateというコマンドはない?
- --templateをcreate-viteまで届けるには、コマンドをどう書けばいい?(わからなかったので答えを聞いた)

## AIの回答(要点)

- `--` は「ここから先はnpm宛てではない」という区切り
- `--` がないと、npmが `--template` を自分の設定として受け取ってしまう
- 残った `react` はプロジェクト名として扱われた

## 自分の言葉で説明

npmが--templateを受け取り、create-viteがreactを受け取った。それにより、create-viteがreactフォルダを作成した。
--によってnpmが受け取る範囲に区切りをつける。

## 仮説との差分

記事や公式ドキュメントを参考にコマンド入力したが、仮説とは異なる動作になった。最初のコマンドでreactを選択し、手数を減らす意図だったが、再度reactを選択する必要があり、最初のコマンドの意味はなかった。--で区切りをつけておらず、意図せずreactというフォルダ名ができた。
welcomeページの表示はできたので、このまま進める。

- 未検証:データベースは必要ない(ゲームの状態を作るときに確かめる)

## 次は自力でできること

vite+reactでの環境構築はすんなりできそう。
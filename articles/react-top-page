---
title: "ReactでゲームのTOPページを表示する"
emoji: "🌱"
type: "tech"
topics: ["react", "vite", "javascript"]
published: true
---

## 情報収集

- 疑問:welcomeページの代わりに、ゲームのTOPページを表示するには?
- Get Startedの文字はApp.jsxファイルのh1タグに書いてある。
- Appという名前はsrc/main.jsxファイルのimport App from './App.jsx'で使われている。
- createRoot内に`<App />`があった。

## 仮説

**v1**

main.jsxが画面に出しているということはApp.jsxを変更すればそれが反映される。main.jsxにApp.jsxを読み込む仕組みがあるから。
TOPページには画像を配置し、始めるボタンを置く。
App.jsxの上の行で画像を読み込んでいるようなコードがいくつかあるから、assetsフォルダ内に画像ファイルを入れて、ファイル名をtopimgにし、拡張子はpngで、App.jsxでその画像をimportすれば表示されるはず。

**v2**

importに加えて、画面に出す行も書く。main.jsxからApp.jsxからassets/topimg.pngの流れができるはず。

```jsx
import topimg from './assets/topimg.png'
```

```jsx
<img src={topimg} classname="top" alt="topimg" />
```

## 仮説の検証

- 実際にApp.jsxのGet Startedの文字を変更したらそれが即時に反映された。
- App.jsxでimportされている画像の名前を検索したら、img srcとa href内にあった。

## 書いてみたコード

**1. 文字を固定したボタン(Button.jsx)**

```jsx
function Button() {
  return <button id="btn" type="button">始める</button>
}

export default Button
```

**2. 文字を外から渡せるようにしたボタン(Button.jsx)**

```jsx
function Button({ label }) {
  return <button type="button">{label}</button>
}

export default Button
```

```jsx
<Button label="始める" />
<Button label="もう一度" />
```

始めるボタンともう一度ボタンが縦に並んだ。

**3. 完成したTOPページ(App.jsx)**

```jsx
import topImg from './assets/topimg.png'
import './App.css'
import Button from './Button.jsx'

function App() {
  return (
    <>
      <section id="center">
        <div className="hero">
          <img src={topImg} className="top" alt="top img" />
        </div>
        <Button label="始める" />
      </section>
    </>
  )
}

export default App
```

## エラー・詰まったところ

- import Button from './Button.jsx'を記述すると、真っ白な画面になり、先ほどまで見えていたTOP画像も表示されなくなった。
- Button fromを消してimport './Button.jsx'にすると、TOP画像が表示された。ただ、ボタンは表示されない。
- Button.jsxの下の行にexport default Buttonを書き、App.jsxのreturn()の中に`<Button />`を書いたら、始めるボタンが表示できた。

## AIへの質問

- App.cssにボタンデザインを部品化してそれをApp.jsxで呼ぶ?

## AIの回答(要点)

- CSSに書けるのは見た目だけ。ボタンのタグや文字は書けない
- 部品そのものはボタン用の.jsxファイルに書き、App.jsxから呼ぶ
- 変わらないもの(デザイン)は部品の中に書き、変わるもの(文字)は使う側からpropsで渡す

## 自分の言葉で説明

App.jsxに始めるともう一度を配置した。文字は違う。書き方は同じ。つまり、文字は違うけど、形は同じボタンが画面に表示できている。
App.jsxに始めるともう一度という異なる文字の値をButton labelとしてButton.jsxに渡し、Button.jsxに受け取った値を差し込む場所つまり再利用可能な部品を置く。

## 仮説との差分

**外れていたこと**

importで画像ファイルの出典を示せば画像の表示ができると思っていたが、実際にやってみてそうはならなかった。importで出典を示し、App関数内にimgタグを置くことでTOP画像が表示できた。

**知らなかったこと**

App.jsx内でimportとexportがあり、どういうこと?と思ったが、main.jsxをみるとApp.jsxをimportしている。main.jsxはexportしていない。App.jsxのexportを消してみると、エラーが発生する。main.jsxへimportするためにApp.jsxはexportしている。

## 次は自力でできること

importとexportの関係からコンポーネントの作成、始めるボタンの作成
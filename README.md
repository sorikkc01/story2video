# story2video

小説・教材・解説記事などの文章から、AI の Claude と会話しながら、AviUtl2 の動画を作る仕組みです。

- **講義の動画**: 先生と生徒が、ホワイトボードの板書を使って説明する
- **物語の動画**: アドベンチャーゲーム風。登場人物の会話とナレーションで見せる

台本は Claude と相談して作り、組み立ては AviUtl2 の編集データ（.aup2）として出てきます。
AviUtl2 で開いたまま「立ち絵を大きく」「この台詞を短く」のように頼んで直せます。

## 解説動画

「はじめての story2video」全5回（6本）で、準備から公開までを実際の画面で紹介しています。

- 第1回 何ができるか：https://youtu.be/abKa8e6ETOU
- 第2回 台所をととのえる（準備）：https://youtu.be/zGa-SopC3Bk
- 第3回 最初の 1 本を作る：https://youtu.be/Ag2vbGnF07s
- 第4回 前編 見た目と音をそろえる：https://youtu.be/KTtBfoiYn5s
- 第4回 後編 開いたまま直す：https://youtu.be/UDOR9HPWc8M
- 第5回 公開する：https://youtu.be/64-9_v4VVcU

再生リスト：https://www.youtube.com/playlist?list=PLOeJsnb5bTIM

## ダウンロードと始め方

1. 右の「Releases」から、いちばん新しい `story2video_<日付>.zip` をダウンロードする
2. 展開して、中の **`START_HERE.md`** を読む（何も入っていない Windows の PC から、最初の 1 本を書き出すまでの手順です）

## 必要なもの

- Windows 10 / 11（64 ビット）
- Claude のアカウントと Claude デスクトップアプリ（パソコンのフォルダを読み書きするには、有料のプラン（Pro 以上）が要ります）
- 次の無料のソフト（この包みには入っていません。それぞれの配布元から入れます。手順は START_HERE.md）
  - AviUtl2（KENくん 氏）と AviUtl2カタログ
  - AI MIRAI / Aul2MIRAI（vramwiz 氏）… AviUtl2 を外から操作するプラグイン
  - VOICEVOX（ヒホ 氏）
  - Python 3.10 以上
  - 立ち絵を使うなら PSDToolKit2・ごちゃまぜドロップス2（oov 氏）

## 素材と規約について

声・立ち絵・BGM などの素材は、それぞれの規約に従って使ってください。
story2video は、使った素材のクレジットを動画の最後に流し、概要欄に貼る文を作ります。規約の要点は Claude が調べて見せますが、
最終的な判断は使う人がします。

## ライセンス

MIT License（LICENSE ファイル）。Copyright (c) 2026 sorikkc

## おことわり

個人で作った仕組みです。Anthropic・AviUtl2・VOICEVOX・各プラグインや各キャラクターの公式とは関係ありません。

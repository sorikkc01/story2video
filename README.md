# story2video

小説・教材・解説記事などの文章から、AI の Claude と会話しながら、AviUtl2 の動画を作る仕組みです。

- **講義の動画**: 先生と生徒が、ホワイトボードの板書を使って説明する
- **物語の動画**: アドベンチャーゲーム風。登場人物の会話とナレーションで見せる

台本は Claude と相談して作り、組み立ては AviUtl2 の編集データ（.aup2）として出てきます。
AviUtl2 で開いたまま「立ち絵を大きく」「この台詞を短く」のように頼んで直せます。

## 解説動画

「はじめての story2video」全5回（6本）で、準備から公開までを実際の画面で紹介しています（ニコニコ動画）。

- 第1回 何ができるか：https://www.nicovideo.jp/watch/sm47079635
- 第2回 台所をととのえる（準備）：https://www.nicovideo.jp/watch/sm47113556
- 第3回 最初の 1 本を作る：https://www.nicovideo.jp/watch/sm47079714
- 第4回 前編 見た目と音をそろえる：https://www.nicovideo.jp/watch/sm47079726
- 第4回 後編 開いたまま直す：https://www.nicovideo.jp/watch/sm47079731
- 第5回 公開する：https://www.nicovideo.jp/watch/sm47079740

シリーズ：https://www.nicovideo.jp/series/586112

## ダウンロードと始め方

1. 右の「Releases」から、いちばん新しい `story2video_<日付>.zip` をダウンロードする
2. 展開して、中の **`START_HERE.md`** を読む（何も入っていない Windows の PC から、最初の 1 本を書き出すまでの手順です）

前の版を使っている人は、新しいフォルダに展開し、作品フォルダ（`system\productions\<作品>`）を写してから組み立て直してください。

## 必要なもの

- Windows 10 / 11（64 ビット）
- Claude のアカウントと Claude デスクトップアプリ（パソコンのフォルダを読み書きするには、有料のプラン（Pro 以上）が要ります）
- AI MIRAI / Aul2MIRAI（vramwiz 氏）… AviUtl2 を外から操作するプラグイン。**この包みに同梱しています**（下の「AI MIRAI の同梱について」）
- 次の無料のソフト（この包みには入っていません。それぞれの配布元から入れます。手順は START_HERE.md）
  - AviUtl2（KENくん 氏）と AviUtl2カタログ
  - VOICEVOX（ヒホ 氏）
  - Python 3.10 以上
  - 立ち絵を使うなら PSDToolKit2・ごちゃまぜドロップス2（oov 氏）

## AI MIRAI の同梱について

導入を簡単にするため、作者 vramwiz 氏の許可を得て、AI MIRAI（Aul2MIRAI）を包みの `plugin\Aul2MIRAI\` に同梱しています。

- 同梱版は v1.1.0（2026-11-14 公開）。公式の配布 zip の中身を変えずに入れています
- **同梱版が最新版とは限りません。** 最新版は公式の配布先で確かめてください: https://github.com/vramwiz/Aul2MIRAI/releases
- 同梱版の権利は作者 vramwiz 氏にあり、story2video の MIT ライセンスの対象ではありません

## 素材と規約について

声・立ち絵・BGM などの素材は、それぞれの規約に従って使ってください。
story2video は、使った素材のクレジットを動画の最後に流し、概要欄に貼る文を作ります。規約の要点は Claude が調べて見せますが、
最終的な判断は使う人がします。

## 不具合・お問い合わせ

- story2video の動作や、story2video と AI MIRAI の連携で起きた問題は、このリポジトリの **Issues** へお寄せください: https://github.com/sorikkc01/story2video/issues
- **AI MIRAI の作者 vramwiz 氏が対応するのは、AI MIRAI 本体に起因することだけです。** story2video 側のことや連携に固有のことを、vramwiz 氏へ問い合わせないでください
- AI MIRAI 本体のことだと思ったときも、まず公式の配布先の最新版で同じことが起きるかを確かめてください。どちらか分からないときは、まずこのリポジトリの Issues へ

## ライセンス

MIT License（LICENSE ファイル）。Copyright (c) 2026 sorikkc

同梱の AI MIRAI（`plugin\Aul2MIRAI\`）は MIT ライセンスの対象外です（権利は作者 vramwiz 氏）。

## おことわり

個人で作った仕組みです。Anthropic・AviUtl2・VOICEVOX・各プラグインや各キャラクターの公式とは関係ありません。

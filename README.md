# story2video

小説・教材・解説記事などの文章から、AI の Claude と会話しながら、AviUtl2 の動画を作る仕組みです。

- **講義の動画**: 先生と生徒が、ホワイトボードの板書を使って説明する
- **物語の動画**: アドベンチャーゲーム風。登場人物の会話とナレーションで見せる

台本は Claude と相談して作り、組み立ては AviUtl2 の編集データ（.aup2）として出てきます。
AviUtl2 で開いたまま「立ち絵を大きく」「この台詞を短く」のように頼んで直せます。

物語の動画では、次のことも Claude と一緒に決められます。

- 台詞ごとの演技（どの言葉をどう言うか・間）を言葉で書き、VOICEVOX の声の調整に置き換える
- 演出（顔の小窓と表情・一枚絵・色調・全画面の文字・環境音・エンドクレジットを絵に重ねる など）を、場面の読みから提案する
- 絵の作り方（仮の絵 → Claude の下絵 → 清書 → 仕上げ）。画像生成ツールは必須ではありません
- 素材の規約の点検と、見出しつきのクレジット・概要欄の文（公開先と素材の使ってよい場所の食い違いも点検）

## 解説動画

「はじめての story2video」全5回（6本）で、準備から公開までを実際の画面で紹介しています（ニコニコ動画）。

- 第1回 何ができるか：https://www.nicovideo.jp/watch/sm47079635
- 第2回 台所をととのえる（準備）：https://www.nicovideo.jp/watch/sm47113556
- 第3回 最初の 1 本を作る：https://www.nicovideo.jp/watch/sm47079714
- 第4回 前編 見た目と音をそろえる：https://www.nicovideo.jp/watch/sm47079726
- 第4回 後編 開いたまま直す：https://www.nicovideo.jp/watch/sm47079731
- 第5回 公開する：https://www.nicovideo.jp/watch/sm47079740

番外編（5本）では、下の「作品の例」の「風と石碑のうた」を例に、物語の動画の作り方を紹介しています。

- 番外編 第1回 物語を台本にする：https://www.nicovideo.jp/watch/sm47165248
- 番外編 第2回 声を選び、芝居をつける：https://www.nicovideo.jp/watch/sm47165266
- 番外編 第3回 見せ方を決める（演出と絵）：https://www.nicovideo.jp/watch/sm47165273
- 番外編 第4回 音をつけて、外に出す：https://www.nicovideo.jp/watch/sm47165279
- 番外編 第5回 仕組みを育てる：https://www.nicovideo.jp/watch/sm47165285

シリーズ：https://www.nicovideo.jp/series/586112

## ダウンロードと始め方

1. 右の「Releases」から、いちばん新しい `story2video_<日付>.zip` をダウンロードする
2. 展開して、中の **`START_HERE.md`** を読む（何も入っていない Windows の PC から、最初の 1 本を書き出すまでの手順です）

前の版を使っている人は、新しいフォルダに展開し、作品フォルダ（`system\productions\<作品>`）を写してから組み立て直してください。

## 作品の例

本格的な作品の例（ADV 風の 1 話。台本・演出・演技の指示・素材の台帳・絵）を、本体とは別のリリースで配っています。

- 「風と石碑のうた」（sekihi）… 完成した動画: https://www.nicovideo.jp/watch/sm47149755

1. 先に本体（`story2video_<日付>.zip`）を展開して、START_HERE.md の 6 まで済ませる
2. Releases から `story2video_example_<作品>_<日付>.zip` をダウンロードし、本体を展開したフォルダ（START_HERE.md がある所）に、そのまま展開して重ねる
3. 中の `README_example_<作品>.md` のとおりに組み立てる

例には、他人の権利の素材（楽曲・BGM・効果音など）は入っていません。無いまま組み立てられ、その音は鳴りません（入手先は README_example の表）。
例は、それに合う版以降の本体と組み合わせて使ってください（例のリリースノートに書いてあります）。

**例の使い方の条件**（本体の MIT ライセンスは例には及びません）

- 原案の楽曲など、元の作者に権利が及ぶ部分は、その作者のガイドラインに従ってください（例の README に書いてあります）
- sorikkc に帰属する部分（物語の構成・台本・演出・自分で作った絵など）は、改変・再配布・商用を含めて自由に使ってかまいません
- よろしければ「sorikkc の作品をもとにしています」と書いていただけると嬉しいです（義務ではありません）

## 必要なもの

- Windows 10 / 11（64 ビット）
- Claude のアカウントと Claude デスクトップアプリ（パソコンのフォルダを読み書きするには、有料のプラン（Pro 以上）が要ります）
- AI MIRAI / Aul2MIRAI（vramwiz 氏）… AviUtl2 を外から操作するプラグイン。**この包みに同梱しています**（下の「AI MIRAI の同梱について」）
- 次の無料のソフト（この包みには入っていません。それぞれの配布元から入れます。手順は START_HERE.md）
  - AviUtl2（KENくん 氏）と AviUtl2カタログ
  - VOICEVOX（ヒホ 氏）
  - Python 3.10 以上（パッケージ requests・pillow・psd-tools。絵の仕上げの道具は numpy も使います（psd-tools と一緒に入ります））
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
作品の例の扱いは、上の「作品の例」の条件に従います。

## おことわり

個人で作った仕組みです。Anthropic・AviUtl2・VOICEVOX・各プラグインや各キャラクターの公式とは関係ありません。

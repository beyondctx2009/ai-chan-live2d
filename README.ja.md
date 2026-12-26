# AIちゃん Live2D：モデル・キャラ設定・ボイス

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · **日本語**

4人の AIちゃんの二次創作 Live2D モデルです。**VTube Studio** に入れるだけで使えます。それぞれにキャラ設定、26種類のモーション、ボイス39本が付いています。ボイスは日本語、英語、中国語の3言語で、口の動きも合わせてあります。配信にも動画制作にもどうぞ。

[**オンライン試聴ページを開く**](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja)と、デモ動画の視聴と全セリフの再生ができます。

| **GPTちゃん · 白龍** | **DeepSeekちゃん · クジラメイド** |
| :---: | :---: |
| [![GPTちゃん · 白龍 アニメーションプレビュー](docs/media/gpt.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#gpt) | [![DeepSeekちゃん · クジラメイド アニメーションプレビュー](docs/media/deepseek.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#deepseek) |
| 何でも少しずつ知っている白龍のお姉さん。いつでもしっかり受け止めてくれる。 | 口は強気、心はやさしいクジラのメイド。動力源は白いごはん。 |
| [キャラ設定](characters/gpt/README.ja.md) · [デモ動画](https://beyondctx2009.github.io/ai-chan-live2d/media/gpt-ja.mp4) · [試聴](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#gpt) · [モデルをダウンロード](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/GPT-WhiteDragonPearl-v3.7.zip) | [キャラ設定](characters/deepseek/README.ja.md) · [デモ動画](https://beyondctx2009.github.io/ai-chan-live2d/media/deepseek-ja.mp4) · [試聴](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#deepseek) · [モデルをダウンロード](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/DeepSeek-WhaleMaidV2-v3.1.1.zip) |

| **Geminiちゃん · 星ねこ** | **Claudeちゃん · お嬢様** |
| :---: | :---: |
| [![Geminiちゃん · 星ねこ アニメーションプレビュー](docs/media/gemini.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#gemini) | [![Claudeちゃん · お嬢様 アニメーションプレビュー](docs/media/claude.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#claude) |
| 左右で瞳の色が違う元気いっぱいの星ねこ。褒めるときは全力。 | 本を抱えたお嬢様。礼儀正しいけれど、たまに素が出る。 |
| [キャラ設定](characters/gemini/README.ja.md) · [デモ動画](https://beyondctx2009.github.io/ai-chan-live2d/media/gemini-ja.mp4) · [試聴](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#gemini) · [モデルをダウンロード](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Gemini-StarCatV23-v3.1.zip) | [キャラ設定](characters/claude/README.ja.md) · [デモ動画](https://beyondctx2009.github.io/ai-chan-live2d/media/claude-ja.mp4) · [試聴](https://beyondctx2009.github.io/ai-chan-live2d/?lang=ja#claude) · [モデルをダウンロード](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Claude-LadyClaudeV23-v3.1.zip) |

## 収録内容

| 内容 | 説明 | 場所 |
| --- | --- | --- |
| Live2D モデル | 1人につき ZIP 1つ。4096 テクスチャ、物理演算、表情10種、モーション、ボイス、ホットキー入り | [Releases](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |
| キャラ設定 | 外見、性格、話し方、好み、ネタの由来、声の設計。4言語対応 | [characters](characters) |
| モーション | 26種類。「動きのみ」の版と、日本語・英語・中国語に口の動きを合わせた3版（サブフォルダー `ja`、`en`、`zh`）で、計416個の `.motion3.json` | [motions](motions) |
| ボイス | 1人39本を日本語、英語、中国語で収録し、計468本。1人につき4〜5種類の別案の声も、3言語のサンプルつき。MP3 はリポジトリ内、48 kHz WAV は Releases | [docs/audio](docs/audio)<br>WAV：[日本語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) · [英語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) · [中国語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip) |
| セリフ対訳 | 4言語の CSV | 各キャラのフォルダーの `lines.csv` |
| デモ動画 | 1人約100秒。26種類のモーションをすべてボイスつきで収録。言語ごとに1本ずつ | [docs/media](docs/media) · [1080p](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |

## 使い方

1. 上の表からモデルをダウンロードして解凍します。フォルダーが1つできます。
2. フォルダーごと `VTube Studio_Data/StreamingAssets/Live2DModels` に入れます。VTube Studio のモデル読み込みボタンからも、この場所を開けます。
3. VTube Studio を再起動してモデルを選びます。
4. 手のジェスチャーを使うには、カメラのトラッキングを「顔と手」に設定します。OK サインで指ハート、両手で三角を作ると合掌になります。

## 日本語・英語ボイスへの切り替え

モデルには中国語のボイスが入っています。切り替えるには、[日本語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-ja.zip)または[英語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-en.zip)の差し替えファイルをダウンロードして解凍し、使うキャラのフォルダーを `Live2DModels` にコピーして上書きします。ホットキーは変わりません。元に戻すときは[中国語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-zh.zip)のファイルを使ってください。

## ホットキー

4人とも同じキーで、VTube Studio で変更できます。Ctrl と Shift は左側のキーを使ってください。

- `Ctrl + Alt + 文字`：動きのみ。口はカメラやマイクに追従するので、自分で話すときに向いています。
- `Shift + Alt + 文字`：動きとボイス。口の動きも合っているので、動画の収録に向いています。
- `1`〜`7`：笑顔、悲しい、怒り、驚き、照れ、眠い、どんより。`8`：表情をリセット。
- `9`、`0`：うなずく、首を振る。`F1`：紹介モーション。`F2`、`F3`：左手、右手の指ハート。`F4`：合掌。

| モーション | キー | モーション | キー |
| --- | :---: | --- | :---: |
| あいさつ | `W` | 1・2・3 | `C` |
| さようなら | `G` | ダメ | `N` |
| 拍手 | `B` | OK | `K` |
| お願い | `P` | ピース | `V` |
| ハート | `H` | 聞いている | `E` |
| 大笑い | `L` | 探しもの | `R` |
| びっくり | `S` | ゆらゆら | `J` |
| やったー | `U` | 照れ | `Y` |
| 応援 | `F` | 悲しい | `D` |
| 考え中 | `Q` | 怒り | `A` |
| ひらめき | `I` | ため息 | `X` |
| 説明 | `T` | 居眠り | `Z` |
| 紹介 | `O` | 決めポーズ | `M` |

## モーションやボイスだけを使う

- **動画編集**：WAV パック（[日本語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip)、[英語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip)、[中国語](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip)）に、4人の全セリフと一覧が入っています。
- **ほかのモデル**：頭、体、目、眉は Cubism の標準パラメータなので、多くのモデルで動きます。手はこの4モデル独自のパラメータ（`ParamHandUpL` など）を使うため、それがないモデルでは動きません。
- **待機ループ**：説明、聞いている、ゆらゆら、居眠りの「動きのみ」版は継ぎ目なくループするので、待機アニメーションに使えます。

## 制限事項

- 正面向きの上半身モデルです。手は手のひら側だけで、手の甲はありません。顔に触れる、物を持つ、両手で大きなハートを作ることはできません。
- Claudeちゃんはふだん本を抱えており、両手を使うのは拍手とお願いだけです。
- 日本語と英語のボイスは、長さ、速さ、音量、声質をプログラムで確認しただけで、読みを1本ずつ確かめてはいません。読み間違いを見つけたら [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues) で教えてください。
- モーション、物理演算、メッシュはオフラインのシミュレーションで確認しました。この版のすべての機能をカメラで試したわけではありません。問題があれば [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues) へお願いします。
- 編集用の PSD と `.cmo3` は含まれていません。

## ライセンス

**非商用であれば、無料で使用・改変・共有できます。**

| 内容 | ライセンス |
| --- | --- |
| モデル、キャラ設定、セリフ、ボイス、動画、画像 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ja)：表示・非営利・継承 |
| モーションファイル（`motions/`）と試聴ページのコード | MIT |

- キャラクターイラストの原作者は [ZipZipPipe](https://space.bilibili.com/4168597) さんです。DeepSeekちゃんの原型は上善无形さんの[溟月](https://b23.tv/Kn7yvnF)です。使用する際はクレジットを残してください。
- 上の表は私たちが制作した部分だけを対象とし、イラストに関する原作者の許諾に代わるものではありません。詳しくは [CREDITS.md](CREDITS.md) をご覧ください。
- ボイスは Qwen3-TTS で文章の説明から作った **AI 合成音声**です。実在の人物や声優を模したものではありません。公開する際は AI 合成であることを明記してください。
- 二次創作であり、OpenAI、DeepSeek、Google、Anthropic とは関係がなく、公認も受けていません。
- 原作者の方で問題があると感じられた場合は、Issue でお知らせください。すみやかに対応します。

## 謝辞

キャラクターを生み出した [ZipZipPipe](https://space.bilibili.com/4168597) さんと上善无形さん、原画をまとめた [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)、音声モデルの [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)、そして [PhotoCraft](https://github.com/storytold/photocraft) と [PSD2Live](https://github.com/tsunehimatoi/psd2live) に感謝します。自分でモデルを作りたい方は [live2D-creator](https://github.com/beyondctx2009/live2D-creator) をどうぞ。

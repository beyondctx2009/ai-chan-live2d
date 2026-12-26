# AI 娘 Live2D：模型、人設與配音包

[简体中文](README.md) · **繁體中文** · [English](README.en.md) · [日本語](README.ja.md)

四位 AI 娘的同人 Live2D 模型，裝進 **VTube Studio** 就能用。每位都有人設、26 個動作和 39 句配音。配音有中文、英文、日文三種，嘴型都已對好，適合直播，也適合剪影片。

**[打開線上試聽頁](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW)**，可以看示範影片，點一下就能聽每一句台詞。

| **GPT 娘 · 白龍** | **DeepSeek 娘 · 鯨魚女僕** |
| :---: | :---: |
| [![GPT 娘 · 白龍 動態預覽](docs/media/gpt.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#gpt) | [![DeepSeek 娘 · 鯨魚女僕 動態預覽](docs/media/deepseek.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#deepseek) |
| 什麼都懂一點的白龍大姐姐，會穩穩地接住你。 | 嘴硬心軟的鯨魚女僕，白飯是最重要的能源。 |
| [人設](characters/gpt/README.zh-TW.md) · [示範影片](https://beyondctx2009.github.io/ai-chan-live2d/media/gpt-zh-TW.mp4) · [試聽](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#gpt) · [下載模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/GPT-WhiteDragonPearl-v3.7.zip) | [人設](characters/deepseek/README.zh-TW.md) · [示範影片](https://beyondctx2009.github.io/ai-chan-live2d/media/deepseek-zh-TW.mp4) · [試聽](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#deepseek) · [下載模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/DeepSeek-WhaleMaidV2-v3.1.1.zip) |

| **Gemini 娘 · 星星貓** | **Claude 娘 · 大小姐** |
| :---: | :---: |
| [![Gemini 娘 · 星星貓 動態預覽](docs/media/gemini.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#gemini) | [![Claude 娘 · 大小姐 動態預覽](docs/media/claude.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#claude) |
| 元氣滿滿的異色瞳星星貓，誇起人來毫不手軟。 | 抱著書的大小姐，彬彬有禮，偶爾失態。 |
| [人設](characters/gemini/README.zh-TW.md) · [示範影片](https://beyondctx2009.github.io/ai-chan-live2d/media/gemini-zh-TW.mp4) · [試聽](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#gemini) · [下載模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Gemini-StarCatV23-v3.1.zip) | [人設](characters/claude/README.zh-TW.md) · [示範影片](https://beyondctx2009.github.io/ai-chan-live2d/media/claude-zh-TW.mp4) · [試聽](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-TW#claude) · [下載模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Claude-LadyClaudeV23-v3.1.zip) |

## 裡面有什麼

| 內容 | 說明 | 位置 |
| --- | --- | --- |
| Live2D 模型 | 每位一個壓縮檔，含 4096 貼圖、物理、10 個表情、動作、配音與快捷鍵 | [Releases](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |
| 人設 | 外觀、性格、說話方式、喜好、梗的由來、聲音設定，四種語言 | [characters](characters) |
| 動作 | 26 個動作，每個有「只做動作」的一版，以及對好中文、英文、日文嘴型的三版（在 `zh`、`en`、`ja` 子資料夾），共 416 個 `.motion3.json` | [motions](motions) |
| 配音 | 每位 39 句，中文、英文、日文各錄一遍，共 468 句。另附每位 4 到 5 個備選聲音的樣本，同樣有三種語言。MP3 在倉庫裡，48 kHz WAV 在 Releases | [docs/audio](docs/audio)<br>WAV：[中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip) · [英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) · [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) |
| 台詞對照 | 四種語言的 CSV | 見各角色資料夾的 `lines.csv` |
| 示範影片 | 每位約 100 秒，26 個動作和配音全部演一遍。簡中、繁中、英文、日文各一支 | [docs/media](docs/media) · [1080p](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |

## 快速開始

1. 從上面的表格下載模型，解壓縮後會得到一個資料夾。
2. 把整個資料夾放進 VTube Studio 的 `VTube Studio_Data/StreamingAssets/Live2DModels`。在 VTube Studio 裡點「匯入模型」，也能直接打開這個位置。
3. 重新打開 VTube Studio，選擇模型。
4. 想用手勢，請把攝影機的追蹤類型設為「人臉及手部追蹤」。對鏡頭比 OK 會變成手指愛心，雙手比三角形會變成合掌。

## 換成英文或日文配音

模型包裡預設是中文配音。想換語言，請下載 [英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-en.zip) 或 [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-ja.zip) 替換包，解壓縮後把對應的角色資料夾複製到 `Live2DModels`，選擇「取代」。快捷鍵不變。要換回來，用 [中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-zh.zip) 替換包。

## 快捷鍵

四位的按鍵相同，都可以在 VTube Studio 裡改。Ctrl 和 Shift 用鍵盤左邊的。

- `Ctrl + Alt + 字母`：只做動作，嘴巴仍跟著你的鏡頭或麥克風，適合自己講話。
- `Shift + Alt + 字母`：動作加配音，嘴型已對好，適合錄影片。
- `1`–`7`：微笑、難過、生氣、驚訝、害羞、睏倦、陰沉。`8`：重設表情。
- `9`、`0`：點頭、搖頭。`F1`：播放展示。`F2`、`F3`：左手、右手比愛心。`F4`：合掌。

| 動作 | 字母 | 動作 | 字母 |
| --- | :---: | --- | :---: |
| 打招呼 | `W` | 數一二三 | `C` |
| 再見 | `G` | 不行 | `N` |
| 拍手稱讚 | `B` | 沒問題 | `K` |
| 合掌拜託 | `P` | 比耶 | `V` |
| 比愛心 | `H` | 聆聽 | `E` |
| 大笑 | `L` | 找東西 | `R` |
| 驚訝 | `S` | 搖擺 | `J` |
| 歡呼 | `U` | 害羞 | `Y` |
| 加油 | `F` | 難過 | `D` |
| 思考 | `Q` | 生氣 | `A` |
| 想到了 | `I` | 嘆氣 | `X` |
| 說明 | `T` | 打瞌睡 | `Z` |
| 介紹 | `O` | 招牌動作 | `M` |

## 只想用動作或配音

- **剪影片**：下載 [中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip)、[英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) 或 [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) 的 WAV 壓縮檔，裡面有四位的全部台詞和台詞表。
- **用在別的模型**：頭、身體、眼睛、眉毛用的是 Cubism 標準參數，大多數模型都能動。手部用了這四個模型自己的參數（例如 `ParamHandUpL`），別的模型沒有這些參數時，手不會動。
- **待機循環**：說明、聆聽、搖擺、打瞌睡這四個「只做動作」的檔案頭尾相接，可以設成待機動畫。

## 已知限制

- 都是正面半身模型。手只有掌心，沒有手背，也不能碰臉、拿東西，或雙手合成一個大愛心。
- Claude 娘平常抱著書，只有拍手和合掌會用到兩隻手。
- 英文和日文配音只用程式檢查過長度、語速、音量和音色，沒有逐句核對讀音，可能有個別字唸得不準。發現了請提 [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues)。
- 動作、物理和網格用離線模擬檢查過，這一版還沒有逐項用攝影機實測。遇到問題請提 [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues)。
- 沒有附上可編輯的 PSD 和 `.cmo3` 工程。

## 授權

**可以免費使用、修改和分享，不可商用。**

| 內容 | 授權 |
| --- | --- |
| 模型、人設、台詞、配音、影片和圖片 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hant)：姓名標示、非商業性、相同方式分享 |
| 動作檔（`motions/`）和試聽頁程式碼 | MIT |

- 角色插畫的原作者是 [ZipZipPipe](https://space.bilibili.com/4168597)，DeepSeek 娘的原型是上善无形的[溟月](https://b23.tv/Kn7yvnF)。使用時請保留他們的署名。
- 上表只涵蓋我們自己製作的部分，不能代替原作者對插畫的授權。詳情見 [CREDITS.md](CREDITS.md)。
- 配音是 **AI 合成語音**，由 Qwen3-TTS 依文字描述設計，沒有模仿任何真人或聲優。公開使用時請註明是 AI 合成。
- 這是同人作品，與 OpenAI、DeepSeek、Google、Anthropic 沒有關係，也沒有得到它們的認可。
- 原作者如果覺得有不妥之處，請提 Issue，我們會盡快處理。

## 致謝

感謝 [ZipZipPipe](https://space.bilibili.com/4168597) 和上善无形的創作、[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) 整理的原圖、[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) 的語音模型，以及 [PhotoCraft](https://github.com/storytold/photocraft) 和 [PSD2Live](https://github.com/tsunehimatoi/psd2live)。想自己做模型，可以看 [live2D-creator](https://github.com/beyondctx2009/live2D-creator)。

# AI 娘 Live2D：模型、人设与配音包

**简体中文** · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md)

四位 AI 娘的同人 Live2D 模型，装进 **VTube Studio** 就能用。每位都有人设、26 个动作和 39 句配音。配音有中文、英文、日文三种，嘴型都已对好，适合直播，也适合剪视频。

**[打开在线试听页](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN)**，可以看演示视频，点一下就能听每一句台词。

| **GPT 娘 · 白龙** | **DeepSeek 娘 · 鲸鱼女仆** |
| :---: | :---: |
| [![GPT 娘 · 白龙 动态预览](docs/media/gpt.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#gpt) | [![DeepSeek 娘 · 鲸鱼女仆 动态预览](docs/media/deepseek.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#deepseek) |
| 什么都懂一点的白龙大姐姐，会稳稳地接住你。 | 嘴硬心软的鲸鱼女仆，白饭是最重要的能源。 |
| [人设](characters/gpt/README.md) · [演示视频](https://beyondctx2009.github.io/ai-chan-live2d/media/gpt-zh-CN.mp4) · [试听](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#gpt) · [下载模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/GPT-WhiteDragonPearl-v3.7.zip) | [人设](characters/deepseek/README.md) · [演示视频](https://beyondctx2009.github.io/ai-chan-live2d/media/deepseek-zh-CN.mp4) · [试听](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#deepseek) · [下载模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/DeepSeek-WhaleMaidV2-v3.1.1.zip) |

| **Gemini 娘 · 星星猫** | **Claude 娘 · 大小姐** |
| :---: | :---: |
| [![Gemini 娘 · 星星猫 动态预览](docs/media/gemini.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#gemini) | [![Claude 娘 · 大小姐 动态预览](docs/media/claude.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#claude) |
| 元气满满的异色瞳星星猫，夸起人来毫不手软。 | 抱着书的大小姐，彬彬有礼，偶尔失态。 |
| [人设](characters/gemini/README.md) · [演示视频](https://beyondctx2009.github.io/ai-chan-live2d/media/gemini-zh-CN.mp4) · [试听](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#gemini) · [下载模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Gemini-StarCatV23-v3.1.zip) | [人设](characters/claude/README.md) · [演示视频](https://beyondctx2009.github.io/ai-chan-live2d/media/claude-zh-CN.mp4) · [试听](https://beyondctx2009.github.io/ai-chan-live2d/?lang=zh-CN#claude) · [下载模型](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Claude-LadyClaudeV23-v3.1.zip) |

## 里面有什么

| 内容 | 说明 | 位置 |
| --- | --- | --- |
| Live2D 模型 | 每位一个压缩包，含 4096 贴图、物理、10 个表情、动作、配音与快捷键 | [Releases](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |
| 人设 | 外观、性格、说话方式、喜好、梗的由来、声音设定，四种语言 | [characters](characters) |
| 动作 | 26 个动作，每个有“只做动作”的一版，以及对好中文、英文、日文嘴型的三版（在 `zh`、`en`、`ja` 子文件夹），共 416 个 `.motion3.json` | [motions](motions) |
| 配音 | 每位 39 句，中文、英文、日文各录一遍，共 468 句。另附每位 4 到 5 个备选声音的样本，同样有三种语言。MP3 在仓库里，48 kHz WAV 在 Releases | [docs/audio](docs/audio)<br>WAV：[中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip) · [英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) · [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) |
| 台词对照 | 四种语言的 CSV | 见各角色文件夹的 `lines.csv` |
| 演示视频 | 每位约 100 秒，26 个动作和配音全部演一遍。简中、繁中、英文、日文各一支 | [docs/media](docs/media) · [1080p](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |

## 快速开始

1. 从上面的表格下载模型，解压得到一个文件夹。
2. 把整个文件夹放进 VTube Studio 的 `VTube Studio_Data/StreamingAssets/Live2DModels`。在 VTube Studio 里点“导入模型”，也能直接打开这个位置。
3. 重新打开 VTube Studio，选择模型。
4. 想用手势，请把摄像头的追踪类型设为“人脸及手部追踪”。对镜头比 OK 会变成手指爱心，双手比三角形会变成合掌。

## 换成英文或日文配音

模型包里默认是中文配音。想换语言，请下载 [英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-en.zip) 或 [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-ja.zip) 替换包，解压后把对应的角色文件夹复制到 `Live2DModels`，选择“替换”。快捷键不变。要换回来，用 [中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-zh.zip) 替换包。

## 快捷键

四位的按键相同，都可以在 VTube Studio 里改。Ctrl 和 Shift 用键盘左边的。

- `Ctrl + Alt + 字母`：只做动作，嘴巴仍跟着你的摄像头或麦克风，适合自己讲话。
- `Shift + Alt + 字母`：动作加配音，嘴型已对好，适合录视频。
- `1`–`7`：微笑、难过、生气、惊讶、害羞、困倦、阴沉。`8`：重设表情。
- `9`、`0`：点头、摇头。`F1`：播放展示。`F2`、`F3`：左手、右手比心。`F4`：合掌。

| 动作 | 字母 | 动作 | 字母 |
| --- | :---: | --- | :---: |
| 打招呼 | `W` | 数一二三 | `C` |
| 再见 | `G` | 不行 | `N` |
| 拍手称赞 | `B` | 没问题 | `K` |
| 合掌拜托 | `P` | 比耶 | `V` |
| 比爱心 | `H` | 聆听 | `E` |
| 大笑 | `L` | 找东西 | `R` |
| 惊讶 | `S` | 摇摆 | `J` |
| 欢呼 | `U` | 害羞 | `Y` |
| 加油 | `F` | 难过 | `D` |
| 思考 | `Q` | 生气 | `A` |
| 想到了 | `I` | 叹气 | `X` |
| 说明 | `T` | 打瞌睡 | `Z` |
| 介绍 | `O` | 招牌动作 | `M` |

## 只想用动作或配音

- **剪视频**：下载 [中文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip)、[英文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) 或 [日文](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) 的 WAV 压缩包，里面有四位的全部台词和台词表。
- **用在别的模型**：头、身体、眼睛、眉毛用的是 Cubism 标准参数，大多数模型都能动。手部用了这四个模型自己的参数（例如 `ParamHandUpL`），别的模型没有这些参数时，手不会动。
- **待机循环**：说明、聆听、摇摆、打瞌睡这四个“只做动作”的文件首尾相接，可以设成待机动画。

## 已知限制

- 都是正面半身模型。手只有掌心，没有手背，也不能碰脸、拿东西，或双手合成一个大爱心。
- Claude 娘平时抱着书，只有拍手和合掌会用到两只手。
- 英文和日文配音只用程序检查过长度、语速、音量和音色，没有逐句核对读音，可能有个别字念得不准。发现了请提 [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues)。
- 动作、物理和网格用离线模拟检查过，这一版还没有逐项用摄像头实测。遇到问题请提 [Issue](https://github.com/beyondctx2009/ai-chan-live2d/issues)。
- 没有附上可编辑的 PSD 和 `.cmo3` 工程。

## 授权

**可以免费使用、修改和分享，不可商用。**

| 内容 | 授权 |
| --- | --- |
| 模型、人设、台词、配音、视频和图片 | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)：署名、非商业、相同方式共享 |
| 动作文件（`motions/`）和试听页代码 | MIT |

- 角色插画的原作者是 [ZipZipPipe](https://space.bilibili.com/4168597)，DeepSeek 娘的原型是上善无形的[溟月](https://b23.tv/Kn7yvnF)。使用时请保留他们的署名。
- 上表只涵盖我们自己制作的部分，不能代替原作者对插画的授权。详情见 [CREDITS.md](CREDITS.md)。
- 配音是 **AI 合成语音**，由 Qwen3-TTS 按文字描述设计，没有模仿任何真人或声优。公开使用时请注明是 AI 合成。
- 这是同人作品，与 OpenAI、DeepSeek、Google、Anthropic 没有关系，也没有得到它们的认可。
- 原作者如果觉得有不妥之处，请提 Issue，我们会尽快处理。

## 致谢

感谢 [ZipZipPipe](https://space.bilibili.com/4168597) 和上善无形的创作、[lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) 整理的原图、[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) 的语音模型，以及 [PhotoCraft](https://github.com/storytold/photocraft) 和 [PSD2Live](https://github.com/tsunehimatoi/psd2live)。想自己做模型，可以看 [live2D-creator](https://github.com/beyondctx2009/live2D-creator)。

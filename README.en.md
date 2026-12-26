# AI-chan Live2D: models, personas and voices

[简体中文](README.md) · [繁體中文](README.zh-TW.md) · **English** · [日本語](README.ja.md)

Fan-made Live2D models of four AI-chan characters, ready for **VTube Studio**. Each one comes with a persona, 26 motions and 39 voice lines in English, Japanese and Mandarin Chinese, all with matching lip sync. Use them for streams or in videos.

**[Open the online demo](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en)** to watch the demo films and play every line with one click.

| **GPT-chan · White Dragon** | **DeepSeek-chan · Whale Maid** |
| :---: | :---: |
| [![GPT-chan · White Dragon animated preview](docs/media/gpt.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#gpt) | [![DeepSeek-chan · Whale Maid animated preview](docs/media/deepseek.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#deepseek) |
| A white dragon who knows a little of everything, and will always catch you. | A sharp-tongued, soft-hearted whale maid who runs on white rice. |
| [Persona](characters/gpt/README.en.md) · [Demo film](https://beyondctx2009.github.io/ai-chan-live2d/media/gpt-en.mp4) · [Voices](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#gpt) · [Download model](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/GPT-WhiteDragonPearl-v3.7.zip) | [Persona](characters/deepseek/README.en.md) · [Demo film](https://beyondctx2009.github.io/ai-chan-live2d/media/deepseek-en.mp4) · [Voices](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#deepseek) · [Download model](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/DeepSeek-WhaleMaidV2-v3.1.1.zip) |

| **Gemini-chan · Star Cat** | **Claude-chan · The Lady** |
| :---: | :---: |
| [![Gemini-chan · Star Cat animated preview](docs/media/gemini.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#gemini) | [![Claude-chan · The Lady animated preview](docs/media/claude.webp)](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#claude) |
| A bubbly star cat with mismatched eyes and endless compliments. | A well-mannered lady with a book in her arms, and the occasional lapse. |
| [Persona](characters/gemini/README.en.md) · [Demo film](https://beyondctx2009.github.io/ai-chan-live2d/media/gemini-en.mp4) · [Voices](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#gemini) · [Download model](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Gemini-StarCatV23-v3.1.zip) | [Persona](characters/claude/README.en.md) · [Demo film](https://beyondctx2009.github.io/ai-chan-live2d/media/claude-en.mp4) · [Voices](https://beyondctx2009.github.io/ai-chan-live2d/?lang=en#claude) · [Download model](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/Claude-LadyClaudeV23-v3.1.zip) |

## What’s included

| Content | Details | Location |
| --- | --- | --- |
| Live2D models | One zip per character with 4096 textures, physics, 10 expressions, motions, voices and hotkeys | [Releases](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |
| Personas | Looks, personality, speech style, likes, origin of the jokes and voice design, in four languages | [characters](characters) |
| Motions | 26 motions, each in a silent version and three lip-synced versions (subfolders `en`, `ja` and `zh`), 416 `.motion3.json` files in total | [motions](motions) |
| Voices | 39 lines per character, each recorded in English, Japanese and Chinese, 468 in total. Samples of 4 to 5 alternative voices per character are included, also in three languages. MP3 in the repository, 48 kHz WAV in Releases | [docs/audio](docs/audio)<br>WAV: [English](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip) · [Japanese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) · [Chinese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip) |
| Line translations | CSV in four languages | `lines.csv` in each character’s folder |
| Demo films | About 100 seconds each, showing all 26 motions with voice. One film per language | [docs/media](docs/media) · [1080p](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest) |

## Quick start

1. Download a model from the table above and unzip it. You get one folder.
2. Move the whole folder into `VTube Studio_Data/StreamingAssets/Live2DModels`. The import button in VTube Studio opens this location for you.
3. Restart VTube Studio and select the model.
4. For hand gestures, set the camera tracking type to face and hand tracking. Show an OK sign for a finger heart, or form a triangle with both hands for joined palms.

## Switching the voices to English or Japanese

The models come with the Chinese voices. To switch, download the [English](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-en.zip) or [Japanese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-ja.zip) voice files, unzip them, copy the folders of the models you use into `Live2DModels` and replace the files. The hotkeys stay the same. To switch back, use the [Chinese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/vtube-studio-voice-zh.zip) files.

## Hotkeys

All four models share the same keys, and you can change them in VTube Studio. Use the left Ctrl and Shift keys.

- `Ctrl + Alt + letter`: motion only. The mouth keeps following your camera or microphone, so you can talk yourself.
- `Shift + Alt + letter`: motion with voice and lip sync, for recording videos.
- `1`–`7`: smile, sad, angry, surprised, shy, sleepy, gloomy. `8`: reset expressions.
- `9`, `0`: nod, shake head. `F1`: showcase. `F2`, `F3`: finger heart with the left or right hand. `F4`: joined palms.

| Motion | Key | Motion | Key |
| --- | :---: | --- | :---: |
| Greeting | `W` | Counting to three | `C` |
| Goodbye | `G` | Refusing | `N` |
| Applause | `B` | OK | `K` |
| Pleading | `P` | Peace sign | `V` |
| Heart | `H` | Listening | `E` |
| Laughing | `L` | Searching | `R` |
| Surprise | `S` | Swaying | `J` |
| Cheering | `U` | Shy | `Y` |
| Encouragement | `F` | Sad | `D` |
| Thinking | `Q` | Angry | `A` |
| Got an idea | `I` | Sigh | `X` |
| Explaining | `T` | Dozing off | `Z` |
| Presenting | `O` | Signature move | `M` |

## Using only the motions or voices

- **Video editing**: download the WAV pack in [English](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-en-wav.zip), [Japanese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-ja-wav.zip) or [Chinese](https://github.com/beyondctx2009/ai-chan-live2d/releases/latest/download/voices-zh-wav.zip), with all lines of the four characters and their text.
- **Other models**: head, body, eyes and brows use standard Cubism parameters, so they work on most models. Hands use parameters specific to these four models, such as `ParamHandUpL`, and stay still on models without them.
- **Idle loops**: the silent versions of Explaining, Listening, Swaying and Dozing off loop seamlessly and can serve as idle animations.

## Known limits

- The models are waist-up and face the front. Hands only show the palm. They can’t touch the face, hold objects or form a large two-handed heart.
- Claude-chan holds a book. Only Applause and Pleading use both of her hands.
- The English and Japanese voices were only checked by software for length, pace, volume and voice match. The pronunciation of each line was not verified, so a few words may sound off. Please report them in [Issues](https://github.com/beyondctx2009/ai-chan-live2d/issues).
- Motions, physics and meshes were checked in offline simulation. Not every feature of this version has been tested with a camera. Please report problems in [Issues](https://github.com/beyondctx2009/ai-chan-live2d/issues).
- Editable PSD and `.cmo3` project files are not included.

## License

**Free to use, modify and share for noncommercial purposes.**

| Content | License |
| --- | --- |
| Models, personas, lines, voices, films and images | [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): attribution, noncommercial, share alike |
| Motion files (`motions/`) and the code of the demo page | MIT |

- The character illustrations are by [ZipZipPipe](https://space.bilibili.com/4168597). DeepSeek-chan is based on [溟月 (Mingyue)](https://b23.tv/Kn7yvnF) by 上善无形. Please keep their credits.
- The table covers only what we made ourselves. It does not replace permission from the original artists for their illustrations. See [CREDITS.md](CREDITS.md).
- The voices are **AI-generated** with Qwen3-TTS from written descriptions. They don’t imitate any real person or voice actor. Please label them as AI-generated when you publish them.
- This is a fan work. It is not affiliated with or endorsed by OpenAI, DeepSeek, Google or Anthropic.
- If you are one of the original artists and have concerns, please open an issue and we will act promptly.

## Thanks

Thanks to [ZipZipPipe](https://space.bilibili.com/4168597) and 上善无形 for the characters, [lmy414/ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) for collecting the artwork, [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) for the voice model, and [PhotoCraft](https://github.com/storytold/photocraft) and [PSD2Live](https://github.com/tsunehimatoi/psd2live). To make your own model, see [live2D-creator](https://github.com/beyondctx2009/live2D-creator).

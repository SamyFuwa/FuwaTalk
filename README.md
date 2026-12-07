<p align="center"><a href="https://www.youtube.com/watch?v=i0Aq0KlOXI4"><img src="media/youtube_en.jpg" alt="FuwaTalk VR, a free voice translator for VRChat" width="820"></a></p>

<h1 align="center">FuwaTalk VR</h1>

<p align="center">
  <a href="https://github.com/SamyFuwa/FuwaTalk/releases/latest"><img src="https://img.shields.io/github/v/release/SamyFuwa/FuwaTalk?label=Download&style=for-the-badge&color=f6a6d8" alt="Download"></a>
  <a href="https://discord.gg/5HaqH2f7jj"><img src="https://img.shields.io/badge/Discord-join-8aa8ff?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://ko-fi.com/lucyloverkiss"><img src="https://img.shields.io/badge/Ko--fi-support-ff8fb1?style=for-the-badge&logo=kofi&logoColor=white" alt="Ko-fi"></a>
</p>

<p align="center"><b>English</b> | <a href="README.ja.md">日本語</a></p>

Voice translator and anime-style subtitles for VRChat. The translation runs on your own PC.

- **You → them:** you speak, and your translation appears in your VRChat chatbox. It can also be spoken aloud with a synthetic voice.
- **Them → you:** what people say near you appears as translated subtitles, in your headset or on your screen.

> **Free for everyone.** FuwaTalk is a personal, non-commercial project made by Samy in her free time. No key needed.
> If it helps you, you can support it on **[Ko-fi](https://ko-fi.com/lucyloverkiss)** 💗 (my commissions are open there too).

<p align="center"><img src="media/preview.gif" alt="Anime-style subtitles in VRChat" width="640"><br>
<a href="https://www.youtube.com/watch?v=i0Aq0KlOXI4"><b>▶ Watch the trailer on YouTube</b></a></p>

## See it in action

| | |
|:---:|:---:|
| <img src="media/subtitles.jpg" alt="Anime-style subtitles" width="400"><br>**Subtitles in your headset**, a colour for each voice | <img src="media/voice.jpg" alt="Natural voice" width="400"><br>**A natural voice** says your translation out loud |
| <img src="media/typing.jpg" alt="Typing mode" width="400"><br>**Can't speak? Just type.** It's said for you, translated | <img src="media/vr.jpg" alt="Wrist menu and Lens" width="400"><br>**Built for VR:** wrist menu and a Lens for signs |

<p align="center"><img src="media/wrist_menu.png" alt="FuwaTalk wrist menu in VR" width="420">&nbsp;&nbsp;<img src="media/desktop_subtitles.png" alt="Subtitles on desktop" width="420"><br>
<sub>The wrist menu in VR · subtitles on your screen when you play on desktop</sub></p>

## Before you download

- **Languages it can translate right now:** English, Spanish, Japanese, French, Portuguese, Italian, German, Korean, Chinese and Russian.
- **The app comes in English by default.** At the start of the installer you can choose English, Español or 日本語, and you can change it later with the selector at the bottom left of the app.
- Windows 10 (version 2004) or later, 64-bit.
- An NVIDIA graphics card is recommended. AMD and Intel cards use DirectML, which has not been tested on a real AMD card yet. It also works without a graphics card, but slowly.
- Between about 1 and 7 GB of AI models are downloaded once, depending on the performance mode you choose.

## Install

1. Open [Releases](../../releases/latest) and download `FuwaTalk-X.Y.Z-setup.exe`. You do not need the `actualizacion` file: the app uses it to update itself.
2. Open it and answer a few questions:
   - Man or woman: chooses the type of synthetic voice.
   - Age: under 18 turns the swear-word filter on. You can switch it at any time.
   - Your native language, and the language to translate into.
   - The performance mode. The one recommended for your PC is marked.
   - Whether to install VB-Cable, needed only for the synthetic voice.
3. The first time it opens, the app downloads what you chose.

If it is already installed, opening the installer again lets you update or repair it, change your answers, or uninstall it.

## Set up VRChat (once)

1. Turn on OSC: radial menu → *Options* → *OSC* → *Enabled*.
2. Only if you want others to hear your translation: *Settings* → *Audio* → *Microphone* → **CABLE Output (VB-Audio Virtual Cable)**. Without the synthetic voice, keep your usual microphone.

While FuwaTalk is open it also passes your real voice to that cable, unless the synthetic voice is on. **If VRChat uses the cable and you close the app, choose your normal microphone again**, or nobody will hear you.

## What it can do

### Translate your voice
- Speak normally. When you finish a sentence, the translation is sent to the **chatbox**, between thin corners (｢Hello everyone!｣) and with a typing indicator.
- Long texts are split into pages. You can set the symbols around it, the time per page, the notification sound, and whether to add the original text.
- Choose what you speak and the language to translate to, and swap them with one button.
- Optional push-to-talk. If you are muted in VRChat, nothing is translated or spoken, unless you turn on **Translate while muted**: then what you say goes to the chatbox without voice.

### Synthetic voice (TTS)
- **On:** people in VRChat hear only the synthetic voice speaking your translation.
- **Off:** people hear your real voice, and your translation goes to the chatbox.
- Female and male voices in English, Spanish, Japanese, Portuguese, Italian and Chinese. French has a female voice only. German, Korean and Russian have no voice: others read it in the chatbox.
- Pick a voice per language and preview it. Adjust speed and volume, and optionally listen to yourself.
- **Review first**: nothing is spoken until you confirm it.

### Subtitles for other people
- **In VR:** a SteamVR overlay. You can adjust its distance, height, width and how it follows your head.
- **On desktop:** over the VRChat window. By default this is automatic when there is no VR.
- **One person**: subtitles only the person you are talking to. You can lock onto a voice.
- **Group (by colour)**: several voices at once, each with its own colour.
- **Who gets subtitles:** a slider from everyone to only the person next to you.
- If someone speaks for a long time, the subtitle appears in parts while they talk.
- Adjustable size, outline, opacity, dark background, number of lines and time on screen.

VRChat does not share player positions, so closeness is *estimated* from volume, direction and the sound of each voice. It can be wrong, and two people talking at exactly the same time may get mixed.

### Lens *(VRChat on desktop)*
- Press `Ctrl+Alt+G`, drag a box over a sign or menu (or press Enter for the whole screen) and the translation appears on top. It only works when you call it.
- Optional download of about 31 MB. Not available inside the headset yet; it does not read Korean or Russian.

### Typing mode
- Type instead of speaking. Your text is translated (or not), spoken, and sent to the chatbox.
- In VR it opens the SteamVR keyboard. On desktop, a small box appears over VRChat.
- It can silence your real microphone while it is on.

### Swear-word filter *(No swearing)*
- `****` in the chatbox and subtitles, and a beep in the synthetic voice. You can add your own words.
- It does **not** cover your real voice or other people's voices.

### Privacy
- Speech recognition, translation and the synthetic voice run on your PC. Your audio and text are not sent to any translation service.
- The app uses the internet to download models and VB-Cable, and to ask GitHub for new versions and the list of cancelled keys. The translation you send to the chatbox goes to VRChat, as usual.
- **History** is saved only on your PC, for 30 days by default. You can search it, export it, delete it or turn it off.
- **Private mode**: what other people say is not saved to your disk.

### Other features
- **Glossary:** words that are never translated, and your own corrections.
- **Global hotkeys:** they work inside the game and you can change them.
- **SteamVR:** can open with SteamVR and start translating by itself.
- **Pause:** frees the video memory. You can turn this off.
- **Discord:** your friends see that you use FuwaTalk, with the logo and how long you have been using it. Never what you say. You can turn it off.
- **Updates:** tells you when there is a new version and asks before installing it. If a download is cut off, it continues where it stopped.

## Screenshots

<details open>
<summary>The app (click a picture to see it full size)</summary>

| | |
|:---:|:---:|
| <img src="media/app_home.png" alt="Home" width="420"><br>Home | <img src="media/app_speak.png" alt="Speak and type" width="420"><br>Speak and type |
| <img src="media/app_voice.png" alt="Voice (TTS)" width="420"><br>Voice (TTS) | <img src="media/app_subtitles.png" alt="Subtitles" width="420"><br>Subtitles |
| <img src="media/app_lens.png" alt="Lens" width="420"><br>Lens | <img src="media/app_settings.png" alt="Settings" width="420"><br>Settings |

</details>

## Hotkeys

| Keys | Action |
|---|---|
| `Ctrl+Alt+T` | Pause / resume |
| `Ctrl+Alt+L` | Lock / unlock the person you are talking to |
| `Ctrl+Alt+Enter` | Speak the pending translation (Review first) |
| `Ctrl+Alt+Space` | Push-to-talk, if you turned it on |
| `Ctrl+Alt+K` | Type a message |
| `Ctrl+Alt+G` | Lens |

## Performance modes

| Mode | Video memory (NVIDIA) | Model download | Result |
|---|---|---|---|
| *Balanced* | about 3 GB | about 5 GB | Natural translation. Runs well on most gaming PCs |
| *Best quality* | about 4.3 GB | about 6.6 GB | The most accurate: understands jokes and expressions better. For cards with 16 GB or more |
| *Lite* (only shown if your PC needs it) | under 1 GB, or no graphics card | about 1.3 GB | Very light. More literal, sometimes wrong |

The one that suits your PC best is marked. If the game stutters, choose a lighter one in *Settings → Performance mode*.

## If something goes wrong

| Problem | Try this |
|---|---|
| Nothing in the chatbox | Turn OSC off and on in VRChat (radial menu → Options → OSC), or restart VRChat, and send a test message from the *Chatbox* page. Check that you are not muted |
| Others cannot hear the synthetic voice | VRChat's microphone must be `CABLE Output`, and *TTS voice* must be on |
| Others cannot hear you | Keep FuwaTalk open, or go back to your normal microphone |
| No subtitles in VR | Open SteamVR and check *Subtitles → In the headset* |
| No subtitles on desktop | Set *Subtitles → On the screen* to *Always*, and use a windowed or borderless game |
| It translates noise or distant voices | Move the subtitles slider to the right |
| Sentences are cut too early | Raise *Speak and type → Pause that ends a sentence* |

Automatic translation makes mistakes. Do not rely on it for anything important.

## Support

FuwaTalk is free. If it helps you talk with people from other countries, a small donation on **[Ko-fi](https://ko-fi.com/lucyloverkiss)** helps me keep improving it. Thank you! 💗

## Credits

Built with Whisper (faster-whisper), NLLB-200, Gemma 4 QAT (Google, GGUF by Unsloth), PP-OCR, Kokoro, eSpeak NG, llama.cpp, PySide6 (Qt) and VB-CABLE. Each one belongs to its authors and has its own licence.

FuwaTalk is an unofficial project. It is not affiliated with or endorsed by VRChat, Valve, VB-Audio or the projects above.

<p align="center">
  <img src="assets/banner-en.png" alt="Smart Switcher: smart keyboard layout switcher for Windows, a free alternative to Punto Switcher" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases/latest"><img src="https://img.shields.io/badge/Download_for_Windows-1c1c1c?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows"></a>
</p>

<p align="center">
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases/latest"><img src="https://img.shields.io/github/v/release/dyukovdan/smart-switcher-releases?label=version&color=2c2c2c" alt="Latest version"></a>
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases"><img src="https://img.shields.io/github/downloads/dyukovdan/smart-switcher-releases/total?label=downloads&color=2c2c2c" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2c2c2c" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free-2c2c2c" alt="Free">
</p>

<p align="center"><a href="README.md">Русский</a> · <b>English</b></p>

# Smart Switcher — smart keyboard layout switcher for Windows

**Smart Switcher** fixes text typed in the wrong keyboard layout (`ghbdtn` → `привет`, `руддщ` → `hello`) and fixes typos, automatically.
It is a free alternative to Punto Switcher that looks at context, not at a single word: the sentence, the app and the specific chat.
That is why it does not turn `KPI` into `ЛЗШ`, leaves passwords, logins and terminal commands alone, and remembers every time you correct it.

It is built for people who type in two alphabets, such as English plus Russian, Ukrainian or Hebrew, and forget to switch the layout.

<p align="center">
  <img src="assets/demo-en.gif" alt="Smart Switcher in action: ghbdtn becomes привет, KPI stays KPI, the typo recieve becomes receive, the Pause key undoes a fix" width="760">
</p>

## Why another layout switcher

Classic switchers decide word by word, so they keep making the same mistakes. Smart Switcher is designed around those complaints.

| What annoys people in classic switchers | What Smart Switcher does |
|---|---|
| `KPI`, `CRM`, `OKR` turn into Cyrillic gibberish in the middle of a Russian sentence | Leaves Latin acronyms alone, and turns an accidental `ЛЗШ` back into `KPI` |
| Passwords and logins get mangled (login → Tab → password → Enter) | Never touches a single word before Enter or Tab. Skips password-like strings and Windows password fields. KeePass, 1Password and Bitwarden are excluded by default |
| Commands, flags and paths break in the terminal or the code editor | Terminals and code editors (Windows Terminal, PowerShell, cmd, VS Code, JetBrains) run in careful mode by default: `ls -la`, `./build.sh`, `C:\Users` stay as typed |
| Links and emails get converted | `https://…`, `user@mail.com`, paths and file names are never touched |
| Undo works only right away, and not always | **Pause** or **double Shift** undoes a fix even several words later, within 10 seconds, and remembers that word |
| The same mistake every day | Learns from your undos and manual conversions. Remembers which language you use in each app and in each chat |
| Gets in the way in games | Does nothing in full-screen games and presentations |
| Converting a selection wipes the clipboard | Restores the previous clipboard contents |
| Logs everything you type | Does not store typed text and sends nothing. Only local stats on which fixes you undid |

## Features

**Wrong layout fixes**
- Fixes a word typed in the wrong layout as soon as you press Space or a punctuation key.
- Fixes a short first word retroactively once the sentence language is clear: `d ujhjl` → `в город`.
- Settles ambiguous words (`vs`/`мы`, `d`/`в`) by the language of the neighbouring words.
- **Ctrl+Pause** converts the whole last phrase. Obviously correct words like `KPI` stay. Press again to undo.

**Typos**
- Fixes one error per word: a missing, extra or swapped letter, or a neighbouring key.
- Knows common persistent misspellings: `recieve` → `receive`, `definately` → `definitely`, `здраствуйте` → `здравствуйте`.
- Only touches a word that does not exist in the language and has one clear correction.

**Abbreviations and small things**
- Text shortcuts, for example `thx` → `thanks`. They also work when typed in the other layout.
- Templates in shortcuts: `{date}`, `{time}` and `\n` (typed as Shift+Enter so a messenger does not send the message early).
- Import shortcuts from a file (`thx = thanks` lines, CSV, XML; UTF-8 or Windows-1251).
- Accidental Caps Lock: `hELLO` → `Hello`, and Caps Lock is turned off.
- `TWo capitals` → `Two`.
- Convert selected text to the other layout, change its case, transliterate it (`привет` ↔ `privet`).

**Reliability**
- If Windows drops the keyboard hook, the app puts it back.
- After two crashes in a row it starts in safe mode with auto-correction off, and tells you.
- Settings, exceptions and shortcuts can be saved to one file and loaded back.

## Numbers

Measured by automated tests that run on every change in a real Windows machine.

| | |
|---|---|
| Time to fix a word | about 3 ms |
| Memory when idle | about 12 MB |
| Installer | about 26 MB |
| False corrections on the 20,000 most frequent words of each language | 0.01–0.02% |
| Misses on the same words without sentence context | about 2% (mostly two-letter words that only context can tell apart) |

## Languages

**Keyboard layouts:** English, Russian, Ukrainian, Spanish, German, French, Italian, Portuguese, Polish, Turkish, Latvian, Lithuanian, Estonian, Hebrew.
The app detects the layouts installed in Windows and switches only between them.
Layout tables (QWERTZ, AZERTY and others) are read from Windows, so national keyboard variants work too.
It does not switch between two Latin layouts (for example German and English): the risk of breaking a correct word is higher than the benefit. For those languages the value is typo fixes, shortcuts and switching to and from Cyrillic or Hebrew.

**Interface in 16 languages:** English, русский, українська, беларуская, Deutsch, français, español, italiano, português, polski, Türkçe, latviešu, lietuvių, eesti, Ελληνικά, עברית.

## Install

1. Download `SmartSwitcher-<version>-setup.exe` from the **[latest release](https://github.com/dyukovdan/smart-switcher-releases/releases/latest)**.
2. Run it. No administrator rights needed: it installs into your user profile and starts with Windows.
3. Type as usual. The tray icon opens the settings.

- Requires the **.NET 10 Desktop Runtime**. If it is missing, the installer downloads it from Microsoft once and installs it (Windows may ask for permission).
- The app is not code-signed yet, so Windows SmartScreen may say "Unknown publisher". Click "More info" → "Run anyway".
- **Updates**: once a day the app checks for a new version and installs it when you click "Update" in the tray menu.
- **Uninstall**: Windows Settings → Apps → SmartSwitcher → Uninstall. Your dictionary and settings live in `%APPDATA%\SmartSwitcher`; delete that folder to remove them too.

**Requirements:** Windows 10 or 11, 64-bit.

## Hotkeys

| Action | Default |
|---|---|
| "Wrong!": undo the fix and remember it, or convert the last word. Works several words later, within 10 seconds | **Pause** or **double Shift** |
| Convert the whole last phrase | **Ctrl+Pause** |
| Convert selected text to the other layout | **Shift+Pause** |
| Change case of the selection | **Alt+Pause** |
| Transliterate the selection | **Ctrl+Alt+Pause** |
| Turn on or off | **Ctrl+Shift+Pause** |

All hotkeys can be changed in the settings. On a laptop without a Pause key, Ctrl+Shift+Space works well.

## Comparison

| | Smart Switcher | Punto Switcher | Caramba Switcher | Orfo Switcher |
|---|---|---|---|---|
| Remembers the language per app and per chat | ✅ | — | — | — |
| Leaves acronyms alone (KPI, CRM) | ✅ | partly | partly | — |
| Password protection | ✅ | — | ✅ | — |
| Careful mode for terminals and code | ✅ by default | manual exclusion | Pro | manual |
| Undo several words later | ✅ 10 seconds | — | — | — |
| Convert the whole phrase with one key | ✅ | — | — | — |
| Typo fixes | ✅ | highlight only | Pro | ✅ |
| Learns from undos | ✅ | suggests after several undos | — | asks about new words |
| Keeps a log of typed text | no | yes | — | — |
| Price | free | free | free basic, paid Pro | — |

Based on the vendors' public descriptions and user reviews as of December 2026. If something is wrong, open an [issue](https://github.com/dyukovdan/smart-switcher-releases/issues) and we will fix it.

## Privacy

- Typed text is not stored and not sent anywhere. No telemetry.
- The only network request is the daily update check on GitHub.
- Everything the app has learned is in `%APPDATA%\SmartSwitcher\profile.json`. Delete it to reset learning.

## FAQ

<details>
<summary><b>How is it better than Punto Switcher?</b></summary>

Punto decides word by word, mostly by impossible letter combinations. Smart Switcher compares both versions of the word against frequency dictionaries, looks at the language of the neighbouring words, the app and the chat, and learns from your undos. Separate rules protect acronyms, passwords, links and terminal commands. Undo works several words later.
</details>

<details>
<summary><b>Is it free? Any ads?</b></summary>

Free, no ads, no time limits. You can support development on <a href="https://boosty.to/smartswitcher/donate">Boosty</a>.
</details>

<details>
<summary><b>Why does Windows say "Unknown publisher"?</b></summary>

The app does not have a paid code signing certificate yet. Click "More info" → "Run anyway". Code signing and a Microsoft Store release are planned.
</details>

<details>
<summary><b>Will it break my password?</b></summary>

Windows password fields are skipped. Password-like words (long, mixed case with digits and symbols) are not touched, and neither is a single word before Enter or Tab, which is often a login or password. Password managers and remote desktop apps (KeePass, 1Password, Bitwarden, RDP, AnyDesk) are excluded by default.
</details>

<details>
<summary><b>Does it work in a terminal or code editor?</b></summary>

Yes, in careful mode: only obvious mistakes are fixed, commands, flags and paths are left alone. You can set any app to normal, careful or off.
</details>

<details>
<summary><b>Can I switch between English and German (or another Latin layout)?</b></summary>

No, on purpose: the letters are almost the same and the risk of breaking a correct word is high. Typo fixes and shortcuts still work in those languages.
</details>

<details>
<summary><b>Is there a macOS or Linux version?</b></summary>

Not yet, Windows 10 and 11 only.
</details>

<details>
<summary><b>How much memory does it use?</b></summary>

About 12 MB when idle; fixing a word takes about 3 ms. It stays unnoticeable on a slow PC.
</details>

## Support the project

The app is free. If it saves you time, support it on **[Boosty](https://boosty.to/smartswitcher/donate)**: donations pay for code signing (so Windows stops warning) and for new languages.

## About this repository

This repository publishes the installers: people download them here, and the app downloads updates from here.
Report bugs and ideas in [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues).

<sub>Keywords: keyboard layout switcher, automatic keyboard layout switching, wrong keyboard layout fix, Punto Switcher alternative, Caramba Switcher alternative, Orfo Switcher, Russian English keyboard, Cyrillic Latin, typo correction, autocorrect for Windows, text expander, Windows 10, Windows 11.</sub>

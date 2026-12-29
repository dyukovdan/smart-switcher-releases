<p align="center">
  <img src="assets/banner-en.png" alt="Smart Switcher fixes your mistakes as you type, in English, German, Spanish, French and more. For Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases/latest/download/SmartSwitcher-setup.exe"><img src="assets/download-en.png" alt="Download for Windows" width="420"></a>
</p>

<p align="center">Click the button to download one file: the installer, 153 MB. Works on Windows 10 and 11. <a href="#how-to-install">How to install</a></p>

<p align="center">
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases/latest"><img src="https://img.shields.io/github/v/release/dyukovdan/smart-switcher-releases?label=version&color=2c2c2c" alt="Latest version"></a>
  <a href="https://github.com/dyukovdan/smart-switcher-releases/releases"><img src="https://img.shields.io/github/downloads/dyukovdan/smart-switcher-releases/total?label=downloads&color=2c2c2c" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2c2c2c" alt="Windows 10 and 11">
</p>

<p align="center"><a href="README.md">Русский</a> · <b>English</b> · <a href="docs/ROADMAP.en.md">Roadmap</a></p>

# Smart Switcher fixes your mistakes as you type

> **Public beta 0.5.0.** Everything important works day to day, but rough edges are possible. Found a bug? Tell us in [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues).

**Typos disappear while you type, in the app you are already in.** No underlines to click, nothing to copy or paste, no internet, no account.

| Language | You type | You get |
|---|---|---|
| English | `recieve` | `receive` |
| German | `wahrscheinlcih` | `wahrscheinlich` |
| Spanish | `gracais` | `gracias` |
| French | `bonjuor` | `bonjour` |

It also works in Italian, Portuguese, Polish, Turkish and [other languages](#languages). The app picks up the keyboard layouts you have in Windows, so there is nothing to set up.
A single press of Shift tidies the whole sentence at the cursor, or the selected text. Double Shift puts it back, and the app remembers the word you kept.

**Grammar:** in English, German, Spanish, French and Portuguese it also fixes some mistakes within a sentence: `He don't know` → `He doesn't know`, `in einer kleinem Stadt` → `in einer kleinen Stadt`. It does not catch everything yet. In the other languages it fixes typos. Russian gets the most, with word agreement and commas: see [If you also type in Russian](#if-you-also-type-in-russian).

## How to install

1. **[Download the installer](https://github.com/dyukovdan/smart-switcher-releases/releases/latest/download/SmartSwitcher-setup.exe)**. It is one file, `SmartSwitcher-0.5.0-setup.exe`. You don't need to download anything else.
2. **Open the downloaded file** with a double click: it is in your Downloads folder. If the browser asks whether to keep the file, keep it.
3. **If Windows shows a blue window**, click "More info", then "Run anyway". Windows does this for apps without a paid digital signature, and ours doesn't have one yet.
4. **Choose the language, then click "Next", "Install" and "Finish".** If Windows asks for permission, answer "Yes": the installer adds a free Microsoft component (.NET) once, and the app can't start without it. This step needs internet.

Done. The app opens by itself and shows how to use it in four short steps. Its icon appears at the bottom right, near the clock (sometimes hidden behind the `^` arrow). Then just type as usual.

<p align="center">
  <img src="assets/smartscreen-en.png" alt="Diagram of the blue Windows window: first click More info, then Run anyway" width="760">
</p>

> **Why does Windows show a warning?** The app is made by one person and has no paid signature. We wanted to publish it in the Microsoft Store, where signing is free, but Microsoft rejected the developer account. Other developers, including some from Russia, report the same kind of rejection ([example](https://learn.microsoft.com/en-us/answers/questions/6052127/individual-store-developer-account-country-russia), [another one](https://learn.microsoft.com/en-us/answers/questions/6038992/individual-microsoft-store-developer-verification)). We think this is unfair, have asked Microsoft to review the decision and are waiting for a reply. For now you have to click one extra button: "More info" → "Run anyway". Sorry for the inconvenience.

**Didn't work?**
- There is no blue window with "More info", but Windows 11 still won't run the file. Most likely Smart App Control is on. It blocks unsigned apps, and [there is no way to allow a single app](https://support.microsoft.com/en-us/topic/what-is-smart-app-control-285ea03d-fa88-4d56-882e-6698afdb7003). The app can't be installed on such a PC for now. We don't recommend turning protection off for us.
- Something else? [Write to us](https://github.com/dyukovdan/smart-switcher-releases/issues), ideally with a screenshot. We'll help.

## Highlights

- **Fixes typos by itself.** `recieve` → `receive`, `definately` → `definitely`, `Informtion` → `Information`. It only touches a word that does not exist in the language and has one clear correction.
- **English grammar by rules, dictionaries and our own small neural network.** It works offline. Word forms are checked against the words around them. British and American spelling are both left as typed.
- **German, Spanish, French and Portuguese have their own small networks too.** `las casas nuevo` → `las casas nuevas`, `je retournes` → `je retourne`. They also work offline.
- **Several languages, one app.** Write an email in English, the next one in German or Spanish: each language has its own dictionary.
- **Typing statistics.** Your frequent words, common mistakes and speed by week, all counted on your PC.
- **One Shift fixes the sentence** at the cursor, or the selected text.
- **You have the last word.** Double Shift undoes a fix, even if you have typed a few more words since. The word goes to your personal dictionary, and the app leaves it alone from then on.
- **You choose what it fixes.** Typos, capital letters, punctuation and layout can be turned on and off separately.
- **Your text stays on your PC.** It works offline. Text goes online only if you turn on cloud fixes yourself; they are off by default.
- **Works in everyday apps:** browsers, messengers, Notepad++, Claude. It is careful not to break passwords, terminal commands or links.
- **Text shortcuts.** For example, set `thx` to become `thanks`.

Optional: word suggestions. Phrase continuation by a neural network and cloud fixes are in the Experimental section, off by default.

## How it differs from grammar checkers

Grammarly, LanguageTool and Word underline a mistake and wait for you to pick a correction. Smart Switcher makes the correction itself, right where you are typing. If you don't want it, double Shift undoes it.

| | Smart Switcher | Grammarly | LanguageTool | Word |
|---|---|---|---|---|
| How it corrects | by itself, as you type | underlines, you accept | underlines, you accept | underlines, you accept |
| Where it works | everyday Windows apps | browsers, Windows, Mac, phones | browsers, Word, some Windows apps | Word |
| Your text | stays on your PC (cloud fixes are off by default) | goes to the service | goes to the service, or to your own server | depends on your settings |
| English grammar | some mistakes | ✅ | ✅ | ✅ |
| Explanations and style advice | — | ✅ | ✅ | ✅ |

If you want thorough English grammar checking and style advice, Grammarly or LanguageTool will suit you better. Smart Switcher is for people who want typos and common mistakes gone without clicking, in several languages.

Other products are described from their own pages as of December 22, 2026.

## Features

**Typos**
- Fixes one error per word: a missing, extra or swapped letter, or a neighbouring key.
- Knows common persistent misspellings: `recieve` → `receive`, `definately` → `definitely`.
- Only touches a word that does not exist in the language and has one clear correction.

**Fixing a phrase**
- **A single Shift** fixes the sentence at the cursor. Select text first to fix just the selection. Double Shift puts it back.
- As you type: a capital letter at the start of a sentence.
- Optional (off by default): word suggestions. In the Experimental section: a neural network that continues your phrase (a separate download, from 0.8 GB) and cloud fixes through your own ChatGPT subscription (Codex).

**Learns from your edits**
- If you change letters by hand inside a word the app has corrected, it counts as an undo and is remembered. Typos you make while editing are not added to the dictionary. This works in fields whose text the app can read.

**Abbreviations and small things**
- Text shortcuts, for example `thx` → `thanks`. They also work when typed in the other layout.
- Templates in shortcuts: `{date}`, `{time}` and `\n` (typed as Shift+Enter so a messenger does not send the message early).
- Import shortcuts from a file (`thx = thanks` lines, CSV, XML; UTF-8 or Windows-1251).
- Accidental Caps Lock: `hELLO` → `Hello`, and Caps Lock is turned off.
- `TWo capitals` → `Two`.
- Convert selected text to the other layout, change its case, transliterate it (`привет` ↔ `privet`).

**Reliability**
- Typing does not hang: if the app is busy, a keystroke is passed through unchanged after 0.25 s at the latest.
- If Windows drops the keyboard hook, the app puts it back.
- After two crashes in a row it starts in safe mode with auto-correction off, and tells you.
- Settings, exceptions and shortcuts can be saved to one file and loaded back.

## Languages

**Keyboard layouts:** English, Russian, Ukrainian, Spanish, German, French, Italian, Portuguese, Polish, Turkish, Latvian, Lithuanian, Estonian, Hebrew, Greek, Arabic, Indonesian, Malay.
The app uses English plus the languages whose layouts you added in Windows, and switches only between them. You can turn languages on and off in the settings, in the Languages section.
Layout tables (QWERTZ, AZERTY and others) are read from Windows, so national keyboard variants work too.
A word typed in the wrong Latin layout is fixed too, when the result is a frequent word and what you typed is not a word: `sch;n` → `schön`. This works for English, German, Spanish, French and Portuguese. When in doubt, the app leaves the word as typed.

**Mistakes within a sentence:** Russian, English, German, Spanish, French, Portuguese. In the other languages the app fixes typos; in Arabic it fixes only the layout.

**Interface in 19 languages:** English, русский, українська, беларуская, Deutsch, français, español, italiano, português, polski, Türkçe, latviešu, lietuvių, eesti, Ελληνικά, עברית, العربية, Bahasa Indonesia, Bahasa Melayu.

## Hotkeys

| Action | Default |
|---|---|
| Fix the sentence at the cursor or the selected text | **Shift** (single press) |
| "Wrong!": undo the fix and remember it, or convert the last word. Works several words later, within 10 seconds | **Double Shift** or **Pause** |
| Convert the whole last phrase | **Ctrl+Pause** |
| Convert selected text to the other layout | **Shift+Pause** |
| Change case of the selection | **Alt+Pause** |
| Transliterate the selection | **Ctrl+Alt+Pause** |
| Turn on or off | **Ctrl+Shift+Pause** |

All hotkeys can be changed in the settings. On a laptop without a Pause key, Ctrl+Shift+Space works well.

## If you also type in Russian

Smart Switcher started as a tool for people who type in Russian and English, and Russian is where it does the most.

- **Fixes the wrong keyboard layout:** `ghbdtn` → `привет`, `руддщ` → `hello`. This also works for Ukrainian and Hebrew.
- **Fixes word agreement as you type.** Case, gender and verb form: «купил новую квартира» → «купил новую квартиру».
- **Places commas.** Type «я думаю что он прав» and get «я думаю, что он прав».
- **Replaces Punto Switcher.** See the comparison below.

<p align="center">
  <img src="assets/demo-en.gif" alt="Smart Switcher in action: ghbdtn becomes привет, the typo recieve becomes receive, the Pause key undoes a fix" width="760">
</p>

### What it does in Russian

**Wrong layout fixes**
- Fixes a word typed in the wrong layout as soon as you press Space or a punctuation key.
- Fixes a short first word retroactively once the sentence language is clear: `d ujhjl` → `в город`.
- Settles ambiguous words (`vs`/`мы`, `d`/`в`) by the language of the neighbouring words.
- **Ctrl+Pause** converts the whole last phrase. Obviously correct words like `KPI` stay. Press again to undo.

**Agreement, commas and fixing a phrase**
- Word agreement and commas work as you type, right after install: no suggestions or large neural network needed. After each word and full stop, what you have just typed is checked.
- Change a word in the middle of a sentence and the neighbouring forms adjust to it.
- Not active while typing in terminals and code editors.
- **A single Shift** fixes the sentence at the cursor: typos, word endings (Russian «купил новую квартира» → «купил новую квартиру»), commas. Select text first to fix just the selection. Double Shift puts it back.
- **Word agreement** (case, gender, verb) is handled by our own small neural network right on your PC: about 37 MB, no internet. Rules suggest the options and the model picks one. It usually fixes clear mistakes between neighbouring words, but misses some in long or complex sentences. It almost never touches correct text.
- **Commas** are placed by our own on-device model (based on RUPunct_small). It is cautious: no more unwanted commas than the rules alone would add.
- Capital letters in names: «у ивана петрова» → «у Ивана Петрова».
- Abbreviations written by the rules: «итд» → «и т. д.».
- As you type: a capital letter at the start of a sentence, «guillemets» instead of straight quotes, a dash instead of a hyphen between words, and the Russian letter ё where it is unambiguous.

### Its own AI, not someone else's server

AI writing tools usually live on a server: you send your text there and wait. This one works the other way round.

- **It is on your PC.** It installs with the app and works offline.
- **It is small and does one job.** The word agreement model is about 37 MB. It doesn't chat or rewrite your text, it picks the right form of a word.
- **We trained it ourselves.** The agreement model was trained for Smart Switcher. The comma model is based on the open RUPunct_small and fine-tuned by us.

This AI does the most in Russian: grammar and commas. English, German, Spanish, French and Portuguese have their own smaller networks that fix some mistakes within a sentence.

The AI is the same for everyone and does not train on your text. What is personal is your dictionary and the memory of your undos, and both stay on your PC. Text goes online only if you turn on cloud fixes yourself; they are off by default.

### A small check on Russian phrases

We tried 85 new Russian phrases with version 0.1.5 and with the open version of LanguageTool 6.8, offline:

| | Smart Switcher fixed by itself | LanguageTool suggested the right fix |
|---|---|---|
| Word agreement | **25 of 30** | 3 of 30, and flagged 8 more without the right fix |
| Commas | **10 of 15** | 2 of 15, and flagged 3 more without the right fix |
| Typos | 8 of 10 | **10 of 10** |
| Correct phrases changed or flagged | 0 of 30 | 0 of 30 |

The phrases are short, we wrote them ourselves and the set is small, so treat it as an illustration. [All phrases and results](docs/check-85.md) (in Russian). Other products are described from their own pages as of December 22, 2026; "partly" for LanguageTool comes from this check, for Word from its list of Russian rules.

### How it differs from other layout switchers

Classic switchers decide word by word, so they keep making the same mistakes. Smart Switcher is designed around those complaints.

| What annoys people in classic switchers | What Smart Switcher does |
|---|---|
| You have to reread and fix cases and endings yourself | Fixes word agreement as you type: «купил новую квартира» → «купил новую квартиру» (Russian) |
| The switcher does not add commas | Places commas as you type (Russian) |
| Fixing a finished sentence means going back and retyping | **A single Shift** tidies the sentence at the cursor or the selected text: typos, and in Russian also word agreement and commas |
| The same mistake every day | Learns from your undos and manual conversions. Remembers which language you use in each app and in each chat |
| Undo works only right away, and not always | **Double Shift** undoes a fix even several words later, within 10 seconds, and remembers that word |
| Passwords and logins get mangled (login → Tab → password → Enter) | Never touches a single word before Enter or Tab. Skips password-like strings and Windows password fields. KeePass, 1Password and Bitwarden are excluded by default |
| Commands, flags and paths break in the terminal or the code editor | Terminals and code editors (Windows Terminal, PowerShell, cmd, VS Code, JetBrains) run in careful mode by default: `ls -la`, `./build.sh`, `C:\Users` stay as typed |
| Links and emails get converted | `https://…`, `user@mail.com`, paths and file names are never touched |
| `KPI` in the middle of a Russian sentence turns into `ЛЗШ` | Leaves Latin acronyms alone |
| Gets in the way in games | Does nothing in full-screen games and presentations |
| Converting a selection wipes the clipboard | Restores the previous clipboard contents |
| Logs everything you type | Keeps no log of what you type. Sends no text: cloud fixes and sending corrected words are off until you turn them on. Only what the app has learned stays on your PC |

### Comparison with other layout switchers

| | Smart Switcher | Punto Switcher | Caramba Switcher | Orfo Switcher |
|---|---|---|---|---|
| Fixes word agreement in Russian | ✅ | — | — | — |
| Places commas in Russian | ✅ | — | — | — |
| Remembers the language per app and per chat | ✅ | — | — | — |
| Leaves acronyms alone (KPI, CRM) | ✅ | partly | partly | — |
| Password protection | ✅ | — | ✅ | — |
| Careful mode for terminals and code | ✅ by default | manual exclusion | Pro | manual |
| Undo several words later | ✅ 10 seconds | — | — | — |
| Convert the whole phrase with one key | ✅ | — | — | — |
| Typo fixes | ✅ | highlight only | Pro | ✅ |
| Learns from undos | ✅ | suggests after several undos | — | asks about new words |
| Keeps a log of typed text | no | yes | — | — |

Based on the vendors' public descriptions and user reviews as of December 2026. If something is wrong, open an [issue](https://github.com/dyukovdan/smart-switcher-releases/issues) and we will fix it.

## Numbers

Layout correction, measured by automated tests.

| | |
|---|---|
| Time to fix a word | about 3 ms |
| False corrections on the 20,000 most frequent words of each language | 0.01–0.02% |
| Misses on the same words without sentence context | about 2% (mostly two-letter words that only context can tell apart) |

## Updates, uninstall and requirements

- **Updates**: once a day the app checks for a new version and installs it by itself while the PC is idle. Updates are downloaded only from GitHub and verified by checksum. You can also install it right away with "Update" in the tray menu.
- **Uninstall**: Windows Settings → Apps → SmartSwitcher → Uninstall. Your dictionary and settings live in `%APPDATA%\SmartSwitcher`; delete that folder to remove them too.

**Requirements:** Windows 10 or 11, 64-bit. Administrator rights are needed only once, if the PC does not have the .NET 10 Desktop Runtime yet.

**Files on the [release page](https://github.com/dyukovdan/smart-switcher-releases/releases/latest):** to install the app you only need `SmartSwitcher-0.5.0-setup.exe`. The app downloads `update.exe` by itself when it updates. You don't need `data.zip` or Source code to install: the first holds CC BY-SA dictionaries, the second is a copy of this page.

## Known limitations

- Windows 10 and 11 only.
- If a page itself moves the cursor to another field, or another window opens on its own, while the app is correcting a word, one letter of the correction may end up there, including in a password field, and the word may be left cut short. This does not apply when you switch fields yourself (Tab, click, Alt+Tab).
- In English, German, Spanish, French and Portuguese the app finds only some of the mistakes within a sentence. In the other languages it fixes typos. Full word agreement and commas work for Russian only.
- The app does not yet work in windows of programs run as administrator.
- Not every agreement error gets fixed.
- The installer is not code-signed yet.

## Privacy

Full text: [privacy policy](PRIVACY.md).

- What you type is not logged and not sent anywhere. In the app's own log, typed text is hidden: only its length is written.
- If you choose "I’ll help", corrected words are sent once a day and numbers about typing once a week: [exactly what](PRIVACY.md#helping-the-app-improve). Without that, nothing is sent.
- The app itself goes online for the daily update check on GitHub, to download updates and, only if you answer "yes" to its question, to [count active users](PRIVACY.md#counting-active-users): it opens a dated file link on GitHub, with no ID. If you ask for it, the app also downloads the neural network model. Agreement and commas by our own model work offline.
- Cloud fixes are an experimental feature and are off by default. If you turn them on, the sentence goes to ChatGPT (Codex) under your subscription (or to another service you choose): when you press Shift, and also without it while you type, if a finished sentence has words the app does not know, or if after you change a word in the middle the app finds nothing to adjust by itself. Passwords, terminals and excluded apps are never sent.
- What the app has learned (single words, undone fixes, per-app stats) is in `%APPDATA%\SmartSwitcher\profile.json`. Delete it to reset learning. If you turn on word suggestions, their memory (words and how often they go together) is kept in the same folder.

## FAQ

<details>
<summary><b>Are there any ads?</b></summary>

No, the app has no ads. You can support development on <a href="https://boosty.to/smartswitcher/donate">Boosty</a>.
</details>

<details>
<summary><b>Why does Windows say "Unknown publisher"?</b></summary>

The app does not have a paid code signing certificate yet. Click "More info" → "Run anyway". Why there is no signature is explained in <a href="#how-to-install">the install steps</a>.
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
<summary><b>Does it fix the wrong layout between English and German (or another Latin layout)?</b></summary>

Yes, since version 0.3.0, for English, German, Spanish, French and Portuguese, and cautiously: only when the result is a frequent word and what you typed is not a word. For example, <code>sch;n</code> becomes <code>schön</code>.
</details>

<details>
<summary><b>Is there a macOS or Linux version?</b></summary>

Not yet, Windows 10 and 11 only.
</details>

<details>
<summary><b>How much memory does it use?</b></summary>

Fixing a word takes about 3 ms. When idle, the app uses about 260 MB of memory (version 0.3.0, measured on our PC), because its dictionaries and small networks stay ready. Models for languages you are not using free their memory after five minutes. The large phrase-continuation network, if you turn it on, takes at least 1 GB more memory and is unloaded when you are not typing.
</details>

<details>
<summary><b>How is it better than Punto Switcher?</b></summary>

Unlike Punto, it also fixes word agreement and places commas in Russian as you type. Punto decides word by word, mostly by impossible letter combinations. Smart Switcher compares both versions of the word against frequency dictionaries, looks at the language of the neighbouring words, the app and the chat, and learns from your undos. Separate rules protect acronyms, passwords, links and terminal commands. Undo works several words later.
</details>

## Licenses

The agreement and comma models were trained by the project and belong to it: they may be used only as part of Smart Switcher (`LICENSE.txt`). The CC BY-SA dictionaries and morphology are in a separate archive, `SmartSwitcher-0.1.5-data.zip`, on the release page. Third-party data and models are listed in `THIRD-PARTY-NOTICES.txt` (installed with the app).

## Support the project

Smart Switcher is made by one person together with AI: the code is written with **Claude Code** and **GPT Astra (Codex)**. If the app saves you time, support it on **[Boosty](https://boosty.to/smartswitcher/donate)**: donations pay for the subscriptions to these tools so the app keeps getting better, and for new languages.

## About this repository

This repository publishes the installers: people download them here, and the app downloads updates from here.
Report bugs and ideas in [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues). What has shipped and what comes next is in the [roadmap](docs/ROADMAP.en.md).

<sub>Keywords: autocorrect for Windows, multilingual autocorrect, system-wide spell checker, German Spanish French typo correction, keyboard layout switcher, automatic keyboard layout switching, wrong keyboard layout fix, Punto Switcher alternative, Caramba Switcher alternative, Orfo Switcher, Russian English keyboard, Cyrillic Latin, typo correction, text expander, Windows 10, Windows 11, Russian grammar checker, comma placement.</sub>

<p align="center"><a href="ROADMAP.md">Русский</a> · <b>English</b></p>

# Smart Switcher roadmap

A short view of what has shipped, what we are working on and what comes next. No dates: a version ships when it passes our checks on real typing.

Want something sooner? Give the task a 👍 in [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues) or open a new one. Votes count when we pick the next piece of work.

## In progress

- **More accurate Russian word agreement** (case, gender, verb): one shared model for agreement and the letter «ё», with context from neighbouring sentences.

## Next

- Corrections while you are still in the sentence, without waiting for the full stop: commas, typos and agreement of neighbouring words, as soon as the program is sure.
- Working in windows of programs run as administrator.
- Simpler, clearer settings and tray menu.
- Capital letters in names and places («москва» → «Москва»).
- Russian «не», «-то», «-нибудь» written together, apart or hyphenated; «-тся» vs «-ться» by meaning.
- Next-word suggestions already in the right form.
- Accidental repeated words («в в» → «в»), while «да да» and «еле еле» stay.
- Remembering your names and how you write about yourself (купил or купила).
- Error correction in English.

## Ideas for later

- Correction in more languages: Spanish, Portuguese, German, French, Turkish, Italian, Polish, Ukrainian, Dutch, with a product page in each of them.
- Rewrite the selected text: shorter, simpler, more formal, friendlier.
- Translate the selected text in place.
- A shared term list for teams.
- Other ways to install: winget and, if it works out, Microsoft Store.
- A digitally signed installer, if we find a suitable way.

The order within each section may change.

## Shipped

**0.1.8**
- Hyphenated Russian words typed with a space («почему то», «кто то», «что нибудь») are joined correctly, and the neighbouring word no longer disappears.
- No extra comma is added before such words.

**0.1.7**
- A «ё» setting: use «ё», always write «е», or leave as typed.
- Layout chosen by the meaning of the whole phrase: English words, names and abbreviations inside Russian text stay as typed.
- Changing a word mid-sentence adjusts the words around it («Дом была очень красивая» → «Дом был очень красивый»).
- Agreement fixes arrive right after you release the key and don't interrupt your typing.
- Corrections also work in plain text boxes in Chrome, Edge and other Chromium browsers.

**0.1.6**
- The cursor no longer jumps when the program fixes text behind it.
- More reliable input: no lost or doubled keystrokes when typing fast.
- Works again after sleep and lock.
- Does nothing at all in password, PIN and card number fields.

**0.1.5** — first public beta
- Russian word agreement as you type (case, gender, verb), with our own neural network running on your computer.
- Commas as you type.
- Shift tidies up the sentence at the cursor or the selected text; double Shift undoes.
- Wrong keyboard layout and typo fixes.
- A short tutorial on first launch.

Details of each version are on the [releases](https://github.com/dyukovdan/smart-switcher-releases/releases) page.

<p align="center"><a href="ROADMAP.md">Русский</a> · <b>English</b></p>

# Smart Switcher roadmap

A short view of what has shipped, what we are working on and what comes next. No dates: a version ships when it passes our checks on real typing.

Want something sooner? Give the task a 👍 in [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues) or open a new one. Votes count when we pick the next piece of work.

## In progress

- **More accurate Russian word agreement** (case, gender, verb): one shared model for agreement and the letter «ё», with context from neighbouring sentences.
- Corrections while you are still in the sentence, without waiting for the full stop: commas, typos and agreement of neighbouring words, as soon as the program is sure.
- Undoing a correction with Backspace right after it.
- Indonesian and Malay: grammar correction.

## Next

- Working in windows of programs run as administrator.

## Ideas for later

- Correction in more languages: Turkish, Italian, Polish, Ukrainian, Dutch, and fuller Spanish, Portuguese, German, French, with a product page in each of them.
- Rewrite the selected text: shorter, simpler, more formal, friendlier.
- Translate the selected text in place.
- A shared term list for teams.
- Other ways to install: winget and, if it works out, Microsoft Store.
- A digitally signed installer, if we find a suitable way.

The order within each section may change.

## Shipped

**0.5.0**
- Typing is not disrupted: if a page moves the cursor into a password field, the letters of a fix do not land there. Pasted text is not fixed by itself, only on Shift.
- Shift fixes finished and selected text in Notepad++.
- Better Russian: commas, one-letter words in the wrong layout, hyphens, capitals in cities and abbreviations.
- "My dictionary" in groups, a switch for automatic updates, the tray window no longer moves on a second monitor.
- New languages: Greek, Arabic (layout only), Indonesian and Malay.

**0.4.0**
- Typing is not disrupted: the cursor returns to the end of the text, letters are not lost and do not land in the middle of a word if the computer briefly freezes.
- Holding Enter in the abbreviation question window does not send the message; Backspace deletes an emoji in one go.
- Correct words are changed less often; a verb before its subject agrees with it: «Вчера приехал моя подруга» → «Вчера приехала моя подруга».
- Shift corrects several selected paragraphs at once, double Shift restores them.
- Typing statistics get a "Your frequent mistakes" section: what is wrong, what is right and how to remember it.
- In Edge the program notices a Tab into a password field and leaves the password alone.

**0.3.0**
- New window look: large text, fewer frames, light and dark theme. "What's new" after an update.
- Names and places get a capital letter: «у ивана петрова» → «у Ивана Петрова».
- Abbreviations expanded by the rules: «итд» → «и т. д.».
- Commas are placed by a new model together with rules, with fewer extra commas.
- In English our own small neural network finds more mistakes, no internet needed.
- German, Spanish, French and Portuguese: sentence errors and words typed in the wrong layout.
- Typing is not disrupted when the window changes or you click; double Shift never erases someone else's text.
- Typing statistics: frequent words and typical mistakes, counted on your computer.
- Installer in 16 languages.

**0.2.2** — urgent fix
- If another window opens during a correction, the program no longer types into it or damages the text in the first window.
- A mouse click during a correction no longer scrambles the text.
- In browsers in full screen (F11) the program corrects typing again.
- A typo typed several times in a row no longer lands in your personal dictionary.

**0.2.0**
- English is corrected with our own rules and dictionaries: typos, word forms, grammar. British and American spelling are both kept.
- In Russian, our own model picks the typo fix and the word form from the whole sentence.
- Words typed stuck together or split apart: «чтоэто» → «что это», «при шла» → «пришла».
- More Russian grammar rules: «тёмно-синий», «н» and «нн», «не» and «ни», dashes, required case.
- The program remembers how you write about yourself (купил or купила) and leaves names you often type alone.
- Correct text is changed less often: names, rare and borrowed words, emoticons and Latin commands stay as typed.
- The last sentence is fixed before Enter, without delaying the send.
- Next-word suggestions already in the right form; Ctrl+Delete removes a suggested word.
- Abbreviations can insert the clipboard, your name and a cursor position.
- After an update the program starts again by itself.

**0.1.9**
- Each kind of correction can be turned off on its own: layout, typos, word endings and agreement, punctuation.
- Double Shift reverts the last correction even after you have typed further; Shift on a word that was just corrected brings back what you typed.
- Personal dictionary: add or remove a word with one click in the tray menu.
- Russian «-тся» vs «-ться» by meaning, hyphenated words joined, an accidental repeated short word removed.
- After you fix a word in the middle of a sentence, the neighbouring words adapt to it.
- Counting active users only with your consent; your text is never sent.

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

# Smart Switcher privacy policy

[Русский](#политика-конфиденциальности-smart-switcher) · Effective December 23, 2026

Smart Switcher corrects text as you type in Windows. To do that it has to read what you type, so this page explains exactly what happens to that text.

**In short:** your text is processed on your computer. The app has no account and no ads. The developer does not receive what you type without your consent. If you agree, the app also helps count how many people use it, sends corrected words once a day and numbers about typing once a week. Without your consent nothing is sent. See [Counting active users](#counting-active-users) and [Helping the app improve](#helping-the-app-improve).

## What the app reads

- **Keystrokes and the text around the cursor** in the app you are typing in, to find and fix mistakes. The current text is held in memory while it is being checked and is not saved as a log.
- **The name of the active app and the title of its window**, to remember which language you use there.
- **The clipboard**, only when you convert or fix selected text. The previous contents are put back.

Fields that Windows or the app recognizes as password or PIN fields are skipped, and password managers are excluded by default. You can exclude any other app in the settings.

## What is stored on your computer

In the app's data folder, under your Windows account:

- your settings, exceptions and shortcuts;
- single words the app has learned and corrections you have undone;
- the grammatical gender you write about yourself in and names you often type, so the app can make words agree with you and with those people;
- counts of words per language for each app and window (window titles are stored only as a hash);
- usage counters shown in the app;
- a technical log of errors and events, with typed text and your Windows user name hidden;
- if you turn on word suggestions, words and how often they occur together;
- if you connect a service by API key, that key, encrypted by Windows for your account.

- typing statistics by day: numbers, hours, languages and kinds of mistakes;
- words you often misspell, together with their corrections (`mistakes.json`); a mistake that is not repeated is forgotten after 30 days;
- if you agreed to help: corrections waiting to be sent and the deletion key (`fixes.json`).

None of this is sent to the developer without your consent.

## Counting active users

Starting with version 0.1.9, the app asks once whether it may count you among its users. Until you answer "yes", nothing is sent for this. If you agree, it requests a link to a small marker file on our GitHub releases page:

- once a day, and once more in each new week and month: a file with that date, week or month in its name;
- once a month: a file with the interface language in its name;
- after an update: a file belonging to that version.

The requests are spread over the day. GitHub counts how many times each link was opened, and that total is all the developer sees. The request contains no text, no name, no account and no ID of you or your computer, so requests cannot be linked to each other or to you by the developer. Like any site, GitHub sees your IP address; it does not pass it to us. The totals are public.

You can change your answer at any time: open the settings, go to "About" and use the "Count me among users" switch. In the GitHub version it is also off when update checks are off.

## Helping the app improve

Starting with version 0.3.0, the app asks whether you want to help it. Until you choose "I’ll help", nothing described in this section is sent, even if you earlier agreed to be counted. If you choose "Not now", the app asks once more, no sooner than two weeks later. Each item can be turned on and off separately in the settings, under "About".

**Corrected words.** Once a day the app sends the corrections it made on previous days:

- what was typed and what it was corrected to, usually one word, at most three;
- one word before and one word after, only if they are common words;
- the kind of mistake, the language, how many times it happened, and whether you restored your word;
- the app version and interface language.

The rest of your text is never sent. The app sends only corrections whose result is an ordinary dictionary word in Russian or English. Anything containing digits, capital letters, an email address or a link is left out. Fields recognized as password fields are not read at all. Corrections made right after words such as "password" or "login" are left out too. The app checks words against lists of names, but it can miss a rare name typed in lowercase. If, before the correction is sent, you restore a word that is not in the dictionary, the word itself is not sent.

The words are listed in the settings before they are sent, and you can remove them from there.

So that you can delete what you sent, the app creates a random key and keeps it on your computer. Our server receives only a fingerprint of the key. It shows that several messages came from the same copy of the app, but not whose copy it is. "Delete what was sent" in the settings erases all your corrections from the working database. If you delete the app's data without doing this first, the key is lost and we can no longer find your records. In any case we delete them after 12 months.

**Typing numbers.** Once a week the app sends numbers for the past week, starting from the day after you agree:

- how many characters and words you typed, how many minutes it took, and how many words were in each language;
- how many mistakes were fixed, by kind, and how many fixes you undid;
- how many suggested words you accepted;
- the app version, the interface language and the number of the week.

Large numbers are rounded. This message contains no words and no key, so we cannot link it to you, to the corrected words or to another week, and cannot find and delete it later.

**Where it is stored.** Both go to our server, which runs on Cloudflare; the data is stored in the European Union. We do not store your IP address. For corrected words we store the month they arrived. Cloudflare, like any server, sees the IP address while handling the connection. Cloudflare keeps technical backups of the database for a limited time, so deleted records may remain in them until the backups expire. We use the data only to find and fix mistakes in the app, and do not sell it or pass it to anyone else.

## When text or other data leaves your computer

Your text leaves the computer only if you turn on cloud correction. Both options below are experimental (the Experimental section in settings) and off by default.

- **Cloud correction.** The sentence being corrected, or the text you selected, is sent to the service you choose: ChatGPT (Codex) or Claude through your own subscription, or another service by your API key. This happens when you press Shift, and also while you type if the app cannot fix a finished sentence by itself. That service handles the text under its own privacy policy. Turn the option off in the settings to stop it.
- **Phrase continuation by a neural network.** The app downloads the engine from GitHub and the model from Hugging Face. Those sites see your IP address, as with any download. The model then runs on your computer and your text is not sent.

The version installed from GitHub also checks GitHub once a day for updates; no text or identifiers are included in that request. The Microsoft Store version is updated by the Store. Microsoft may give the developer aggregate statistics such as install counts and crash reports.

The "Support" and "Report a bug" buttons open Boosty and GitHub in your browser; those sites have their own policies.

## Your control

- Learned words can be viewed and removed in the settings, in the dictionary section.
- You can save all your data to a file, or pause the app at any time from the tray icon.
- To delete everything: for the Microsoft Store version, uninstall the app; Windows removes its data. For the GitHub version, uninstall it and delete the folder `%APPDATA%\SmartSwitcher` (and `%LOCALAPPDATA%\SmartSwitcher` if you downloaded a neural network).

The app is not directed at children and does not knowingly collect data from them.

## Changes and contact

If the policy changes, the new text and its date appear on this page. Questions: open an [issue](https://github.com/dyukovdan/smart-switcher-releases/issues). Please do not post personal data there, issues are public.

---

# Политика конфиденциальности Smart Switcher

Действует с 23 декабря 2026 года

Smart Switcher исправляет текст в Windows, пока вы печатаете. Для этого программе нужно читать набранное, поэтому здесь точно описано, что с этим текстом происходит.

**Коротко:** текст обрабатывается на вашем компьютере. В программе нет учётной записи и рекламы. Разработчик не получает набранный текст без вашего согласия. Если вы согласитесь, программа поможет посчитать, сколько людей ею пользуется, раз в день отправит исправленные слова и раз в неделю числа о наборе. Без вашего согласия не отправляется ничего. См. [Подсчёт активных пользователей](#подсчёт-активных-пользователей) и [Помощь программе](#помощь-программе).

## Что программа читает

- **Нажатия клавиш и текст рядом с курсором** в той программе, где вы печатаете, чтобы находить и исправлять ошибки. Текущий текст хранится в памяти, пока проверяется, и не записывается в журнал.
- **Название активной программы и заголовок её окна**, чтобы помнить, на каком языке вы там пишете.
- **Буфер обмена**, только когда вы переводите или исправляете выделенный текст. Прежнее содержимое возвращается на место.

Поля, которые Windows или программа распознаёт как поля пароля и PIN-кода, пропускаются, менеджеры паролей исключены по умолчанию. Любую другую программу можно исключить в настройках.

## Что хранится на вашем компьютере

В папке данных программы, в вашей учётной записи Windows:

- настройки, исключения и сокращения;
- отдельные слова, которые программа запомнила, и отменённые вами исправления;
- род, в котором вы пишете о себе, и имена, которые вы часто пишете: по ним программа согласует слова с вами и с этими людьми;
- число слов на каждом языке по программам и окнам (заголовки окон хранятся только в виде хеша);
- счётчики, которые видны в программе;
- технический журнал ошибок и событий, где набранный текст и имя пользователя Windows скрыты;
- если включены подсказки слов: слова и то, как часто они идут вместе;
- если вы подключили сервис по ключу API: этот ключ, зашифрованный средствами Windows для вашей учётной записи.

- статистика набора по дням: числа, часы, языки и виды ошибок;
- слова, в которых вы часто ошибаетесь, вместе с исправлениями (`mistakes.json`); ошибка, которая не повторилась, забывается через 30 дней;
- если вы согласились помогать: исправления, которые ждут отправки, и ключ для удаления (`fixes.json`).

Разработчику ничего из этого не отправляется без вашего согласия.

## Подсчёт активных пользователей

Начиная с версии 0.1.9 программа один раз спрашивает, можно ли считать вас среди пользователей. Пока вы не ответите «да», для подсчёта ничего не отправляется. Если вы согласны, она обращается по ссылке к маленькому файлу-отметке на нашей странице выпусков GitHub:

- раз в день и ещё по разу в каждую новую неделю и месяц: файл с этой датой, неделей или месяцем в имени;
- раз в месяц: файл с языком интерфейса в имени;
- после обновления: файл этой версии.

Обращения разнесены по времени. GitHub считает, сколько раз открыли каждую ссылку, и разработчик видит только это общее число. В обращении нет текста, имени, учётной записи и какого-либо номера, вашего или компьютера, поэтому разработчик не может связать обращения между собой или с вами. Как любой сайт, GitHub видит ваш IP-адрес, нам он его не передаёт. Общие числа открыты для всех.

Ответ можно изменить в любой момент: в настройках, в разделе «О программе», есть переключатель «Считать меня среди пользователей». В версии с GitHub он выключен и тогда, когда выключена проверка обновлений.

## Помощь программе

Начиная с версии 0.3.0 программа спрашивает, хотите ли вы ей помогать. Пока вы не выбрали «Помогать», ничего из этого раздела не отправляется, даже если раньше вы согласились на подсчёт пользователей. Если выбрать «Не сейчас», программа спросит ещё один раз, не раньше чем через две недели. Каждый пункт можно отдельно включить и выключить в настройках, в разделе «О программе».

**Исправленные слова.** Раз в день программа отправляет исправления за прошлые дни:

- что было набрано и на что исправлено, обычно это одно слово, самое большее три;
- по одному слову до и после, только если это частые слова;
- вид ошибки, язык, сколько раз она встретилась и вернули ли вы своё слово;
- версия программы и язык интерфейса.

Остальной текст не отправляется никогда. Уходят только исправления, после которых получилось обычное слово из словаря, русское или английское. Всё, где есть цифры, заглавные буквы, адрес почты или ссылка, пропускается. Поля, которые распознаны как поля пароля, программа вообще не читает. Исправления рядом со словами «пароль», «логин» и подобными тоже пропускаются. Слова сверяются со списками имён, но редкое имя, набранное строчными буквами, программа может не узнать. Если до отправки вы вернули слово, которого нет в словаре, само слово не отправляется.

Список слов виден в настройках до отправки, оттуда их можно убрать.

Чтобы вы могли удалить отправленное, программа создаёт случайный ключ и хранит его на вашем компьютере. Наш сервер получает только отпечаток ключа. По нему видно, что несколько сообщений пришли от одной копии программы, но не видно, чья она. Кнопка «Удалить отправленное» в настройках стирает все ваши исправления из рабочей базы. Если удалить данные программы, не нажав её, ключ пропадёт и найти ваши записи мы уже не сможем. В любом случае мы удаляем их через 12 месяцев.

**Числа о наборе.** Раз в неделю программа отправляет числа за прошедшую неделю, начиная со дня после вашего согласия:

- сколько знаков и слов вы набрали, сколько минут это заняло и сколько слов было на каждом языке;
- сколько ошибок исправлено, по видам, и сколько исправлений вы отменили;
- сколько подсказанных слов вы приняли;
- версия программы, язык интерфейса и номер недели.

Большие числа округлены. В этом сообщении нет ни слов, ни ключа, поэтому связать его с вами, с исправленными словами или с другой неделей нельзя, и удалить его потом мы тоже не сможем.

**Где это хранится.** И то и другое приходит на наш сервер, он работает в Cloudflare; данные хранятся в Европейском союзе. Ваш IP-адрес мы не сохраняем. Для исправленных слов сохраняем месяц, когда они пришли. Cloudflare, как любой сервер, видит IP-адрес при соединении. Cloudflare ограниченное время хранит технические копии базы, поэтому удалённые записи могут оставаться в них, пока копии не устареют. Мы используем данные только для того, чтобы находить и исправлять ошибки программы, не продаём их и никому не передаём.

## Когда текст или другие данные покидают компьютер

Текст уходит с компьютера, только если вы включите облачную правку. Обе функции ниже экспериментальные (раздел «Экспериментальное» в настройках) и по умолчанию выключены.

- **Облачная правка.** Исправляемое предложение или выделенный текст отправляется в выбранный вами сервис: ChatGPT (Codex) или Claude по вашей подписке либо другой сервис по вашему ключу API. Это происходит по нажатию Shift, а также во время набора, если программа не может сама исправить законченное предложение. Сервис обрабатывает текст по своей политике конфиденциальности. Чтобы прекратить отправку, выключите функцию в настройках.
- **Продолжение фразы нейросетью.** Программа скачивает движок с GitHub и модель с Hugging Face. Эти сайты видят ваш IP-адрес, как при любом скачивании. Дальше модель работает на вашем компьютере, текст никуда не отправляется.

Версия с GitHub раз в день проверяет там обновления; ни текста, ни идентификаторов в этом запросе нет. Версию из Microsoft Store обновляет сам Store. Microsoft может передавать разработчику сводную статистику, например число установок и отчёты о сбоях.

Кнопки «Поддержать» и «Сообщить об ошибке» открывают в браузере Boosty и GitHub; у этих сайтов свои правила.

## Что вы контролируете

- Запомненные слова можно посмотреть и удалить в настройках, в разделе словаря.
- Все данные можно сохранить в файл, а программу в любой момент поставить на паузу через значок в трее.
- Чтобы удалить всё: версию из Microsoft Store просто удалите, Windows сотрёт и её данные. Версию с GitHub удалите и сотрите папку `%APPDATA%\SmartSwitcher` (и `%LOCALAPPDATA%\SmartSwitcher`, если скачивали нейросеть).

Программа не предназначена для детей и сознательно не собирает их данные.

## Изменения и связь

Если политика изменится, новый текст и дата появятся на этой странице. Вопросы: [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues). Не пишите там личные данные: обращения видны всем.

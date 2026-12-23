# Smart Switcher privacy policy

[Русский](#политика-конфиденциальности-smart-switcher) · Effective December 23, 2026

Smart Switcher corrects text as you type in Windows. To do that it has to read what you type, so this page explains exactly what happens to that text.

**In short:** your text is processed on your computer. The app has no account, no ads, no analytics and no telemetry. The developer does not receive what you type or anything else from the app.

## What the app reads

- **Keystrokes and the text around the cursor** in the app you are typing in, to find and fix mistakes. The current text is held in memory while it is being checked and is not saved as a log.
- **The name of the active app and the title of its window**, to remember which language you use there.
- **The clipboard**, only when you convert or fix selected text. The previous contents are put back.

Fields that Windows or the app recognizes as password or PIN fields are skipped, and password managers are excluded by default. You can exclude any other app in the settings.

## What is stored on your computer

In the app's data folder, under your Windows account:

- your settings, exceptions and shortcuts;
- single words the app has learned and corrections you have undone;
- counts of words per language for each app and window (window titles are stored only as a hash);
- usage counters shown in the app;
- a technical log of errors and events, with typed text and your Windows user name hidden;
- if you turn on word suggestions, words and how often they occur together;
- if you connect a service by API key, that key, encrypted by Windows for your account.

None of this is sent to the developer.

## When data leaves your computer

Only if you turn on one of these options. Both are off by default.

- **Cloud correction.** The sentence being corrected, or the text you selected, is sent to the service you choose: ChatGPT (Codex) or Claude through your own subscription, or another service by your API key. This happens when you press Shift, and also while you type if the app cannot fix a finished sentence by itself. That service handles the text under its own privacy policy. Turn the option off in the settings to stop it.
- **Phrase continuation by a neural network.** The app downloads the engine from GitHub and the model from Hugging Face. Those sites see your IP address, as with any download. The model then runs on your computer and your text is not sent.

The version installed from GitHub also checks GitHub once a day for updates; no text or identifiers are included in the request. The Microsoft Store version is updated by the Store. Microsoft may give the developer aggregate statistics such as install counts and crash reports.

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

**Коротко:** текст обрабатывается на вашем компьютере. В программе нет учётной записи, рекламы, аналитики и телеметрии. Разработчик не получает ни набранный текст, ни другие данные из программы.

## Что программа читает

- **Нажатия клавиш и текст рядом с курсором** в той программе, где вы печатаете, чтобы находить и исправлять ошибки. Текущий текст хранится в памяти, пока проверяется, и не записывается в журнал.
- **Название активной программы и заголовок её окна**, чтобы помнить, на каком языке вы там пишете.
- **Буфер обмена**, только когда вы переводите или исправляете выделенный текст. Прежнее содержимое возвращается на место.

Поля, которые Windows или программа распознаёт как поля пароля и PIN-кода, пропускаются, менеджеры паролей исключены по умолчанию. Любую другую программу можно исключить в настройках.

## Что хранится на вашем компьютере

В папке данных программы, в вашей учётной записи Windows:

- настройки, исключения и сокращения;
- отдельные слова, которые программа запомнила, и отменённые вами исправления;
- число слов на каждом языке по программам и окнам (заголовки окон хранятся только в виде хеша);
- счётчики, которые видны в программе;
- технический журнал ошибок и событий, где набранный текст и имя пользователя Windows скрыты;
- если включены подсказки слов: слова и то, как часто они идут вместе;
- если вы подключили сервис по ключу API: этот ключ, зашифрованный средствами Windows для вашей учётной записи.

Разработчику ничего из этого не отправляется.

## Когда данные покидают компьютер

Только если вы сами включите одну из этих функций. Обе по умолчанию выключены.

- **Облачная правка.** Исправляемое предложение или выделенный текст отправляется в выбранный вами сервис: ChatGPT (Codex) или Claude по вашей подписке либо другой сервис по вашему ключу API. Это происходит по нажатию Shift, а также во время набора, если программа не может сама исправить законченное предложение. Сервис обрабатывает текст по своей политике конфиденциальности. Чтобы прекратить отправку, выключите функцию в настройках.
- **Продолжение фразы нейросетью.** Программа скачивает движок с GitHub и модель с Hugging Face. Эти сайты видят ваш IP-адрес, как при любом скачивании. Дальше модель работает на вашем компьютере, текст никуда не отправляется.

Версия с GitHub раз в день проверяет там обновления; ни текста, ни идентификаторов в запросе нет. Версию из Microsoft Store обновляет сам Store. Microsoft может передавать разработчику сводную статистику, например число установок и отчёты о сбоях.

Кнопки «Поддержать» и «Сообщить об ошибке» открывают в браузере Boosty и GitHub; у этих сайтов свои правила.

## Что вы контролируете

- Запомненные слова можно посмотреть и удалить в настройках, в разделе словаря.
- Все данные можно сохранить в файл, а программу в любой момент поставить на паузу через значок в трее.
- Чтобы удалить всё: версию из Microsoft Store просто удалите, Windows сотрёт и её данные. Версию с GitHub удалите и сотрите папку `%APPDATA%\SmartSwitcher` (и `%LOCALAPPDATA%\SmartSwitcher`, если скачивали нейросеть).

Программа не предназначена для детей и сознательно не собирает их данные.

## Изменения и связь

Если политика изменится, новый текст и дата появятся на этой странице. Вопросы: [Issues](https://github.com/dyukovdan/smart-switcher-releases/issues). Не пишите там личные данные: обращения видны всем.

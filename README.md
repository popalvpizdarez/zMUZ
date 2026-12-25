# zMUZ 0.3.0

Найдите фрагмент на волне и зациклите его. Нужен локальный файл без DRM.  
See the waveform and loop a passage in a local track from Apple Music.

![macOS](https://img.shields.io/badge/macOS-14%2B-303747) ![Apple silicon](https://img.shields.io/badge/Apple_silicon-arm64-303747) [![DMG downloads](https://img.shields.io/github/downloads/popalvpizdarez/zMUZ/v0.3.0/zMUZ-0.3.0-macOS-arm64.dmg?label=DMG&color=19866c)](https://github.com/popalvpizdarez/zMUZ/releases/tag/v0.3.0)

[KoSTudio · Установка / Install](https://kostudio.art/downloads/zmuz/installation.html) · [Сообщить об ошибке / Report a bug](https://github.com/popalvpizdarez/zMUZ/issues/new?template=bug.yml) · [Предложить идею / Suggest a feature](https://github.com/popalvpizdarez/zMUZ/issues/new?template=idea.yml)

[Скачать для Mac · Download DMG](https://github.com/popalvpizdarez/zMUZ/releases/download/v0.3.0/zMUZ-0.3.0-macOS-arm64.dmg)  |  [Руководство · Guide](zMUZ-Guide.pdf)

**macOS может заблокировать первый запуск · macOS may block first launch**  
[Установка и предупреждения Apple · Installation and Apple alerts (PDF)](zMUZ-Install.pdf)

![zMUZ + Apple Music MiniPlayer](setup.png)

*Пример расположения окон · Demo layout · [Apple Music](https://support.apple.com/ru-ru/guide/music/mus71d7dcfce/mac)*

[Разрешения macOS · macOS permissions (PDF)](zMUZ-Permissions.pdf)

![Демонстрация / Animated example](demo.gif)

*Иллюстрация работы · Animated example · DMG = GitHub downloads of v0.3.0 for Mac.*

## Волна трека для «Музыки»

Включите в «Музыке» локальный трек без DRM. В примере курсор стоит на 1:29. Волна и BPM демонстрационные.

### Разрешения macOS

Откройте «Системные настройки» → «Конфиденциальность и безопасность». Запустите нужную функцию и подтвердите запрос macOS. Выдавайте доступ только для тех функций, которыми пользуетесь.

- **Автоматизация → Музыка.** Разрешите zMUZ управлять «Музыкой», чтобы получать название трека, путь к файлу и позицию воспроизведения. Этот же доступ нужен для паузы, перемотки и повтора участка.

- **Доступ к аудиофайлу.** Для построения волны нужен локальный файл без DRM. Если «Музыка» не передала путь, откройте «…» → «Выбрать локальный файл…». Если macOS запросит доступ к папке, разрешите только нужную папку в разделе «Файлы и папки».

- **Универсальный доступ.** Нужен только для привязки окна «Музыки» к панели zMUZ. Без него окна можно перемещать отдельно. Для анализа файла не требуются микрофон или запись экрана и системного звука.

Если вы уже отказали, откройте соответствующий раздел и включите приложение. В «Автоматизации» раскройте его и отметьте нужный плеер. Если записи ещё нет, повторите действие в приложении. При запросе macOS перезапустите его.

### Установка на Mac

> Приложение zMUZ бесплатно и не требует ключа. Эта сборка не подписана сертификатом Developer ID и не прошла нотариальную проверку Apple. При первом запуске macOS может сообщить, что не удалось проверить разработчика или проверить приложение на наличие вредоносного ПО.

1. Скачайте zMUZ-0.3.0-macOS-arm64.dmg из раздела Assets этого релиза на GitHub. Закройте предыдущую версию приложения.

2. Если файл в «Загрузках», выполните команду в «Терминале». Сравните все 64 символа результата со значением SHA-256 ниже. Если они различаются, удалите файл. Совпадение подтверждает целостность файла, но не гарантирует его безопасность.

   ~~~sh
   shasum -a 256 ~/Downloads/zMUZ-0.3.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `deb6ae562b1155c083a1bd34b6b92a25e8d4916e8e70c7843dea6fa07f96c100`

3. Откройте DMG, перетащите zMUZ в «Программы» и извлеките образ. Откройте zMUZ из «Программ». Если приложение запустилось, установка завершена.

### Если macOS заблокировала запуск

1. Если macOS не смогла проверить разработчика или приложение, закройте предупреждение. Продолжайте только при доверии к источнику. Откройте меню Apple → «Системные настройки» → «Конфиденциальность и безопасность».

2. Прокрутите до раздела «Безопасность». Рядом с zMUZ нажмите «Открыть», затем «Всё равно открыть». В некоторых версиях кнопка называется «Подтвердить вход». Подтвердите запуск и при запросе введите пароль своего Mac.

3. Кнопка доступна около часа после попытки запуска. Если её нет, снова откройте приложение и вернитесь в настройки. На рабочем Mac обратитесь к администратору. Исключение действует только для этого приложения. Отключать Gatekeeper не нужно.

> **Если macOS сообщает, что приложение повреждено, навредит компьютеру или содержит вредоносное ПО, не открывайте его и не добавляйте исключение.**

[Инструкция Apple](https://support.apple.com/ru-ru/guide/mac-help/mh40616/mac)

**Первый запуск**  
Включите локальный трек в приложении «Музыка». zMUZ покажет волну, текущую позицию и сетку долей. Нажмите ⌘L, чтобы снять защиту перемотки, затем щёлкните на волне.

**Возможности**  
Поставьте метку сочетанием ⌘D. Для повтора участка дважды щёлкните с зажатой ⌘. В меню «…» можно установить модуль удаления вокала. Для загрузки нужны интернет и 6 ГБ свободного места.

**Требования.** Mac с чипом Apple и macOS 14.0 или новее. Анализ аудио выполняется на Mac.

**Статистика и поддержка**  
С вашего согласия приложение отправит на kostudio.art название и случайный номер первого запуска. Счётчик хранит название и хеш номера. Отказ не влияет на функции. Крестик закрывает Donate до перезапуска. Откройте или скопируйте адрес, чтобы отключить напоминание. Donate останется в меню.

## Waveform companion for Music

Play a local DRM-free track in Music. The playhead is at 1:29. The waveform and BPM are illustrative.

### macOS permissions

Open System Settings → Privacy & Security. Use the feature to trigger its macOS prompt. Allow only the permissions for features you use.

- **Automation → Music.** Allow zMUZ to control Music to read the track title, file location and playback position. Pause, seeking and loops use the same permission.

- **Audio file access.** The waveform requires a local file without DRM. If Music cannot supply a path, open the “…” menu and choose a local file. If macOS prompts for folder access, allow only the relevant folder under Files & Folders.

- **Accessibility.** Only needed to move the Music window together with zMUZ. Otherwise you can move each window separately. File analysis does not require microphone, screen or system audio recording access.

If you previously declined, enable the app in the relevant section. Under Automation, expand the app and enable the player. If it is missing, use the feature again. Relaunch the app if macOS asks.

### Install on Mac

> zMUZ is free and requires no activation key. This build has no Apple Developer ID signature or Apple notarization. On first launch, macOS may say it cannot verify the developer or check the app for malicious software.

1. Download zMUZ-0.3.0-macOS-arm64.dmg from Assets in this GitHub release. Quit the previous version of the app.

2. If the file is in Downloads, run this command in Terminal. Compare all 64 characters of the result with the SHA-256 value below. Delete the file if they differ. A match confirms file integrity but does not guarantee safety.

   ~~~sh
   shasum -a 256 ~/Downloads/zMUZ-0.3.0-macOS-arm64.dmg
   ~~~
   SHA-256  
   `deb6ae562b1155c083a1bd34b6b92a25e8d4916e8e70c7843dea6fa07f96c100`

3. Open the DMG, drag zMUZ into Applications and eject the disk image. Open zMUZ from Applications. If it starts, installation is complete.

### If macOS blocks the app

1. If macOS cannot verify the developer or check the app, dismiss the alert. Continue only if you trust the source. Open the Apple menu → System Settings → Privacy & Security.

2. Scroll down to Security. Find zMUZ, click Open Anyway and confirm by clicking Open. Enter your Mac login password if prompted.

3. The button is available for about an hour after the launch attempt. If missing, try opening the app again and return to Settings. On a managed Mac, contact your administrator. The exception applies only to this app. Leave Gatekeeper enabled.

> **If macOS says the app is damaged, will harm your computer or contains malware, do not open it or add an exception.**

[Apple Support](https://support.apple.com/en-us/guide/mac-help/mh40616/mac)

**Getting started**  
Play a local track in Music to see its waveform, playhead and beat grid. Press ⌘L to unlock seeking and click the waveform to jump.

**Features**  
Press ⌘D to add a cue. Command-double-click to loop a section. The optional vocal separation module is in the “…” menu. Its installer needs internet access and 6 GB of free space.

**Requirements.** Apple silicon Mac with macOS 14.0 or later. Audio analysis runs on your Mac.

**Statistics and support**  
With consent, the app sends its name and a random first-launch ID to kostudio.art. The counter stores the name and a hash of the ID. Declining has no effect on features. Close Donate until next launch or open or copy a wallet address to stop reminders. Donate stays in the app menu.

[Apple · Безопасность macOS / macOS security](https://support.apple.com/en-us/102445)

© 2026 Kirill Kost aka 40a · KoSTudio.art

## Ещё от KoSTudio · More apps

- [zMIX](https://github.com/popalvpizdarez/zMIX) — Плавно переключайте звук между двумя приложениями, например «Музыкой» и VLC. Crossfade between two Mac apps, such as Apple Music and VLC.
- [zPAD](https://github.com/popalvpizdarez/zPAD) — Запустите джингл. Музыка станет тише и вернётся к прежней громкости в конце. Trigger a jingle and let the music dip until it ends.

[Все приложения / All apps](https://kostudio.art/apps/) · [Поддержать разработку / Support development](https://github.com/popalvpizdarez/popalvpizdarez/blob/main/SUPPORT.md)

## Планы и версии · Roadmap and versions

[История версий / Release history](https://github.com/popalvpizdarez/zMUZ/releases) · [Открытые вопросы / Open issues](https://github.com/popalvpizdarez/zMUZ/issues)

Сейчас собираем отзывы о работе на разных версиях macOS. В предложении опишите, что вы делаете и на каком шаге возникает трудность.  
We’re collecting compatibility reports across macOS versions. Tell us what you tried and where you got stuck.

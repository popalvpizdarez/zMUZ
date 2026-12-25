# zMUZ 0.3.0

[Скачать для Mac · Download DMG](https://github.com/popalvpizdarez/zMUZ/releases/download/v0.3.0/zMUZ-0.3.0-macOS-arm64.dmg)  |  [Руководство · Guide](zMUZ-Guide.pdf)

**macOS может заблокировать первый запуск · macOS may block first launch**  
[Установка и предупреждения Apple · Installation and Apple alerts (PDF)](zMUZ-Install.pdf)

![zMUZ · Демо / Demo](screen.png)

## Волна трека для «Музыки»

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

**Требования и разрешения**  
Apple silicon · macOS 14.0+  /  Разрешите автоматизацию «Музыки». Для анализа нужен доступный локальный файл без DRM. Для привязки окон нужен «Универсальный доступ». Обработка аудио выполняется на Mac.

**Статистика и поддержка**  
С вашего согласия приложение отправит на kostudio.art название и случайный номер первого запуска. Счётчик хранит название и хеш номера. Отказ не влияет на функции. Крестик закрывает Donate до перезапуска. Откройте или скопируйте адрес, чтобы отключить напоминание. Donate останется в меню.

## Waveform companion for Music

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

**Requirements and permissions**  
Apple silicon · macOS 14.0+  /  Allow Automation for Music. Analysis requires a readable local file without DRM. Linking windows requires Accessibility access. Audio processing runs on your Mac.

**Statistics and support**  
With consent, the app sends its name and a random first-launch ID to kostudio.art. The counter stores the name and a hash of the ID. Declining has no effect on features. Close Donate until next launch or open or copy a wallet address to stop reminders. Donate stays in the app menu.

[Apple · Безопасность macOS / macOS security](https://support.apple.com/en-us/102445)

© 2026 Kirill Kost aka 40a · KoSTudio.art

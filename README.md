# Ключ для Happ и INCY: где взять и как подключить

В Happ и INCY нет своих серверов: страны появятся, когда вы добавите ключ. Здесь по шагам показано, где взять ключ, как добавить его на телефоне, компьютере и телевизоре, какой файл скачать с GitHub и что делать с ошибками. Проверено 25 декабря 2026 года.

**Ключ на 5 дней бесплатно.** NexelVPN даёт 100 ГБ на одно устройство, карта не нужна:

- [получить ключ на сайте](https://nexelvpn.ru/auth?from=gh-klyuch) — понадобится только почта;
- [получить ключ в Telegram](https://t.me/nexel_vpn_bot?start=c_post_github) — нажмите «🎁 Попробовать бесплатно».

Гайд ведёт команда [NexelVPN](https://nexelvpn.ru/). Мы выдаём ключи. Приложения делаем не мы, и с их разработчиками мы не связаны.

## Содержание

- [Ключ, код или ссылка: что вставлять](#ключ-код-или-ссылка-что-вставлять)
- [Как добавить ключ](#как-добавить-ключ)
- [Какой файл скачать](#какой-файл-скачать)
- [Как выбрать файл на странице GitHub](#как-выбрать-файл-на-странице-github)
- [Если GitHub не открывается](#если-github-не-открывается)
- [Как проверить файл](#как-проверить-файл)
- [Windows: Happ](#windows-happ)
- [Windows: INCY](#windows-incy)
- [Windows: v2RayTun](#windows-v2raytun)
- [Mac](#mac)
- [Linux](#linux)
- [Android: INCY](#android-incy)
- [Android: Happ (APK)](#android-happ-apk)
- [Android: v2RayTun](#android-v2raytun)
- [iPhone и iPad](#iphone-и-ipad)
- [Телевизор](#телевизор)
- [Если не подключается](#если-не-подключается)
- [Вопросы](#вопросы)

## Ключ, код или ссылка: что вставлять

| Что у вас | Что это | Что с этим делать |
|---|---|---|
| `https://…` | Ссылка подписки: все страны сразу, список обновляется сам | Вставить в Happ или INCY |
| `vless://…`, `trojan://…`, `hysteria2://…` | Ключ на один сервер | Тоже вставить, в списке появится одна строка |
| `happ://…` | Ссылка для Happ | Нажать на неё там, где установлен Happ |
| QR-код | Та же ссылка, только картинкой | Отсканировать внутри приложения, а не обычной камерой |
| Цифры из письма | Код для входа на сайт | В приложение не вставлять |

Копируйте ключ кнопкой, а не выделением: если потеряется хоть один знак, ключ не добавится. Подробнее: [ключ для Happ](https://nexelvpn.ru/klyuch-dlya-happ), [ключ для INCY](https://nexelvpn.ru/incy-klyuch), [ссылка для Happ](https://nexelvpn.ru/happ-ssylka).

## Как добавить ключ

Быстрее всего кнопкой: в кабинете NexelVPN нажмите «Подключить устройство», выберите своё, потом «Приложение установлено» и «Добавить в Happ» или «Добавить в INCY». Приложение откроется и само примет ключ.

![Кабинет NexelVPN на телефоне: кнопки «Добавить в Happ», «Добавить в INCY», «Скопировать ссылку» и «QR-код»](img/klyuch-kabinet.png)

Если ключ от другого сервиса или кнопка не сработала, скопируйте ссылку и вставьте её сами:

| Устройство | Приложение | Куда нажать |
|---|---|---|
| Android | INCY | «Вставить» на главном экране. [По шагам](#android-incy) |
| Android | Happ | «Из буфера» внизу, пока список пуст. [По шагам](#android-happ-apk) |
| Windows | Happ | Ctrl+V в окне программы. [По шагам](#windows-happ) |
| Mac | Happ | ⌘V в окне программы. [По шагам](#mac) |
| iPhone | Happ или INCY, если уже стоит | В Happ «+» вверху справа, в INCY «Вставить». [Подробнее](#iphone-и-ipad) |
| Телевизор | Happ или INCY | Ключ отправляют с телефона. [Подробнее](#телевизор) |

После этого нажмите на название страны, а потом на большую круглую кнопку.

## Какой файл скачать

| Устройство | Приложение | Файл | Размер |
|---|---|---|---|
| Windows 10 и 11 | Happ 4.8.17 | [setup-Happ.x64.exe](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/setup-Happ.x64.exe) | 121 МБ |
| Windows 10 и 11 | INCY 3.9.12 | [incy-windows-setup.exe](https://github.com/INCY-DEV/incy-platforms/releases/latest/download/incy-windows-setup.exe) | 125 МБ |
| Windows 10 и 11 | v2RayTun 3.10.15 | [v2RayTun_Setup.exe](https://storage.v2raytun.com/v2RayTun_Setup.exe) | 60 МБ |
| Windows на ARM | Happ 4.8.17 | [setup-Happ.arm64.exe](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/setup-Happ.arm64.exe) | 88 МБ |
| Mac, macOS 13 и новее | Happ 4.8.17 | [Happ.macOS.universal.dmg](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/Happ.macOS.universal.dmg) | 149 МБ |
| Ubuntu, Debian, Mint | Happ 4.8.17 | [Happ.linux.x64.deb](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/Happ.linux.x64.deb) | 82 МБ |
| Fedora, Red Hat | Happ 4.8.17 | [Happ.linux.x64.rpm](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/Happ.linux.x64.rpm) | 108 МБ |
| Arch, Manjaro, CachyOS | Happ 4.8.17 | [Happ.linux.x64.pkg.tar.zst](https://github.com/Happ-proxy/happ-desktop/releases/latest/download/Happ.linux.x64.pkg.tar.zst) | 81 МБ |
| Android 7 и новее | INCY 4.0.8 | [Incy.apk](https://github.com/INCY-DEV/incy-platforms/releases/latest/download/Incy.apk) | 62 МБ |
| Android 5 и новее | Happ 4.13.0 | [Happ.apk](https://github.com/Happ-proxy/happ-android/releases/latest/download/Happ.apk) | 66 МБ |

Файлы Happ и INCY лежат на страницах разработчиков: [Happ-proxy](https://github.com/Happ-proxy) и [INCY-DEV](https://github.com/INCY-DEV). Установщик v2RayTun — на сервере его разработчика. Файлы с других страниц могут быть старыми или изменёнными.

Остальные версии и как отличить подделку: [скачать Happ](https://nexelvpn.ru/happ-skachat), [скачать INCY](https://nexelvpn.ru/incy-skachat), [скачать v2RayTun](https://nexelvpn.ru/v2raytun-skachat).

### Как выбрать файл на странице GitHub

- Берите выпуск с зелёной отметкой **Latest**. Отметка **Pre-release** стоит у тестовых версий.
- Файлы лежат внизу выпуска, в разделе **Assets**. Если список свёрнут, нажмите на него.
- **Source code** — это исходный код. Установить программу из этого архива нельзя.
- На обычном компьютере с Windows нужен файл с `x64` в названии. `arm64` — для ноутбуков на процессоре Snapdragon.

Happ есть и в каталогах программ, там он ставится одной командой:

```bash
winget install Happ.Happ       # Windows 10 и 11
brew install --cask happ       # Mac, если стоит Homebrew
```

### Если GitHub не открывается

У разработчика Happ есть запасной адрес, он указан в описании на его странице GitHub. Версия там бывает немного старше: после установки приложение можно обновить.

| Система | Запасная ссылка |
|---|---|
| Windows 10 и 11 | [Happ для Windows](https://files-hub.com/download/windows/latest?arch=x64) |
| Android | [Happ для Android](https://files-hub.com/download/android/latest?arch=universal) |
| Mac | [Happ для Mac](https://files-hub.com/download/macos/latest?arch=universal) |
| Ubuntu, Debian, Mint | [Happ для Linux](https://files-hub.com/download/linux/latest?arch=x64&package=deb) |

### Как проверить файл

На странице выпуска рядом с каждым файлом показана контрольная сумма: `sha256` и длинный ряд букв и цифр. Посчитайте её у скачанного файла и сравните:

```bash
certutil -hashfile setup-Happ.x64.exe SHA256       # Windows
shasum -a 256 Happ.macOS.universal.dmg             # Mac
sha256sum Happ.linux.x64.deb                       # Linux
```

Совпали все знаки — у вас тот же файл, что у разработчика. Не совпали — удалите его и скачайте заново.

Файл с запасной ссылки сверяйте с выпуском той же версии, а не с последним: у каждой версии своя сумма. Для компьютера сейчас это [выпуском 4.8.11](https://github.com/Happ-proxy/happ-desktop/releases/tag/4.8.11), для Android — [4.11.2](https://github.com/Happ-proxy/happ-android/releases/tag/4.11.2).

## Windows: Happ

1. Установите `setup-Happ.x64.exe`.
2. Скопируйте ключ.
3. Откройте Happ и нажмите Ctrl+V в списке серверов или «Из буфера», пока список пуст.
4. Нажмите на название страны, потом на большую круглую кнопку.

В браузере VPN работает, а в другой программе нет? Переключите Happ с режима «Прокси» на TUN: тогда VPN заработает для всех программ. Подробнее: [гайд по Happ для Windows](https://github.com/belk67/happ-na-windows-gaid) и страница [Happ на ПК](https://nexelvpn.ru/happ-na-pk).

## Windows: INCY

1. Установите `incy-windows-setup.exe`. Нет прав на установку — возьмите [архив](https://github.com/INCY-DEV/incy-platforms/releases/latest/download/incy-windows-portable.zip) и распакуйте его в отдельную папку.
2. Скопируйте ключ и нажмите в INCY «Вставить».
3. Щёлкните по стране, потом по большой круглой кнопке.

Разработчик сам называет версию для компьютера ранней (pre-alpha). Если она вам не подошла, добавьте тот же ключ в Happ. Подробнее: [INCY на ПК](https://nexelvpn.ru/incy-na-pk).

## Windows: v2RayTun

1. Скачайте [установщик с сервера разработчика](https://storage.v2raytun.com/v2RayTun_Setup.exe) и запустите. Понадобятся права администратора.
2. После первого запуска список пустой — это нормально, ключа ещё нет.
3. Скопируйте ключ. В v2RayTun щёлкните «+» в правом верхнем углу и выберите «Импорт из буфера обмена». Ключа нет? Вот [где его взять](https://nexelvpn.ru/v2raytun-klyuch).
4. Выберите страну и включите соединение.

Подробнее: [v2RayTun на ПК](https://nexelvpn.ru/v2raytun-na-pk).

## Mac

1. Откройте `Happ.macOS.universal.dmg` и перетащите Happ в «Программы».
2. Скопируйте ключ и нажмите в Happ ⌘V.
3. Нажмите на название страны, потом на большую круглую кнопку. Если Mac спросит разрешение, согласитесь.

Подробнее: [VPN на Mac](https://nexelvpn.ru/vpn-na-mac).

## Linux

Откройте терминал в папке со скачанным файлом и выполните команду для своей системы:

```bash
sudo apt install ./Happ.linux.x64.deb          # Ubuntu, Debian, Mint
sudo dnf install ./Happ.linux.x64.rpm          # Fedora
sudo pacman -U ./Happ.linux.x64.pkg.tar.zst    # Arch, Manjaro, CachyOS
```

Ключ вставляют через Ctrl+V. Файлы для ARM64, пакет из AUR и ошибки запуска: [Happ на Linux](https://nexelvpn.ru/happ-na-linux).

## Android: INCY

1. Установите INCY из Play Маркета (разработчик INCY-DEV) или из файла [Incy.apk](https://github.com/INCY-DEV/incy-platforms/releases/latest/download/Incy.apk).
2. Если INCY покажет приветствие, нажмите «Пропустить».
3. Скопируйте ключ и нажмите в INCY «Вставить».
4. Коснитесь страны, потом большой круглой кнопки. Телефон спросит разрешение на VPN — нажмите «ОК».

Подробнее: [INCY на Android](https://nexelvpn.ru/incy-na-android).

## Android: Happ (APK)

1. Скачайте [Happ.apk](https://github.com/Happ-proxy/happ-android/releases/latest/download/Happ.apk). В Play Маркете Happ сейчас нет, а приложения с похожими названиями — это не он.
2. Откройте файл. Если телефон спросит, разрешите установку из этого источника.
3. Скопируйте ключ и откройте Happ. Список пуст — нажмите внизу «Из буфера». Уже есть другая подписка — нажмите «+» вверху справа, потом «Вставить из буфера обмена».
4. Нажмите на название страны, потом на большую круглую кнопку. В окне «Запрос на подключение» нажмите «ОК».

Открылся экран с кодом? Вы нажали на стрелку справа от страны. Вернитесь назад и нажмите на её название.

Подробнее: [Happ на Android](https://nexelvpn.ru/happ-na-android).

## Android: v2RayTun

Установите v2RayTun из Play Маркета, скопируйте ключ и добавьте его через «+» из буфера обмена. Дальше как в Happ: страна, подключение, «ОК».

## iPhone и iPad

- **Happ или INCY уже стоит.** Не удаляйте: в российском App Store их сейчас нет, а ключ в них работает.
- **Приложения нет.** Откройте страницу [«VPN на iPhone»](https://nexelvpn.ru/vpn-na-iphone): там бесплатное приложение из App Store и шаги с названиями кнопок.

В первый раз айфон попросит разрешить VPN и ввести код-пароль. Не подключается? [Проверки для айфона](https://nexelvpn.ru/vpn-ne-rabotaet-na-iphone).

## Телевизор

На Android TV, Яндекс ТВ и Салют ТВ Happ ставят с флешки из файла `Happ.apk`, на Apple TV — из App Store: там есть версия для телевизора. Набирать ключ пультом не нужно: его отправляют с телефона. По шагам: [Happ на телевизоре](https://nexelvpn.ru/happ-na-televizor), [INCY на телевизоре](https://nexelvpn.ru/incy-na-televizor).

## Если не подключается

| Что видите | Что сделать |
|---|---|
| Список серверов пустой | Скопируйте ключ целиком и вставьте ещё раз |
| «Ни одна конфигурация не была выбрана» | Добавьте ключ, нажмите на страну в списке, потом на круглую кнопку |
| VPN включён, а сайты не открываются | Выберите другую страну, потом смените сеть: Wi-Fi на мобильный интернет или наоборот |
| Happ в Windows пишет «1060» | [Ошибка 1060: что делать](https://nexelvpn.ru/happ-oshibka-1060) |
| «Критическая ошибка Xray Core» | [Ошибка ядра в Happ](https://nexelvpn.ru/happ-oshibka-yadra) |
| Happ пишет «тайм-аут» | [Тайм-аут в Happ](https://nexelvpn.ru/happ-taym-aut) |
| INCY показывает ошибку | [Таблица сообщений INCY](https://nexelvpn.ru/incy-ne-rabotaet-chto-delat) |
| Ничего не помогло | [VPN не работает: проверки по порядку](https://nexelvpn.ru/vpn-ne-rabotaet) |

## Вопросы

**Есть ли бесплатный ключ для Happ?** Да, пробный: у NexelVPN он на 5 дней и 100 ГБ. Ключи из открытых списков тоже бесплатные, но такой ключ достаётся сразу многим и может перестать работать без предупреждения.

**Сколько стоит ключ потом?** У NexelVPN от 199 ₽ в месяц, каждая оплата разовая. Сами приложения Happ, INCY и v2RayTun бесплатные.

**Можно ли создать ключ самому?** Да, если у вас есть свой сервер за границей: ключ появится в его панели управления. Без сервера ключ не создать, ведь это адрес, по которому подключается приложение.

**Один ключ подойдёт для разных приложений?** Да, ссылку `https://` принимают все приложения из этого гайда. Сколько устройств может работать одновременно, зависит от тарифа. Пробный ключ NexelVPN рассчитан на одно.

**Что выбрать, Happ или INCY?** Разница по пунктам: [INCY или Happ](https://nexelvpn.ru/incy-ili-happ).

**Как поделиться подпиской с близкими?** Отправьте им ту же ссылку или покажите QR-код, если тариф рассчитан на несколько устройств. По шагам: [как поделиться подпиской Happ](https://nexelvpn.ru/kak-podelitsya-happ).

**Можно ли раздать VPN с телефона на ноутбук?** Точка доступа телефона отдаёт обычный интернет, без VPN. Проще поставить приложение на ноутбук и вставить тот же ключ: [как раздать VPN](https://nexelvpn.ru/kak-razdat-vpn).

**Что значит каждая настройка в Happ и INCY?** Разобрали в отдельной памятке, там же — перенос подписки с телефона на компьютер: [настройка Happ и INCY](https://gist.github.com/belk67/f377307e5410201edf976b759f2bf5b8).

**Что такое INCY?** Бесплатное приложение для VPN-ключей, как и Happ. Подробнее: [что такое INCY](https://nexelvpn.ru/chto-takoe-incy).

**Как перенести VPN на новый телефон?** Поставьте приложение и вставьте тот же ключ. По шагам: [перенести VPN](https://nexelvpn.ru/perenesti-vpn).

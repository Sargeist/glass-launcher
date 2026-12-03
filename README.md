# Glass Launcher

Лаунчер для Android TV и Google TV в стиле «жидкого стекла»: без рекламы и рекомендаций Google, всё лишнее можно скрыть. Работает на Android 8.0 и новее, проверен на TCL 43P7L.

## Скачать

Последняя версия: **[GlassLauncher.apk](https://github.com/Sargeist/glass-launcher/raw/main/GlassLauncher.apk)**

## Установка без флешки

1. На телевизоре установите из Google Play приложение **Downloader** (AFTVnews).
2. В «Настройки → Система → Об устройстве» нажмите 7 раз на «Сборка», чтобы включить режим разработчика.
3. В «Настройки → Приложения → Безопасность и ограничения → Неизвестные источники» разрешите установку для Downloader.
4. В Downloader введите `github.com/Sargeist/glass-launcher/raw/main/GlassLauncher.apk` и установите файл.

Можно и с телефона, через приложение **Send Files to TV**.

## Обновления

Лаунчер сам проверяет новые версии раз в 6 часов. Когда она выходит, появляется подсказка, а в «Настройки → Об устройстве» кнопка «Установить обновление». Достаточно нажать её и подтвердить установку. Настройки сохраняются.

## Сделать главным экраном

Google TV не даёт выбрать другой лаунчер в настройках. Варианты:
- приложение **Button Mapper**: назначить на кнопку «Домой» запуск Glass Launcher;
- через ADB: `adb shell pm disable-user --user 0 com.google.android.apps.tv.launcherx` (вернуть: `adb shell pm enable com.google.android.apps.tv.launcherx`). Делайте это, только если понимаете, что делаете.

## Для автора: как выпустить обновление

1. Увеличить `versionCode`/`versionName` в `build.gradle` и `Launcher.VERSION`, собрать и подписать тем же ключом.
2. Заменить `GlassLauncher.apk` и поднять `version` в `version.json`.

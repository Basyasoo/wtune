# wTune

В этом репозитории лежат только готовые сборки и сведения о релизах. Исходный код здесь не публикуется.

## Загрузки

| Платформа | Ссылка | Обновления |
|:----------|:-------|:-----------|
| Android | [Скачать APK](https://github.com/Basyasoo/wtune/releases/latest/download/wTune.apk) | Релизный канал |
| Windows | [Скачать установщик](https://github.com/Basyasoo/wtune/releases/latest/download/wTune-Setup.exe) | Релизный канал |

## Релизы

Каждый релиз содержит `wTune.apk`, `wTune-Setup.exe`, SHA-256 файлы и `version.json`.

Текущий релиз — `v1.0.1` с Android `versionCode=101`.

Перед установкой проверяйте контрольную сумму рядом с файлом. Android принимает обновление только с той же подписью приложения.

В `v1.0.0` Windows installer подписан локальным тестовым Authenticode-сертификатом. Для проверки на другом компьютере импортируйте `wTune-Test-Signing.cer` в доверенные издатели. Для production нужен сертификат доверенного издателя.

Android updater `1.0.0+100` проверяет `version.json` и APK прямо в GitHub Releases. Для теста `1.0.0 → 1.0.1` нужен следующий APK с `versionCode=101`, той же подписью и новым GitHub-релизом.

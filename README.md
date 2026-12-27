# wTune

В этом репозитории лежат только готовые сборки и сведения о релизах. Исходный код здесь не публикуется.

## Загрузки

| Платформа | Ссылка | Обновления |
|:----------|:-------|:-----------|
| Android | [Скачать APK](https://github.com/Basyasoo/wtune/releases/latest/download/wTune.apk) | Релизный канал |
| Windows | [Скачать установщик](https://github.com/Basyasoo/wtune/releases/latest/download/wTune-Setup.exe) | Релизный канал |

## Релизы

Каждый релиз содержит `wTune.apk`, `wTune-Setup.exe`, SHA-256 файлы и `version.json`.

Перед установкой проверяйте контрольную сумму рядом с файлом. Android принимает обновление только с той же подписью приложения.

В `v1.0.0` Windows installer подписан локальным тестовым Authenticode-сертификатом. Для проверки на другом компьютере импортируйте `wTune-Test-Signing.cer` в доверенные издатели. Для production нужен сертификат доверенного издателя.

Android updater текущей native-сборки использует staging-канал `wtune.app/downloads/android/` и не переключается на GitHub автоматически. Для теста `1.0.0 → 1.0.1` нужен следующий APK с увеличенным `versionCode`, той же подписью и обновлённым staging-манифестом.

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

Текущий Windows installer ещё не подписан Authenticode-сертификатом, поэтому автоматическая установка обновлений Windows будет включена после подписи сборки. Android updater текущей сборки использует staging-канал `wtune.app/downloads/android/` и не переключается на GitHub автоматически.

# FloatChat Releases

Публичный канал обновлений FloatChat для Android.

Этот репозиторий предназначен **только для релизных APK и манифеста обновлений**. Исходный код приложения находится в приватном репозитории [fembou20-wq/FloatChat](https://github.com/fembou20-wq/FloatChat).

## Файлы

- `latest.json` — актуальная версия и SHA-256 APK.
- APK-файлы — прикрепляются к GitHub Releases как assets, а не коммитятся в Git.

## HTTPS endpoint

Приложение читает манифест по адресу:

`https://raw.githubusercontent.com/fembou20-wq/FloatChat-Releases/main/latest.json`

## Формат latest.json

```json
{
  "schemaVersion": 1,
  "enabled": true,
  "versionCode": 122,
  "versionName": "2.0.0-alpha74",
  "apkUrl": "https://github.com/fembou20-wq/FloatChat-Releases/releases/download/v2.0.0-alpha74/FloatChat-alpha74.apk",
  "sha256": "64 lowercase hexadecimal characters",
  "releaseNotes": "Краткое описание"
}
```

- `versionCode` должен строго возрастать.
- `apkUrl` должен быть HTTPS URL релизного APK.
- `sha256` — SHA-256 точных байтов APK.
- `enabled=false` отключает выдачу обновления до публикации проверенного APK.

## Безопасность подписи

Каждый APK должен быть подписан одним и тем же постоянным release-сертификатом, что и ранее установленная версия. Android откажется обновлять APK с другой подписью. Не публикуйте debug APK, если он подписан другим debug keystore.

Не размещайте здесь keystore, пароли, токены или другие секреты. SHA-256 обнаруживает повреждение файла; проверка подписи Android остаётся обязательной защитой подмены приложения.

Обычное Android-приложение не устанавливает APK незаметно. FloatChat может автоматически проверить версию и скачать файл, а затем открыть системный установщик после нажатия пользователя.

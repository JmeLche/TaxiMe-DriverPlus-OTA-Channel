# TaxiMe Driver+ · OTA Channel

Този канал разпространява само одобрени, подписани актуализации за
`bg.codex.taxime.api102`. Изходният код, Git историята и signing ключът
остават в частните хранилища.

Планиран формат на release `vX.Y`:

- `TaxiMe-DriverPlus-API102-vX.Y.apk`
- `SHA256SUMS.txt`
- `version.json` с версия, размер, SHA-256 и HTTPS адрес на APK.

Updater-ът проверява SHA-256, пакет, versionCode и сертификата на APK
преди системната инсталация. Четенето на този канал не изисква GitHub вход.

**Статус: v3.1 е публикувана с подписан APK, SHA256SUMS.txt и version.json. От тази версия Google Routes ключът се задава локално на всеки телефон и не се вгражда в публичния APK.

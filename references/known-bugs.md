# radoneye-esp32 — Known issues + Bugs/quirks

Извлечено из `SKILL.md` при lean-рефакторе #CTX-4 (2026-07-11), провенанс verbatim.
Два HARD-пункта (`.bin` не публиковать; switch Народмона `restore_mode: ALWAYS_OFF`)
продублированы кратко в SAFETY-CORE блоке SKILL.md — здесь полные тела.

## Known issues / нюансы

- **ESPHome 2026.1+**: убрали `api: password:` — нужен `api: encryption: key:` (base64 32 байта).
- **ESPHome 2026.x**: для `sensor: ble_client` обязателен `type: characteristic`.
- **`text_sensor: ble_client`** не поддерживает `lambda` — для hex используется
  `text_sensor: template` + `publish_state` из sensor-lambda.
- **MAC placeholder**: при первом написании в `secrets.yaml` MAC должен быть валидным hex
  (например `00:00:00:00:00:01`), иначе `esphome config` падает на парсинге.
- **BLE+WiFi одновременно**: `wifi: power_save_mode: none` критично, иначе BLE-разрывы.
- **Уникальность имён entities**: ESPHome нормализует кириллицу и emoji к `_` для ASCII ID.
  Два entity с именами только из emoji/кириллицы дают одинаковый ID и `Duplicate entity`
  ошибку. Решение — в каждое имя добавлять уникальный ASCII-токен в `[квадратных скобках]`,
  напр. `Остановить скан [scan-stop]`.
- **on_boot priority для runtime MAC**: lambda с `set_address()` ставим в `priority: -300` —
  это после ble_client setup, но желательно до первой попытки auto_connect. Если есть
  гонка — перейти на `auto_connect: false` и `set_enabled(true)` после set_address.

## Bugs/quirks выявленные в прогоне 2026-06-11

- **Captive portal в ESPHome 2026.5.3 не запускается** в комбинации с placeholder SSID
  (`__set_via_phone_captive_portal__`). Поведение: ESP уходит в бесконечный `RETRY_HIDDEN`
  STA-цикл, AP-mode не активируется → телефон ничего не видит. Попытки убрать `ssid:`
  целиком, чтобы получить AP-only — без `ssid:` wifi-компонент **молча** инактивен, AP
  тоже не поднимается. Временно работаем через прямой STA с реальными credentials в
  `secrets.yaml` (NB: эти credentials НЕ должны попасть в публичный repo — `secrets.yaml`
  в `.gitignore`). Корректный captive-portal flow в ESPHome 2026.5.3 — отдельная задача,
  варианты: `improv_serial` (BLE-провижининг через ESP Web Tools) либо альтернативный
  кастомный AP-only код через `external_components`.

- **Кириллица в `name:` сущности** → ESPHome нормализует ID в `text-______________________1`
  (нечитаемо). Решение — на каждой сущности явный `id:` латиницей, name остаётся для UI.
  Сейчас в `radon_gateway.yaml` IDs снова сделаны латиницей (`rssi_radon1`, `mac_atomfast`, и т.д.).

- **Не доверять номеру COM-порта по памяти.** На многих Windows-машинах «соседние»
  COM-номера занимают встроенные звуковые карты (Creative SoundBlaster и т.п.),
  Bluetooth-стек или виртуальные модемы — попытка прошить такой порт даст ошибку
  «port is open» или просто молчание. Всегда определять ESP32 живым запросом:
  ```powershell
  Get-CimInstance Win32_PnPEntity | Where-Object { $_.Name -match 'CH340|CP210|FTDI' }
  ```
  CH340 = ESP32-DevKitC v4 (VID `1A86&7523`), CP210x = старые DevKit и Heltec/TTGO.

- **`esphome upload` после правки YAML — зальёт старый бинарь.** Использовать только
  `esphome run` (compile+upload) после Edit. `upload` — только если уверен что .bin не менялся.

- **BLE single-client инвариант** (касается AtomFast и ряда других): если устройство уже
  подключено к телефонному приложению (AtomSpectra/Mi Home/etc) — ESP32 не сможет
  подключиться. Перед попыткой connect — закрыть приложение на телефоне.

- **`esp32_ble_tracker.scan_parameters.interval == window`**: при `1100ms/1100ms` — 100%
  duty (continuous scan). При попытках сильно сократить window к < 50ms — могут пропадать
  advert редко-«дышащих» устройств (RadonEye Plus2 рекламируется ~ раз в 2с). Текущая
  настройка работает.

- **HARD: бинарники прошивок (.bin / .factory.bin) НЕ публикуются** в этот репозиторий. После
  `esphome compile` файл `.pioenvs/<device>/firmware.bin` содержит WiFi SSID + пароль,
  MAC устройств, OTA-пароль и API encryption key в виде ASCII-строк (любой может
  скачать и `strings firmware.bin`). Стандарт ESPHome-сообщества — выкладывать **только
  YAML + `secrets.example.yaml`**, пользователь собирает у себя со своими секретами.
  Никаких `firmware/bin/` папок в публичном репозитории быть не должно. То же правило
  действует для соседнего проекта
  [`VibeEngineering-LLC/radex-esp32`](https://github.com/VibeEngineering-LLC/radex-esp32).

- **HARD: switch Народмона ВСЕГДА `restore_mode: ALWAYS_OFF`**. В любой ESPHome-прошивке
  с Народмон-инфраструктурой выключатель управления выгрузкой ОБЯЗАН иметь этот
  restore_mode — после reboot/safe-mode/factory_reset/OTA switch гарантированно
  вернётся в OFF. Никаких `RESTORE_DEFAULT_OFF`, `ALWAYS_ON` или отсутствия `restore_mode`
  (default = `RESTORE_DEFAULT_OFF`, который может восстановить ON если пользователь
  забыл выключить перед reboot). Образец — `radon_ha_gateway_c3.yaml` v2.1-step3.

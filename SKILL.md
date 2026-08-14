---
name: radoneye-esp32
version: 0.2.0
description: >-
  RadonEye Plus2/RD200P/Plus3 по BLE: ESPHome-шлюз → HA/narodmon + Python V1-снимок.
  Опкоды whitelist, 0xA0..0xCF = DFU-риск. НЕ для Radex/AtomFast.
---

# RadonEye ESP32 — BLE-шлюз (ESPHome) + Python-клиент V1

Семейство RadonEye Plus2 / RD200P / Plus3. Два уровня работы:
- **Часть 1 — ESPHome-шлюз** (постоянная служба, до 3 приборов, опц. выгрузка на narodmon.ru). Ниже.
- **Часть 2 — Python BLE-клиент V1** (ad-hoc снимок одного прибора): [`references/python_v1_client.md`](references/python_v1_client.md) + [`scripts/radon_snapshot.py`](scripts/radon_snapshot.py).

## ⚠️ SAFETY-CORE (HARD — читать ДО касания прибора/прошивки)

1. **Опкоды whitelist:** `{0x10, 0x50, 0x51, 0x53, 0x54, 0x56, 0x60, 0x61, 0xA4, 0xA6, 0xA8,
   0xAF, 0xE8, 0xE9}`. Диапазон **`0xA0..0xCF` ВНЕ whitelist → DFU-RISK** (прибор уходит в
   загрузчик; recovery = вынуть батарейки ~30 с). Шлюз опрашивает ТОЛЬКО `0x50/0x51`. Полный
   протокол — [`references/plus2_protocol.md`](references/plus2_protocol.md), INC-13.
2. **switch `narodmon_enabled` ОБЯЗАН `restore_mode: ALWAYS_OFF`** (первым параметром после
   `name:`) в любой прошивке с Народмон-инфраструктурой. После reboot/safe-mode/factory_reset/OTA
   гарантированно OFF. Запрещены `RESTORE_DEFAULT_OFF` / `ALWAYS_ON` / отсутствие `restore_mode`.
3. **`.bin`/`.factory.bin` НЕ публиковать** — `strings firmware.bin` вытащит WiFi-пароль, MAC,
   OTA-пароль, API encryption key. В публичный репо только YAML + `secrets.example.yaml`.
4. **WiFi SSID/password НИКОГДА не в YAML/`secrets.yaml`** — заглушки
   `__set_via_phone_captive_portal__`, реальные creds живут в NVS (ввод через captive portal).
   `secrets.yaml` в `.gitignore`.
5. **BLE single-client:** если прибор подключён к телефон-приложению — ESP32 не законнектится.
   Закрыть приложение перед connect.

Полные Known issues + Bugs/quirks — [`references/known-bugs.md`](references/known-bugs.md).

## Актуальная прошивка `radon_ha_gateway_c3.yaml` v2.1-step3 (2026-06-17)

**Плата:** Seeed **XIAO ESP32-C3** (board `seeed_xiao_esp32c3`, framework **arduino** — esp-idf
на Windows без MSYS2 не собирается). Функции: BLE-клиент к Plus2 (опрос `0x50/0x51`),
`bluetooth_proxy`, Web Server v3 + sorting_groups + Basic Auth (`user=radon`), API encryption для HA,
**Народмон-инфраструктура по умолчанию ВЫКЛ** (`http_request` verify_ssl:false timeout 5s; switch
`narodmon_enabled` restore_mode ALWAYS_OFF; button send_now; select method HTTP GET/POST/HTTPS/JSON;
text-метрики `nm_radon/nm_temp/nm_hum`; script `send_narodmon` guarded `wifi.connected` + `!isnan`;
`interval 600s` только при switch=ON). ID Народмона = `esphome::get_mac_address()` (MAC без двоеточий).

Параллельный ESP32-S3 пакет для Radex MR107ion — [`VibeEngineering-LLC/radex-esp32`](https://github.com/VibeEngineering-LLC/radex-esp32)
(`radex_gateway_s3.yaml` step3). Старая `radon_ha_gateway.yaml` (ESP32-DevKitC) — для совместимости.

## Железо и архитектура

Плата ESP32-DevKitC (WROOM-32, CH340C, USB-C, 5V ≥1А, ~100–150 мА средн., пики 240 мА) или XIAO
ESP32-C3. Доп.железа не нужно — всё беспроводное.

```
ESP32 (ESPHome) ─ каждые 10 мин: connect→RadonEye #1 (BLE)→read→disconnect  (×3, последовательно)
                └ опц. HTTP → narodmon.ru
```

**Последовательный** опрос (не параллельный): RadonEye обновляет данные раз в 10 мин, один опрос ~5с.

## RadonEye V1 протокол (краткий)

Полный spec — [`references/v1_protocol.md`](references/v1_protocol.md).

| UUID characteristic | Назначение |
|---|---|
| `00001524-1212-efde-1523-785feabcd123` | TX (write команды) |
| `00001525-1212-efde-1523-785feabcd123` | RX (notify ответы) |

Опрос: connect → subscribe notify `0x1525` → write `0x50` (notify 20B: bytes 2–6 float32 LE = radon
текущий pCi/L) → write `0x51` (bytes 4–6 uptime мин, 12–16 peak pCi/L) → disconnect.
Конвертация: `pCi/L × 37 = Бк/м³`.

## ESPHome компоненты

`esp32_ble_tracker` (обнаружение), `ble_client` (connect + read/write/notify), `http_request`
(narodmon), `interval` (таймер 10 мин). Готового RadonEye-компонента в ядре нет — реализация через
`ble_client` + C++ lambda в `on_connect`.

## Web UI (web_server v3)

`http://radon-gateway.local/` (mDNS) или по IP. Группы: Поиск BLE (фильтр+скан 30s+список
MAC|name|RSSI+3×«MAC Radon N»+«Применить+reboot»), Показания радона (3× sensor Bq/m³), Статус BLE
(3× binary), Имена датчиков (3× text NVS), Опрос (slider 5–60 мин), Народмон (switch+3× text),
Действия (Опросить/Перезагрузить/Сбросить WiFi), RE/Отладка (raw hex + опкоды 0x50/0x51 + произвольный
hex), Диагностика (IP/MAC/SSID/RSSI/uptime).

**BLE-сканер** (без nRF Connect): фильтр имени (дефолт `FR`, RadonEye рекламируется `FR:R…`) → скан
30s → `on_ble_advertise` собирает MAC/имя/RSSI → скопировать в «MAC Radon 1/2/3» → «Применить» (text с
`restore_value` → NVS → reboot) → `on_boot` (priority -300) парсит MAC и `set_address()` до auto_connect.
MAC меняются без перекомпиляции.

**REST helper `esp_api.py`** (дистанц. управление/реверс без USB) — [`references/esp-api-usage.md`](references/esp-api-usage.md).
**RSSI-график на каждый MAC** (template sensor + on_ble_advertise) — [`references/patterns.md`](references/patterns.md).

## Captive portal, OTA, RE-режим

- **Captive portal** — единственный способ ввода WiFi (см. SAFETY-CORE #4). Flow: ESP не смог к
  заглушке → AP «radon-gateway Fallback» (пароль `secrets.yaml: ap_password`) → телефон → ОС
  открывает портал → ввод SSID/pass → NVS → reboot. Сброс WiFi = кнопка factory-reset.
  ⚠️ Captive portal в ESPHome 2026.5.3 не отлажен — см. [`references/known-bugs.md`](references/known-bugs.md).
- **OTA**: USB `esphome upload ... --device COMX`; воздух `--device radon-gateway.local`; либо
  `ota: web_server` (форма загрузки `.bin` в браузере).
- **RE-режим**: `text_sensor` «сырой ответ (hex)», `button` опкоды 0x50/0x51, `text`+`button`
  произвольный hex (без `0x`/пробелов: `50`, `5001AABB`). Только whitelist-опкоды (SAFETY-CORE #1)!

## Ключевые файлы прошивки

Пути относительно корня скилла (`radoneye-esp32/`):

| Файл | Путь |
|---|---|
| Основная прошивка (C3) | `firmware\xiao-esp32-c3\radon_ha_gateway_c3.yaml` |
| Базовая прошивка (DevKitC) | `firmware\esp32-classic\radon_ha_gateway.yaml` |
| Секреты | `firmware\secrets.yaml` (gitignored) |
| Шаблон секретов | `firmware\secrets.example.yaml` |
| REST helper | `scripts\esp_api.py` |
| Python V1-снимок | `scripts\radon_snapshot.py` |

## Команды (ESPHome 2026.5.3, Python 3.12)

```powershell
$esp = "$env:LOCALAPPDATA\Programs\Python\Python312\Scripts\esphome.exe"
$env:PYTHONIOENCODING = "utf-8"; $env:PYTHONUTF8 = "1"
$YAML = "firmware\xiao-esp32-c3\radon_ha_gateway_c3.yaml"

& $esp config  $YAML                 # валидация
& $esp run     $YAML --device COMX   # compile+upload+run (после Edit — только run, НЕ upload!)
& $esp upload  $YAML --device radon-gateway.local   # OTA
```

Build path — ASCII-папка вне проекта (напр. `C:\esp32_build\radon-gateway\`), обход кириллицы в пути.
COM определять live (`Get-CimInstance Win32_PnPEntity | Where Name -match 'CH340|CP210|FTDI'`), не по памяти.

## Reference-файлы

| Файл | Содержимое |
|---|---|
| [`references/plus2_protocol.md`](references/plus2_protocol.md) | Протокол Plus2 (опкоды, поля, INC-13) |
| [`references/v1_protocol.md`](references/v1_protocol.md) · [`v2_protocol.md`](references/v2_protocol.md) | V1/V2 протоколы полностью |
| [`references/python_v1_client.md`](references/python_v1_client.md) | Python BLE-клиент V1 (Часть 2) |
| [`references/frame_layouts.md`](references/frame_layouts.md) · [`known_devices.md`](references/known_devices.md) · [`sources.md`](references/sources.md) · [`temp_humidity_research.md`](references/temp_humidity_research.md) | RE-справочники |
| [`references/esp-api-usage.md`](references/esp-api-usage.md) | REST API esp_api.py (команды + endpoints) |
| [`references/patterns.md`](references/patterns.md) | ESPHome-паттерн RSSI-график |
| [`references/test-plan-full-cycle.md`](references/test-plan-full-cycle.md) | Тест-план полного цикла после прошивки |
| [`references/known-bugs.md`](references/known-bugs.md) | Known issues + Bugs/quirks (полные тела) |
| [`references/history.md`](references/history.md) | Статус 2026-06-11 + следующий шаг + AtomFast 4-я сущность |

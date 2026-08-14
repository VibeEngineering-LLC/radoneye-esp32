# radoneye-esp32 — Статус проекта, следующий шаг, текущее состояние прошивки

Извлечено из `SKILL.md` при lean-рефакторе #CTX-4 (2026-07-11), провенанс verbatim.
Снимок на 2026-06-11; актуальную рабочую прошивку см. в SKILL.md (banner v2.1-step3, 2026-06-17).

## Статус (2026-06-11)

| Шаг | Статус |
|---|---|
| Выбор железа | ✅ ESP32-DevKitC, CH340C, Type-C |
| Архитектура | ✅ последовательный опрос, 3 устройства |
| ESPHome YAML конфиг | ✅ написан, валидация `esphome config` пройдена |
| Web UI v3 + sorting groups | ✅ работает, HTTP 200, ~228 KB |
| RE-режим (hex + опкоды) | ✅ встроен |
| BLE-сканер в UI (без nRF Connect) | ✅ встроен и **подтверждён live** (12 устройств за 30s, включая AtomFast −68 dBm) |
| Runtime MAC через UI (без перекомпиляции) | ✅ встроен |
| REST API helper esp_api.py | ✅ создан |
| **Компиляция и прошивка** | ✅ **2026-06-11**, build через CH340-COM (порт зависит от хоста), IP DHCP в локальной сети |
| **REST API live-тест** | ✅ GET / POST set / POST press подтверждены |
| **RSSI sensor → график в Web UI v3** | ✅ паттерн live, AtomFast −37 dBm обновляется ≈ 1/с |
| **AtomFast как 4-я сущность** | ✅ MAC (placeholder `AA:BB:CC:DD:EE:FF` в публичных файлах), имя редактируется, RSSI-график работает |
| Captive portal | ⚠️ **не отлажен** в ESPHome 2026.5.3 (см. known-bugs.md) |
| MAC-адреса RadonEye | ⬜ задать через UI когда устройства будут в эфире |
| Live-валидация показаний RadonEye | ⬜ ждём включения RadonEye Plus2 в зоне |
| Опрос dose-rate AtomFast | ⬜ нужен реверс service UUID (известна только characteristic UUID) |
| Народмон upload | ⬜ ждёт показаний от любого прибора |

## Следующий шаг

WiFi SSID/password и MAC RadonEye'ев — **всё через телефон/Web UI**, ничего вписывать в
`secrets.yaml` не нужно.

1. `esphome compile firmware\radon_gateway.yaml` — первая сборка ~5 мин (скачивает toolchain).
2. `esphome upload firmware\radon_gateway.yaml --device COMX` — прошивка через USB.
3. Дождаться пока ESP поднимет AP **«radon-gateway Fallback»** (≈30с после старта).
4. На телефоне → подключиться к AP (пароль `radon-fallback-ap` из `secrets.yaml: ap_password`)
   → ОС автоматически откроет captive portal → выбрать домашний WiFi и ввести пароль → ESP
   перезагрузится и подключится.
5. Открыть `http://radon-gateway.local/` (или по IP из роутера) → группа «Поиск BLE
   устройств» → «Запустить скан BLE 30s» → скопировать MAC RadonEye'ев в поля «MAC Radon
   1/2/3» → «Применить MAC и перезагрузить».
6. После reboot: проверить «Статус BLE» (3× connected) → опросить вручную «Опросить сейчас
   [poll]» → проверить «Показания радона».
7. Опционально удалённо: `python scripts\esp_api.py status` / `scan` / `opcode 1 0x50`.

## Текущее состояние прошивки (2026-06-11)

| Параметр | Значение |
|---|---|
| ESPHome | 2026.5.3 (типовой путь `$env:LOCALAPPDATA\Programs\Python\Python312\Scripts\esphome.exe`) |
| Build path | любая ASCII-папка вне проекта, напр. `C:\esp32_build\radon-gateway\` (bypass кириллицы в пути проекта) |
| Целевой YAML | `firmware\xiao-esp32-c3\radon_ha_gateway_c3.yaml` (либо `firmware\esp32-classic\radon_ha_gateway.yaml` для DevKitC) |
| COM-порт ESP32 | определяется live (`Get-CimInstance Win32_PnPEntity | Where Name -match 'CH340|CP210|FTDI'`) — не доверять памяти, всегда сканировать заново перед прошивкой |
| IP в домашней сети | DHCP, SSID `!secret wifi_ssid` |
| mDNS | `radon-gateway.local` ✓ |
| Web UI | `http://radon-gateway.local/` или `http://<dhcp-ip>/` |
| Entities | ~45 (после добавления AtomFast + 4 RSSI) |
| Тест-устройство в эфире | AtomFast (MAC в `!secret atomfast_mac`), −37 dBm стабильно |

### AtomFast как 4-я сущность

Для проверки UX переименования и графиков (RadonEye'и могут быть выключены) добавлен 4-й
условный slot:

| Поле UI | ID | Дефолт |
|---|---|---|
| MAC AtomFast | `mac_atomfast` | `AA:BB:CC:DD:EE:FF` (вписывается через Web UI) |
| Имя AtomFast | `name_atomfast` | `AtomFast` |
| RSSI AtomFast | `rssi_atomfast` | живой, ≈ 1/с при advert |

Опрос dose-rate AtomFast пока **не реализован** — зафиксирован только characteristic UUID
`70BC767E-7A1A-4304-81ED-14B9AF54F7BD` (notify, 0.5 Hz, payload содержит float32 LE dose-rate
в архивной записи на offset 15..18). Service UUID не известен — нужен реверс через nRF Connect
или `on_connect` lambda с обходом service map. См. отдельный публичный проект
[`VibeEngineering-LLC/atomfast-esp32`](https://github.com/VibeEngineering-LLC/atomfast-esp32).

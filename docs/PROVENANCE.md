# Provenance of published facts / Происхождение опубликованных сведений

This journal covers only the facts listed in the table below. It makes no statement about other information in the
repository.
Журнал охватывает только факты из таблицы ниже. Об остальных сведениях репозитория он ничего не утверждает.

## Methods / Способы

| Code | Method / Способ |
|---|---|
| OBS-BLE | Observation of BLE traffic between the author's own device and the official app (Android HCI snoop) / наблюдение обмена BLE своего прибора с официальным приложением (Android HCI snoop) |
| PROBE | Requests sent to the author's own device by the project's own scripts; where stated, compared with the device display / запросы к своему прибору собственными скриптами; где указано — сверка с экраном прибора |
| OSS | Open-source project, list and licences in [references/sources.md](../references/sources.md) / открытый проект (перечень — там же) |
| OWN | Own experiment or observation / собственный эксперимент или наблюдение |

## Log / Журнал

| Fact / Факт | Where / Где | Method | Source / Источник | Date | Verified |
|---|---|---|---|---|---|
| Сервис `00001523-1212-efde-1523-785feabcd123`, запись команд в `1524`, уведомления с `1525` и `1526` | `references/plus2_protocol.md:62-87` | PROBE | полный дамп GATT своего прибора, `scripts/plus2_gatt_dump.py` | 2026-06-15 | yes |
| Ответ на `0x50` — 20 байт; `[2:4]` — текущий радон, uint16 LE, Бк/м³ | `references/plus2_protocol.md:162-195` | PROBE | повторные чтения своего прибора (6 из 6), `scripts/plus2_poll.py` | 2026-06-15 | yes |
| Ответ на `0x50`: `[4:6]` — среднее за 1 сутки, `[6:8]` — за 2 суток | `references/plus2_protocol.md:179-180` | PROBE | совпадение с экраном прибора (336 и 321 Бк/м³) | 2026-06-20 | yes |
| Ответ на `0x50`: `[12:14]` — пиковое значение, `[14:16]` — номер замера | `references/plus2_protocol.md:182-183` | PROBE | сверка с фотографией экрана своего прибора | 2026-06 | yes |
| Ответ на `0x51`: `[4:8]` — наработка в минутах, `[18:20]` — часы мм:сс | `references/plus2_protocol.md:233,238` | PROBE | 7 кадров за 110 с, `scripts/plus2_0x51_probe.py` | 2026-06-15 | yes |
| Ответ на `0x51`: `[12]` — влажность (младшие 7 бит), `[13]` — температура, °C | `references/plus2_protocol.md:235-236` | PROBE | сверка с экраном прибора | 2026-06-20 | yes |
| Команда — 20 байт, второй байт `0x11`; `0x54` — версия и настройки, `0x56` — серийный номер | `references/plus2_protocol.md:339-353` | OBS-BLE | трасса приложения RadonEye+² со своим прибором | 2026-06-15 | yes |
| История: `0x60` — число записей, `0x61` — выгрузка по `1526`; запись 8 байт (время, радон, температура) | `references/plus2_protocol.md:355-384` | OBS-BLE | та же трасса; разбор `scripts/plus2_btsnoop_parse.py` | 2026-06-15 | yes |
| `0x53` — запись настроек (разобрана частично) | `references/plus2_protocol.md:407-426` | OBS-BLE | та же трасса; назначение байтов — гипотеза | 2026-06-15 | partial |
| `0x53` без полезной нагрузки сбрасывает единицы и порог тревоги | `references/plus2_protocol.md:109-115` | OWN | наблюдение на своём приборе, кадр `0x54` до и после | 2026-06-16 | yes |
| Опкоды диапазона `0xA0..0xCF` вне разрешённого списка могут перевести прибор в режим DFU | `references/plus2_protocol.md:105-107` | OWN | инцидент на своём приборе | 2026-06-07 | yes |
| UUID, опкод `0x50` и формат кадра сверены с открытыми проектами | `references/sources.md:11-59` | OSS | sormy/radoneye, romkey/esp32-arduino-ble-radoneye-rd200, jdeath/rd200v2 | 2026-06-15 | yes |
| Назначение опкодов `0xA4`, `0xA6`, `0xA8`, `0xAF` (на Plus2 не подтверждено) | `references/plus2_protocol.md:135-138` | OSS | sormy/radoneye, KNOWLEDGE_V1.md | 2026-12-12 | no |

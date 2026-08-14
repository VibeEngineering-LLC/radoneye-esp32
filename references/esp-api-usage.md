# radoneye-esp32 — REST API для удалённого реверса (esp_api.py)

Извлечено из `SKILL.md` при lean-рефакторе #CTX-4 (2026-07-11), провенанс verbatim.

`scripts\esp_api.py` (внутри проекта-потребителя) — Python обёртка REST API ESPHome
web_server v3. Используется Claude'ом из Bash для дистанционного управления и реверса
BLE-протокола без USB и nRF Connect.

```bash
# В сети с шлюзом:
python esp_api.py status                           # JSON состояние всех клиентов
python esp_api.py scan --filter FR --duration 30   # запустить скан + дождаться
python esp_api.py devices                          # JSON списка найденных
python esp_api.py set-mac 1 AA:BB:CC:DD:EE:FF      # задать MAC
python esp_api.py apply                            # применить + reboot
python esp_api.py opcode 1 0x50                    # отправить опкод, прочитать raw
python esp_api.py send-hex 1 5001AABB              # произвольный hex (только Radon 1)
python esp_api.py raw 1                            # последний hex-ответ Radon N
python esp_api.py events                           # SSE стрим всех state changes
```

Endpoint'ы ESPHome web_server v3 (без auth, в локальной сети):
- `GET  /sensor/<id>` / `/text_sensor/<id>` / `/binary_sensor/<id>` — JSON состояние
- `POST /button/<id>/press`
- `POST /text/<id>/set?value=...`
- `POST /switch/<id>/turn_on|turn_off`
- `POST /number/<id>/set?value=N`
- `GET  /events` — Server-Sent Events live стрим

# radoneye-esp32 — ESPHome-паттерны

Извлечено из `SKILL.md` при lean-рефакторе #CTX-4 (2026-07-11), провенанс verbatim.

## Паттерн «RSSI-график для каждого BLE-устройства»

Добавляет числовой `template sensor` для каждого настроенного MAC и обновляет его из
`esp32_ble_tracker.on_ble_advertise`. ESPHome Web UI v3 рисует sparkline + раскрывает
полный график при клике (стандартное поведение для числовых sensor).

```yaml
sensor:
  - platform: template
    name: "RSSI Radon 1"
    id: rssi_radon1
    unit_of_measurement: "dBm"
    accuracy_decimals: 0
    update_interval: never

esp32_ble_tracker:
  on_ble_advertise:
    - then:
        - lambda: |-
            std::string mac = x.address_str();
            int rssi = x.get_rssi();
            auto pub = [&](const std::string &target, esphome::template_::TemplateSensor *s) {
              if (target.length() != 17 || target == "00:00:00:00:00:00") return;
              if (mac == target) s->publish_state((float) rssi);
            };
            pub(id(mac_radon1).state,   id(rssi_radon1));
            pub(id(mac_atomfast).state, id(rssi_atomfast));
```

Цена в трафике — нулевая (advert приходит и так каждые ~1.1с при
`scan_parameters.interval/window: 1100ms`).

# Third-party notices / Сторонние компоненты

Условия ниже относятся к сторонним частям бинарных прошивок из релизов `v0.1.0` и `v0.1.1`. Собственный код проекта — по `LICENSE`.
The terms below apply to third-party parts of the binary firmware in releases `v0.1.0` and `v0.1.1`. The project's own code is covered by `LICENSE`.

Состав прошивок не сверялся по map-файлам; из версий компонентов в текстах релизов названа только ESPHome 2026.5.3 (релиз `v0.1.0`).
The firmware composition has not been checked against link maps; the only component version recorded in the release notes is ESPHome 2026.5.3 (release `v0.1.0`).

## Прошивки ESPHome / ESPHome firmware

- **ESPHome** — Copyright (c) 2019 ESPHome. C++/runtime — GPL-3.0, Python — MIT. Бинарные прошивки этих релизов распространяются на условиях GPL-3.0 / these binaries are distributed under GPL-3.0. Text: [`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt).
  Соответствующие исходные тексты / corresponding source: этот репозиторий по тегу релиза и https://github.com/esphome/esphome.
- **Arduino core for ESP32** — LGPL-2.1-or-later. https://github.com/espressif/arduino-esp32. Text: [`LICENSES/LGPL-2.1.txt`](LICENSES/LGPL-2.1.txt).
- **ESPAsyncWebServer, AsyncTCP** (веб-сервер) — LGPL-3.0. Text: [`LICENSES/LGPL-3.0.txt`](LICENSES/LGPL-3.0.txt), [`LICENSES/GPL-3.0.txt`](LICENSES/GPL-3.0.txt).
- **ArduinoJson** — MIT, Copyright (c) Benoit Blanchon. Text: [MIT](#mit).

## ESP-IDF и компоненты в составе прошивок / ESP-IDF and bundled components

ESP-IDF (Apache-2.0, Espressif Systems (Shanghai) CO LTD; входит в Arduino core), FreeRTOS (MIT), lwIP (BSD-3-Clause), Mbed TLS (Apache-2.0), wpa_supplicant (BSD-3-Clause), библиотеки Wi-Fi, PHY и Bluetooth от Espressif (Apache-2.0), стек Bluetooth Bluedroid или NimBLE (Apache-2.0), библиотека языка C из тулчейна (лицензии типа BSD) и другие.
Тексты / texts: [`LICENSES/ESP-IDF-components.md`](LICENSES/ESP-IDF-components.md), [`LICENSES/Apache-2.0.txt`](LICENSES/Apache-2.0.txt).

<a id="mit"></a>
## MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

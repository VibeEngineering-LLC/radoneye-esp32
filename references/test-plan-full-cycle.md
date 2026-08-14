# radoneye-esp32 — Тест-план полного цикла после прошивки

Извлечено из `SKILL.md` при lean-рефакторе #CTX-4 (2026-07-11), провенанс verbatim.
§17: заголовок + указатель остаются в SKILL.md; тело — здесь.

Стандартный прогон после каждого `esphome run`:

```powershell
$ESP  = "$env:LOCALAPPDATA\Programs\Python\Python312\Scripts\esphome.exe"
$YAML = "firmware\xiao-esp32-c3\radon_ha_gateway_c3.yaml"
$env:PYTHONIOENCODING = "utf-8"; $env:PYTHONUTF8 = "1"

# 0. Идентифицировать COM (никогда не верить памяти)
Get-CimInstance Win32_PnPEntity | Where-Object { $_.Name -match 'CH340|CP210|FTDI' }

# 1. Compile + upload + запуск (НЕ "upload" в одиночку!) — заменить COM<N> на реальный
& $ESP run $YAML --device COM<N> --no-logs

# 2. Дать boot 8 сек, проверить mDNS:
Start-Sleep 8
Test-Connection radon-gateway.local -Count 1

# 3. Web UI HTTP 200:
(Invoke-WebRequest http://radon-gateway.local/ -TimeoutSec 5).StatusCode

# 4. SSE-стрим 6 сек ловит rssi_*:
$req = [System.Net.WebRequest]::Create("http://radon-gateway.local/events")
$resp = $req.GetResponse(); $reader = New-Object System.IO.StreamReader($resp.GetResponseStream())
$end = (Get-Date).AddSeconds(6)
while ((Get-Date) -lt $end) {
    $l = $reader.ReadLine()
    if ($l -match '^data: (.+)') { $matches[1] | ConvertFrom-Json | Where-Object { $_.id -like "sensor-rssi_*" } | Format-Table -AutoSize }
}

# 5. BLE-скан 30s + список:
Invoke-RestMethod "http://radon-gateway.local/button/____________________________ble_30s__scan-start_/press" -Method Post
Start-Sleep 32
(Invoke-RestMethod "http://radon-gateway.local/text_sensor/___________________ble______________________mac_name_rssi").state
```

При провале на любом шаге — `esphome logs $YAML --device COM8` для серийных логов.

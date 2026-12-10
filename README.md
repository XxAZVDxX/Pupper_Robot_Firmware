# Pupper Robot — OTA firmware

Release artefacts for the Mini Pupper ESP32-P4. Do not edit by hand; run
`release.command` / `release.sh` / `release.bat` in the firmware repository.

| File | Purpose |
| --- | --- |
| `firmware.bin` | Application image fetched by `Ota::Upgrade()` |
| `version.json` | Manifest polled by `Ota::CheckVersion()` |

`version.json`:

```json
{
  "firmware": {
    "version": "1.0.0",
    "url": "https://raw.githubusercontent.com/XxAZVDxX/Pupper_Robot_Firmware/main/firmware.bin",
    "size": 3855920,
    "force": 0
  }
}
```

`version` must be plain dot-separated decimals — `Ota::ParseVersion()` rejects
anything else, including a `v` prefix. `force: 1` reinstalls even when the
version is not newer.

Devices read `CONFIG_OTA_URL`, or the `ota_url` NVS key when set from the Wi-Fi
config page: <https://raw.githubusercontent.com/XxAZVDxX/Pupper_Robot_Firmware/main/version.json>

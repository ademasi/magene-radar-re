# Magene L508 SRAP BLE Protocol

## Overview

The Magene L508 radar tail light uses a proprietary protocol called **SRAP** (Smart Radar Active Protocol) over BLE. The device detects approaching vehicles and reports distance/threat data.

The app is Flutter-based, so the core protocol logic is compiled into `libapp.so` (Dart AOT). The findings below come from string analysis, decompiled Java bridge code, and the `flutter_reactive_ble` plugin layer.

## BLE UUIDs

### Services

| UUID | Purpose |
|------|---------|
| `6e400002-b5a3-f393-e0a9-e50e24dcca9e` | Nordic UART TX (write) |
| `6e400003-b5a3-f393-e0a9-e50e24dcca9e` | Nordic UART RX (notify) |
| `f000ffc1-0451-4000-b000-000000000000` | TI OAD (firmware update) |
| `f000ffc2-0451-4000-b000-000000000000` | TI OAD (firmware update) |
| `8ce5cc00-0a4d-11e9-ab14-d663bd873d93` | SRAP service (base) |

### Characteristics

| UUID | Channel Name | Direction |
|------|-------------|-----------|
| `6e40fec1-b5a3-f393-e0a9-e50e24dcca9e` | `CH_Magene` | read/write/notify |
| `6e40fec2-b5a3-f393-e0a9-e50e24dcca9e` | `CH_Magene` (alt) | read/write/notify |
| `6e40fec3-b5a3-f393-e0a9-e50e24dcca9e` | `CH_Magene` (alt) | read/write/notify |
| `8ce5cc02-0a4d-11e9-ab14-d663bd873d93` | `CH_Magene_SRAP_Version` | read |
| `8ce5cc03-0a4d-11e9-ab14-d663bd873d93` | `CH_Magene_SRAP_Data` | notify |
| `8ce5cc04-0a4d-11e9-ab14-d663bd873d93` | `CH_Magene_SRAP_File` | write |
| `8ce5cc05-0a4d-11e9-ab14-d663bd873d93` | (SRAP) | TBD |
| `8ce5cc06-0a4d-11e9-ab14-d663bd873d93` | (SRAP) | TBD |
| `8ce5ee02-0a4d-11e9-ab14-d663bd873d93` | `CH_Magene_BinarySystem` | TBD |

### Standard Services

| UUID | Purpose |
|------|---------|
| `0x180F` | Battery Service |
| `0x2A19` | Battery Level characteristic |
| `0x180A` | Device Information |

## SRAP Data Protocol

### Channel Roles

- **`CH_Magene_SRAP_Data`** (`8ce5cc03`): Primary radar data stream (subscribe for notifications)
- **`CH_Magene_SRAP_Version`** (`8ce5cc02`): Protocol/firmware version (read)
- **`CH_Magene_SRAP_File`** (`8ce5cc04`): File transfer for firmware updates (write)
- **`CH_Magene`** (`6e40fec1-3`): General Magene device communication

### Data Parsing Classes (from Dart symbols)

| Class | Purpose |
|-------|---------|
| `DataParseRadarTailLight` | Main radar data parser |
| `DataParseSrapProtocolVersion` | Protocol version parsing |
| `DataParseSrapRes1` | SRAP response type 1 (base) |
| `DataParseSrapRes1Page1NodeBaseInfo` | Node base information |
| `DataParseSrapRes1Page2NodeInfo` | Node details |
| `DataParseSrapRes1Page3NodeChildInfo` | Child node info |
| `DataParseSrapRes1PageF2` | WiFi-related config |
| `DataParseSrapRes1SpuInfo` | SPU information |
| `DataParseSrapRes1ProductIdentifyInfo` | Product identification |
| `DataParseSrapRes11` | Response type 0x11 |
| `DataParseSrapRes11PageE4` | Page E4 data |
| `DataParseSrapRes11PageF0` | Page F0 data |
| `DataParseSrapRes11PageF2` | Page F2 data |
| `DataParseSrapRes16` | Response type 0x16 |
| `DataParseSrapRes17` | Response type 0x17 |

### Radar Data Fields (inferred)

From string analysis of the compiled Dart code:

- **Distance**: `distance`, `distanceMax`, `realDistance`
- **Threat levels** (`RadarTopTipsType` enum):
  - No car detected (`audio_radar_tail_light_car_none.mp3`)
  - Car approaching at normal speed (`audio_radar_tail_light_car_speed_normal.mp3`)
  - Car approaching quickly (`audio_radar_tail_light_car_speed_height.mp3`)
- **Status strings**: "The car is approaching", "The car is approaching quickly"
- **Lifecycle**: `enterRadar`, `exitRadar`, `radarError`

### Data Format

- Binary byte-based packets
- Little-endian byte ordering (inferred from `getBleParseValue`)
- Page-based structure (Page E4, F0, F2, etc.)
- Multiple response types (Res1, Res11, Res16, Res17)

## Device Discovery

### BLE Advertising

**Status: Unknown** — The L508 was not detected in BLE scans despite being powered on and in pairing mode. The device may:

1. Only advertise via ANT+ for the radar profile
2. Use a non-standard BLE name not yet identified
3. Require the Magene Utility app to initiate the BLE connection
4. Use a very short advertising interval or only advertise briefly

### Known Device References

- Device type: `RadarTailLight` / `radar_taillight`
- L508 EDM subscribe page exists in the app
- No BLE advertising name pattern identified yet

## App Structure

```
package:wframe/bluetooth/ble_data_parse/data_parse_radar_tail_light.dart
package:wframe/bluetooth/ble_data_parse/data_parse_srap_*.dart
package:wframe/bluetooth/config/ble_device_config.dart
package:wframe/bluetooth/config/srap_config.dart
package:utility/page/device_detail_radar_tail_light/
package:utility/page/l508_edm_subscribe/
```

## Next Steps

1. **Dart decompilation**: Use `blutter` or `darter` to extract actual Dart source from `libapp.so` for packet parsing logic
2. **BLE sniffing**: Capture actual BLE traffic between the Magene Utility app and L508 using an nRF52840 dongle + Wireshark
3. **Identify advertising name**: The L508 must be discoverable somehow — try scanning with the Magene app while monitoring BlueZ logs
4. **Map packet bytes**: Document the exact byte offsets for distance, speed, threat level in SRAP data packets

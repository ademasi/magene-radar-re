# Magene L508 Radar Tail Light — BLE Protocol Reverse Engineering

Reverse engineering the BLE protocol used by the Magene L508 radar tail light, as implemented in the Magene Utility Android app.

## Goal

Document the SRAP (Smart Radar Active Protocol) BLE protocol to enable integration with Home Assistant and other open platforms.

## Source

- **App**: Magene Utility v2.17.3 (package: `cn.mageneutility`)
- **Framework**: Flutter (Dart AOT compiled into `libapp.so`)
- **BLE layer**: `flutter_reactive_ble` plugin (Java/Kotlin bridge)
- **Decompiler**: jadx 1.5.3

## Findings

See [PROTOCOL.md](PROTOCOL.md) for the full protocol documentation.

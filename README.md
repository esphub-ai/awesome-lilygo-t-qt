# awesome-lilygo-t-qt

EspHub projects and firmware examples for LILYGO T-QT series.

## On EspHub

[EspHub](https://esphub.ai) gives coding agents such as Claude Code, Codex, and Cursor MCP tools to build, wirelessly OTA-flash, roll back, and remotely access ESP32 boards.

- **Board pages:** [LILYGO T-QT C6](https://esphub.ai/boards/lilygo/t-qt-c6)
- **Compare:** [Wi-Fi 6 / Thread / Zigbee boards](https://esphub.ai/boards/best/esp32-wifi6-thread)
- **Browse:** [All LILYGO boards](https://esphub.ai/boards/lilygo) · [All ESP32 boards](https://esphub.ai/boards) · [All projects](https://esphub.ai/projects)

## Supported Boards

- `lilygo/t-qt-c6`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |
| [lvgl-music-demo](projects/lvgl-music-demo) | T-QT C6 LVGL Music Demo | `lilygo/t-qt-c6` |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.

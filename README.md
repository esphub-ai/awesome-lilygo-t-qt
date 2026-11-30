# awesome-lilygo-t-qt

EspHub projects and firmware examples for LILYGO T-QT series.

## Supported Boards

- `lilygo/t-qt-c6`

## Projects

| Slug | Name | Boards |
| --- | --- | --- |
| `blink` | T-QT C6 Blink | `lilygo/t-qt-c6` |
| [lvgl-music-demo](projects/lvgl-music-demo) | T-QT C6 LVGL Music Demo | `lilygo/t-qt-c6` |

## Return to EspHub Bootloader

For an in-app **Return to EspHub Bootloader** action, include `eh_agent.h` and call `eh_enter_bootloader()` after `eh_agent_start()` succeeds. The device restarts on success. If the call returns an error, report it in the application.

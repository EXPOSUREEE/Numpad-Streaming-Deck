# Numpad Streaming Deck by EXPOSUREEE

Turn a locked external numpad or keyboard into a streaming control deck for OBS Studio (and basic Streamlabs support).

## Short Description

Numpad Streaming Deck is a Windows WPF app that maps keys from a specific locked input device to broadcast actions like scene switching, mute, source visibility, recording, and streaming controls.

<img width="1086" height="873" alt="Screenshot 2026-02-28 145456" src="https://github.com/user-attachments/assets/8a1c6afe-7eaf-4bc0-bb30-ab40f3765df3" />


## Features

- Device lock by VID/PID detector (prevents accidental triggers from main keyboard)
- Dynamic deck UI:
  - Numpad layout for numpad devices
  - Extended keyboard layout for keyboard devices
- OBS Studio action mapping:
  - Scene switch
  - Mute toggle
  - Volume set/increase/decrease
  - Source show/hide/toggle
  - Filter enable/disable/toggle (OBS)
  - Streaming/recording start/stop/toggle
- Streamlabs Desktop basic action support
- Profile system:
  - Save/Load
  - Browse profile path
  - Import/Export JSON profiles
- Optional startup checks:
  - New version check (release API)
  - Telemetry app-start heartbeat (for WAU/MAU backend analytics)

## Tech Stack

- .NET 8 (`net8.0-windows`)
- WPF
- `obs-websocket-dotnet`
- `Newtonsoft.Json`

## Prerequisites

- Windows 10/11
- OBS Studio with WebSocket enabled (for OBS mode)


## Profiles

Profile files are JSON and include mappings, locked device info, connection settings, and active deck layout.

Default profile path in app:

- `%AppData%\NumpadStreamingDeck\Profiles\default-profile.json`


## Notes

- Streamlabs filter actions are currently disabled by design in this build.

---
name: core-controllers
description: Controller types, screencap/input methods, and platform-specific configuration
---

# Controller Methods

## ADB Controller

### Input Methods

Combine via bitwise OR. MaaFW auto-selects the fastest available.

| Name | Speed | Compatibility | Notes |
|------|-------|---------------|-------|
| AdbShell | Slow | High | |
| MinitouchAndAdbKey | Fast | Medium | Key input still uses AdbShell |
| Maatouch | Fast | Medium | |
| EmulatorExtras | Fast | Low | Emulators only: MuMu 12, Tencent App Store (应用宝) |

Priority: EmulatorExtras > Maatouch > MinitouchAndAdbKey > AdbShell

### Screencap Methods

Combine via bitwise OR. MaaFW auto-selects the fastest.

| Name | Speed | Compatibility | Encoding |
|------|-------|---------------|----------|
| EncodeToFileAndPull | Slow | High | Lossless |
| Encode | Slow | High | Lossless |
| RawWithGzip | Medium | High | Lossless |
| RawByNetcat | Fast | Low | Lossless |
| EmulatorExtras | Very Fast | Low | Lossless — MuMu 12, LDPlayer 9, AVD, Tencent App Store (应用宝) |

Avoid `MinicapDirect`/`MinicapStream` — lossy JPEG reduces template matching accuracy.

## Android Native Controller

Runs a native control unit on-device via `MaaAndroidNativeControllerCreate(config_json)` (`library_path`, `screen_resolution`, optional `display_id`/`force_stop`). `screen_resolution` must match the raw screenshot resolution and touch coordinate space.

Multi-touch supported: `contact` is the finger id (0 = first finger, range 0–15, maps to Android MotionEvent pointer id). `Click`/`LongPress`/`Swipe`/`MultiSwipe`/`TouchDown`/`TouchMove`/`TouchUp` distinguish fingers via `contact`. External control-unit libraries' `TouchArgs` must carry `contact`; `pressure` is not forwarded.

## Win32 Controller

### Screencap Methods

| Name | Speed | Background | Notes |
|------|-------|------------|-------|
| GDI | Fast | No | |
| FramePool | Very Fast | Yes | Win10 1903+, pseudo-minimize support |
| DXGI_DesktopDup | Very Fast | No | Full desktop copy |
| DXGI_DesktopDup_Window | Very Fast | No | Window-cropped desktop copy |
| PrintWindow | Medium | Yes | |
| ScreenDC | Fast | No | |

Predefined combos:
- `All`: all methods
- `Foreground`: `DXGI_DesktopDup_Window | ScreenDC`
- `Background`: `FramePool | PrintWindow`

### Input Methods

| Name | Admin | Background | Notes |
|------|-------|------------|-------|
| Seize | No | No | Direct input |
| SendMessage | Maybe | Yes | |
| PostMessage | Maybe | Yes | |
| SendMessageWithCursorPos | Maybe | Yes | Brief cursor move |
| PostMessageWithCursorPos | Maybe | Yes | Brief cursor move |
| SendMessageWithWindowPos | Maybe | Yes | Brief window move |
| PostMessageWithWindowPos | Maybe | Yes | Brief window move |
| Interception | Maybe | No | Injects via the Interception driver when normal Win32 injection fails. Requires driver installed; text input still uses Unicode `SendInput` |

**Mouse Lock Follow** mode: for TPS/FPS games. Enable via controller option. Use `post_relative_move()` for camera rotation while active. Only works with MessageInput-based methods.

**Background Managed Keys**: declare managed virtual key codes via `MaaControllerSetOption(ctrl, MaaCtrlOption_BackgroundManagedKeys, keycodes, sizeof(int32_t) * count)`. Matching key operations (`ClickKey`, `LongPressKey`, `KeyDown`, `KeyUp`, and the controller post APIs) then automatically route through a background guardian path that keeps correcting key state while idle. Win32 controllers only.

## MacOS Controller

Requires macOS 14+, Screen Recording + Accessibility permissions.

| Screencap | Input |
|-----------|-------|
| ScreenCaptureKit (fast, background) | GlobalEvent (high compat, foreground) |
| | PostToPid (medium compat, background) |

ScreenCaptureKit captures in the background, including fullscreen windows in other Spaces (Stage Manager not supported). With PostToPid, keyboard and mouse input work in the background too — but some games check window focus on click and force themselves to the foreground.

## Linux Controller

Created via `MaaLinuxControllerCreate(config_json)`. Required config: `screencap_method` + `input_method`; further fields depend on the chosen methods.

| Screencap | Notes |
|-----------|-------|
| Wlr | `wlr-screencopy-unstable-v1` protocol; needs `wlr_socket_path` |
| PipeWire | Two modes: monitor capture via xdg-desktop-portal (`pw_socket_fd` + `pw_node_id`), or direct session-daemon node capture, e.g. gamescope (`pw_node_id` only) |

| Input | Permission | Notes |
|-------|-----------|-------|
| Wlr | No | `virtual-keyboard-unstable-v1` + `wlr-virtual-pointer-unstable-v1`; use a nested compositor session |
| UInput | Yes | `/dev/uinput` read-write access; optional `uinput_path`, `uinput_screen_width/height`. Recommended udev rule: `KERNEL=="uinput", MODE="0660", GROUP="input"` + add user to `input` group |
| Libei | No | Injects via libei EIS socket (`eis_socket_path`), e.g. gamescope's `gamescope-<n>-ei`. Text input needs libei ≥ 1.6.0 |

Keys default to evdev scan codes; set `use_win32_vk_code: true` in `config_json` to pass Win32 Virtual-Key codes instead (translated internally, decided once at creation). Text input via `post_input_text` supports ASCII only.

Gamescope instances (Wayland socket, PipeWire node id, EIS socket path) are discoverable via `MaaToolkitGamescopeInstanceFindAll` and friends in `MaaToolkitGamescope.h`.

## Platform-Specific Notes

- **PlayCover**: Controls iOS apps on macOS via fork PlayCover. No key/text input support.
- **Gamepad**: Xbox360/DualShock4 emulation on Windows. Needs ViGEm Bus Driver.

<!--
Source references:
- docs/en_us/2.4-ControlMethods.md
-->

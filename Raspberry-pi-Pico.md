# Raspberry Pi Pico

This page explains how Cleep applications can ship **optional Pico firmwares**, how Cleep Developer / cleep-cli package them, and how end users flash them from **CleepDesktop**.

## Overview

A Cleep app may include one or more firmware **source folders** under `firmwares/` in the application sources. Those packages are:

1. **Validated** when you run **Analyze** in the developer app (source layout + author manifest)
2. **Built** by **cleep-cli** during packaging (zip + published manifest)
3. **Bundled** in the release archive when you **Build**
4. **Installed on the device** with the application (install/update)
5. **Flashed** to a Pico board from **CleepDesktop** (**Flash Pico**)

If your app does not need a Pico, omit `firmwares/` entirely.

## Source layout

Put **one folder per firmware** under `firmwares/`. The folder name is a short slug (lowercase, digits, `_`).

```text
myapp/
  firmwares/
    led_blink/                 # slug → published id becomes led_blink_v1.2.0
      firmware.manifest        # author-owned (basic fields only)
      payload.uf2              # when kind is uf2
    sensor_mpy/
      firmware.manifest
      files/
        main.py                # when kind is micropython
```

| Path | Role |
|------|------|
| `firmwares/<slug>/` | One firmware source tree |
| `firmware.manifest` | Author metadata (you edit this) |
| `payload.uf2` | UF2 binary at folder root (`kind: uf2`) |
| `files/**/*.py` | MicroPython app files (`kind: micropython`) |

You do **not** create the zip or fill `id` / `date` / `hash` yourself — **cleep-cli** does that at build time into `firmwares/.dist/` (then packs them as `firmwares/<id>.zip` + `.manifest` in the app archive).

## Author manifest (what you write)

Minimal example (`firmwares/led_blink/firmware.manifest`):

```json
{
  "schema_version": 1,
  "name": "MyApp Pico W",
  "app": "myapp",
  "version": "1.2.0",
  "targets": ["pico_w"],
  "kind": "uf2",
  "description": "Optional short description"
}
```

### Fields you fill in

| Field | Meaning |
|-------|---------|
| `schema_version` | Manifest schema version (currently `1`) |
| `name` | Display name in CleepDesktop |
| `app` | Cleep application name (lowercase, starts with a letter) |
| `version` | Firmware version `MAJOR.MINOR.PATCH` |
| `targets` | Non-empty list of board ids (see below) |
| `kind` | `uf2` or `micropython` |
| `description` | Optional short text |

### Allowed `targets`

Exactly these values (any non-empty subset):

| Value | Board |
|-------|--------|
| `pico` | Raspberry Pi Pico (RP2040) |
| `pico_h` | Raspberry Pi Pico H (RP2040, headers) |
| `pico_w` | Raspberry Pi Pico W (RP2040 + Wi‑Fi) |
| `pico2` | Raspberry Pi Pico 2 (RP2350) |
| `pico2_h` | Raspberry Pi Pico 2 H (RP2350, headers) |
| `pico2_w` | Raspberry Pi Pico 2 W (RP2350 + Wi‑Fi) |

### Fields filled by cleep-cli at build

| Field | Meaning |
|-------|---------|
| `id` | `<slug>_v<version>` (also the zip basename without extension) |
| `date` | Build date `YYYY-MM-DD` |
| `hash` | `sha256:` + SHA-256 of the built zip |

Do not put `id`, `date`, or `hash` in the author `firmware.manifest`.

## Zip content by `kind`

| `kind` | Source content | Flash path (Desktop) |
|--------|----------------|----------------------|
| `uf2` | `payload.uf2` at the folder root | BOOTSEL / UF2 mass-storage |
| `micropython` | `files/` with at least one `.py`; optional `payload.uf2` (runtime) at folder root | Serial push (Desktop may prepare runtime when needed) |

Desktop infers the flash mode from `kind` — you do not set BOOTSEL flags in the manifest.

## Producing a `payload.uf2` (C/C++)

Cleep does **not** compile firmware for you. For `kind: uf2`, you build the binary yourself and drop the resulting `.uf2` as `payload.uf2`.

Typical path with the [Raspberry Pi Pico C/C++ SDK](https://github.com/raspberrypi/pico-sdk):

1. Install a cross toolchain + CMake (Debian/Ubuntu example):  
   `cmake`, `gcc-arm-none-eabi`, `libnewlib-arm-none-eabi`, `libstdc++-arm-none-eabi-newlib`
2. Clone / point `PICO_SDK_PATH` at the Pico SDK
3. Write C/C++ sources + `CMakeLists.txt` with `pico_add_extra_outputs(...)` so CMake emits a `.uf2`
4. Configure for the right board, e.g. `cmake -S . -B build -DPICO_BOARD=pico_w`, then `cmake --build build`
5. Copy the generated `*.uf2` to `firmwares/<slug>/payload.uf2`

You can also start from [pico-examples](https://github.com/raspberrypi/pico-examples). Other toolchains (Arduino-Pico, CircuitPython UF2 runtime images, etc.) are fine as long as the file is a valid UF2 for the listed `targets`.

For `kind: micropython`, you usually only ship Python under `files/`; CleepDesktop can flash an official MicroPython runtime UF2 when needed.

## Developer workflow

1. Create `firmwares/<slug>/` with `firmware.manifest` and the binary/files for that firmware
2. Select the app in **Developer** and open the **Release** tab
3. Run **Analyze** — source layout / author-manifest errors appear with other checks; a success note shows how many firmware sources were found
4. **Build** — cleep-cli builds zip+manifest pairs and includes them in the application archive
5. Install/update the app on a device
6. In **CleepDesktop**, use **Flash Pico** to write the firmware to a connected board

## End-user flashing (CleepDesktop)

CleepDesktop discovers firmware packages installed on the device and guides flashing. Prefer Desktop over manual copy: it matches the package contract (targets, hash, kind) and reduces mistakes.

## Tips

- One folder = one firmware; add another folder when you ship a second board image or MicroPython app
- Bump `version` in `firmware.manifest` when the payload changes (the published `id` includes the version)
- Use Analyze early: invalid sources fail the release path before you publish
- No Pico hardware? Leave `firmwares/` out — Analyze will simply report zero packages

## See also

- [CleepDesktop](https://github.com/CleepDevice/cleep-desktop) — Flash Pico UI
- [cleepapp-developer](https://github.com/CleepDevice/cleepapp-developer) — Analyze / Build on device
- [Getting started with Raspberry Pi Pico-series C/C++ SDK](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf) — official toolchain / UF2 build guide
- Application `desc.json` and backend docs for the rest of the app packaging story

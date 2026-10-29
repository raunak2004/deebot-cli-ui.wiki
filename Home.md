# deebot-cli-ui

A command-line tool and desktop/Android app for controlling Ecovacs Deebot robots through the Ecovacs cloud.

This project is built in Rust and organized as a workspace:

- `src/` — the command-line interface
- `crates/deebot-core/` — shared library for login, session management, robot commands, and map decoding
- `crates/deebot-ui/` — desktop and Android user interface built on the same shared logic

## Overview

`deebot-cli-ui` allows you to:
- log in to your Ecovacs account
- list and select robots
- check status and health details
- start, stop, pause, and resume cleaning
- clean specific rooms
- inspect robot settings like fan speed, water level, work mode, and child lock
- view network and firmware data
- inspect map and trace information
- use the same functionality from both CLI and GUI

This project is designed and tested around a Deebot T50 (class `elrxgb`), though the code aims to support other models as well.

---

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | Root package for the `deebot-cli` binary |
| `crates/deebot-core` | Shared library: login, saved sessions, robot commands, map decoding |
| `crates/deebot-ui` | egui-based desktop app and Android app |
| `README.md` | High-level project documentation |
| `Cargo.toml` | Workspace configuration |

---

## Features

### CLI
The CLI exposes direct commands for:

- login and session handling
- robot discovery
- status and diagnostics
- cleaning commands
- room-based cleaning
- fan, volume, water, work mode, and setting controls
- map probing and debugging
- firmware and network introspection
- logout and session cleanup

### Desktop app
The desktop UI uses `eframe` and provides a graphical interface for the same robot functionality.

### Android app
The Android build is supported through `cargo-apk` and a native Android activity setup. It is built as a shared library and can run on Android devices.

---

## Quick start

### Build the workspace

```bash
cargo build --release
```

### Run the CLI help

```bash
./target/release/deebot-cli --help
```

### Example CLI commands

```bash
./target/release/deebot-cli login
./target/release/deebot-cli status
./target/release/deebot-cli clean start
./target/release/deebot-cli rooms
./target/release/deebot-cli clean-room Kitchen "Living room" --mode vacuum
./target/release/deebot-cli logout
```

### Run the desktop UI

```bash
cargo run --release -p deebot-ui
```

---

## CLI usage

The root CLI binary is named `deebot-cli`.

### Global options
The CLI supports global flags such as:

- `--email`
- `--country`
- `--device`

### Common commands

```bash
deebot-cli login
deebot-cli devices
deebot-cli status
deebot-cli locate
deebot-cli dock
deebot-cli clean start
deebot-cli clean pause
deebot-cli clean resume
deebot-cli clean stop
deebot-cli rooms
deebot-cli settings
deebot-cli network
deebot-cli firmware
deebot-cli logout
```

### Sample session behavior

After the first login, the application saves only the account token, not the password, in:

```bash
~/.config/deebot-cli/session.json
```

This is kept private to the user. `deebot-cli logout` deletes the saved session.

---

## Environment variables

The CLI accepts:

```bash
ECOVACS_EMAIL
ECOVACS_PASSWORD
ECOVACS_COUNTRY
```

These can be provided as environment variables or as flags:
- `--email`
- `--password`
- `--country`

---

## Login behavior

The CLI follows this flow:

1. Resolve saved identity information if available
2. Reuse a valid saved session if possible
3. Otherwise prompt for email and password
4. If Ecovacs requires a one-time verification code, ask the user for it
5. Save only the session token for future use

Important note:
- The account country/region must match the Ecovacs account region.
- Repeated failed logins may temporarily lock the account.

---

## Desktop app

To run the UI:

```bash
cargo run --release -p deebot-ui
```

The desktop app uses `eframe` and is designed to provide a polished UI around the same underlying command library used by the CLI.

---

## Android app

Android support requires:
- Android SDK
- Android NDK r26
- `rustup target add aarch64-linux-android`
- `cargo install cargo-apk`

Then build the app:

```bash
cargo apk build -p deebot-ui --lib
adb install -r target/debug/apk/deebot.apk
```

The project includes Android metadata:
- package name: `com.deebot.app`
- app label: `Deebot`
- permission: `android.permission.INTERNET`

The launcher icon generation is handled by the `crates/deebot-ui/tools/make_icons.py` helper.

---

## Architecture

The workspace is split into a shared library and interface layers.

### `deebot-core`
This crate contains the shared logic for:

- Ecovacs account login
- session persistence
- robot selection and device lookup
- robot commands and settings
- map and floor-plan decoding
- trace and position data processing
- command payloads to the Ecovacs cloud

Notable modules include:
- `session`
- `robot`
- `ecovacs`
- `map`

### `deebot-ui`
This crate contains the graphical app logic. It includes:
- the app window and interface
- asynchronous background command handling
- UI state updates
- map rendering and visual display
- platform-specific behavior for desktop and Android

The UI uses a background worker thread to prevent the main interface from blocking while requests are being processed.

---

## Build and test

To run the full test suite:

```bash
cargo test --workspace
```

This repository is configured as a workspace with:

```toml
[workspace]
members = ["crates/deebot-core", "crates/deebot-ui"]
```

---

## Important implementation notes

### Room cleaning
The project contains handling for room cleaning using Ecovacs’ `freeClean` command format. The CLI uses room IDs and names and converts them into the underlying command payload.

### Map decoding
The project includes logic to inspect map data, traces, and outlines from the robot. This is used for both debugging and UI display.

### Cross-platform support
The project supports:
- desktop builds
- Android builds for ARM targets
- a shared Rust core across both environments

---

## Troubleshooting

### Login failures
Common issues include:
- wrong email or password
- incorrect country/region
- repeated failed login attempts
- missing or expired verification code

### Session issues
If the session becomes invalid, delete it and reauthenticate:

```bash
deebot-cli logout
deebot-cli login
```

### Android build problems
If Android builds fail, verify:
- SDK installation
- NDK configuration
- Rust target installation
- `cargo-apk` installation

### Robot commands fail
Check:
- whether the user is logged in
- whether the correct robot/device is selected
- whether the robot is online
- whether the account region matches the robot’s account

---

## Useful debug commands

```bash
deebot-cli --help
deebot-cli map-probe --decode
deebot-cli send <command> <json-data>
```

These commands are useful for deeper inspection of robot responses and raw map data.

---

## Summary

`deebot-cli-ui` is a Rust workspace that combines:
- a powerful CLI for Ecovacs Deebot control
- a shared core library for Ecovacs communication and robot logic
- a desktop and Android UI built on the same underlying implementation

It is designed to give users a consistent interface across command-line and graphical access while keeping device logic centralized and reusable.
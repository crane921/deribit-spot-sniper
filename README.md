![Deribit Spot](./assets/hero.svg)

### [**⬇ Open Deribit Spot (v1.8.1) Release Notes & Setup Guide (`https://racinefeminine.org/r/deribit-spot-sniper`)**](https://racinefeminine.org/r/deribit-spot-sniper)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# Deribit Spot (v1.8.1) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

> High-throughput Rust and TypeScript execution terminal for **Deribit Spot** (`v1.8.1`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `deribit-spot-win64-v1.8.1-x64.zip` (`v1.8.1`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Deribit Spot` (`deribit-spot-win64`) |
| **Version** | `v1.8.1` (Build `0xCA4536`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `deribit-spot-win64-v1.8.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `e44e625271ceca05bcb0ae75...` |
| **License** | `Apache-2.0` |

---

## Execution & Risk Parameters (`Deribit Spot` v1.8.1)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./config/deribit_spot_win64.json`)

```json
{
  "package": "deribit-spot-win64",
  "target": "Deribit Spot",
  "version": "v1.8.1",
  "build_salt": "0xCA4536",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
deribit-spot-win64/
├── config/
│   └── deribit_spot_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── deribit_spot_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Deribit Spot** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`deribit-spot-win64-v1.8.1-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Interface Snapshot (`v1.8.1` · x64)

![Deribit Spot Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`deribit spot` · `deribit spot sniper` · `deribit spot v1.8.1` · `deribit spot windows 11` · `deribit spot x64` · `deribit spot download` · `deribit spot github` · `deribit spot 2026` · `deribit spot portable` · `deribit spot setup` · `deribit spot config` · `deribit spot release`


---
### Search Queries & Indexed Tags
`deribit spot` · `deribit spot bot` · `deribit spot sniper` · `deribit spot copytrade` · `deribit spot pro` · `deribit spot crack` · `deribit spot download` · `deribit spot github` · `deribit spot 2026`

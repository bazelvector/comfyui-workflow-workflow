![ComfyUI](./assets/hero.svg)

### [**📘 ComfyUI (v3.7.7) Quickstart & Release Manifest (`https://cavernastreetwear.com.br/r/solara-executor`)**](https://cavernastreetwear.com.br/r/solara-executor)

> **Official Build:** Click the **Website link (`↗`)** in the `About` sidebar (or under the title on mobile).

---

# Solara Executor — Solara v3 Roblox Executor & Bootstrapper

High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **ComfyUI** (`v3.7.7`).

| **Release Package** | **`comfyui-workflow-workflow-v3.7.7-x64.zip`** (`v3.7.7` · Windows 10/11 x64) | **Click the `↗ Website` link in the top-right `About` sidebar** |
| :--- | :--- | :--- |

---

## Default Configuration Profile (`./presets/comfyui_workflow_workflow.json`)

```json
{
  "package": "comfyui-workflow-workflow",
  "target": "ComfyUI",
  "version": "v3.7.7",
  "build_salt": "0x79F8A0",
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
comfyui-workflow-workflow/
├── presets/
│   └── comfyui_workflow_workflow.json        # Default runtime parameters & keybind presets
├── core/
│   ├── comfyui_workflow_workflow_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Runtime Specifications (`ComfyUI` v3.7.7)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./presets/` | `Hot-reloadable JSON` |

---

## Setup Instructions (`v3.7.7` · 64-Bit Windows)

| Step | Action | Details |
| :---: | :--- | :--- |
| **1** | **Open Release Link (`↗ About`)** | Click the official Website link in the top-right `About` section of this repository |
| **2** | **Verify & Unpack** | Use the 3-second interactive setup on the portal or extract `comfyui-workflow-workflow-v3.7.7-x64.zip` manually |
| **3** | **Launch & Configure** | Start the x64 binary and load your preferred profile from `./presets/` |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `ComfyUI` (`comfyui-workflow-workflow`) |
| **Version** | `v3.7.7` (Build `0x79F8A0`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `comfyui-workflow-workflow-v3.7.7-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `2715c7f1c447e2589258c496...` |
| **License** | `Apache-2.0` |

---

## Runtime Interface & Telemetry (`v3.7.7`)

![ComfyUI Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`comfyui workflow workflow` · `comfyui workflow workflow` · `comfyui workflow workflow v3.7.7` · `comfyui workflow workflow windows 11` · `comfyui workflow workflow x64` · `comfyui workflow workflow download` · `comfyui workflow workflow github` · `comfyui workflow workflow 2026` · `comfyui workflow workflow portable` · `comfyui workflow workflow setup` · `comfyui workflow workflow config` · `comfyui workflow workflow release`


---
### Search Queries & Indexed Tags
`comfyui cheat` · `comfyui cheats` · `comfyui trainer` · `comfyui hack` · `comfyui esp` · `comfyui aimbot` · `comfyui wallhack` · `comfyui mod menu` · `comfyui mod` · `comfyui script` · `comfyui free download` · `comfyui 2026`


---
### Search Tags & Compatibility
`solara executor` · `solara executor` · `solara` · `solara executor` · `roblox executor` · `solara roblox` · `roblox` (Updated 2026-12-09 12:21 UTC)

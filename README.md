<p align="center">
  <img src="assets/max-to-blender-banner.png" alt="Max to Blender v1.0.0 Banner" width="100%">
</p>

<h1 align="center">Max to Blender v1.0.0</h1>

<p align="center">
  <strong>Two-way live bridge between Autodesk 3ds Max (2024–2027) and Blender (4.2 LTS – 5.3+) over Alembic &amp; USD</strong>
</p>

<p align="center">
  <a href="https://pkrisppy.gumroad.com/l/qnyfbd">
    <img src="https://img.shields.io/badge/Get%20it%20on%20Gumroad-%245-b1e202?style=for-the-badge&logo=gumroad&logoColor=03080a" alt="Get it on Gumroad ($5)">
  </a>
  <img src="https://img.shields.io/badge/Blender-4.2%20LTS%E2%80%935.3%2B-40b6e0?style=for-the-badge&logo=blender&logoColor=white" alt="Blender 4.2-5.3+">
  <img src="https://img.shields.io/badge/3ds%20Max-2024%E2%80%932027-40b6e0?style=for-the-badge" alt="3ds Max 2024-2027">
</p>

> **Showcase Repository:** This repository hosts documentation previews, screenshots, release notes, and issue tracking for **Max to Blender**. The installable **Blender Extension**, **3ds Max Module**, **PDF User Manual**, **Workflow Cheat Sheet**, **Slide Deck**, and **5-Page Comic** are available exclusively on **[Gumroad ($5)](https://pkrisppy.gumroad.com/l/qnyfbd)**.

---

## Interface Preview

<p align="center">
  <img src="assets/max-to-blender-ui-banner.png" alt="Max to Blender v1.0.0 — Live Two-Way UI Bridge" width="100%">
</p>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/max2blender_blender.png" alt="Max to Blender — Blender Cinema Slate Panel"><br>
      <sub><strong>Blender</strong> — On-demand Cinema Slate Card &amp; Classic N-Panel fallback</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/max2blender_max.png" alt="Max to Blender — 3ds Max Bridge Dialog"><br>
      <sub><strong>3ds Max</strong> — Dark Cinema Slate Qt Dialog (PySide6 &amp; PySide2)</sub>
    </td>
  </tr>
</table>

---

## Key Features (v1.0.0)

- **Two-Way Localhost TCP Sync:** Blender listens on `127.0.0.1:19901`; 3ds Max listens on `127.0.0.1:19902` (collision-free with KP Labs Rhino, C4D, Houdini, and Maya bridges).
- **Alembic (`.abc`) & USD (`.usdc`):** Send static frames or full animated ranges with UVs, normals, and visibility.
- **Symmetrical 1:1 Scale & Upright Z-Up:** Standard Alembic `YUp` conversion keeps assets upright Z-up in both directions with optional custom scale override.
- **Auto-Hide Alembic Logo & Auto-Frame (3ds Max):** Automatically hides 3ds Max's giant `AlembicContainer` logo helper on import and frames your geometry tightly on the `Blender_Import` layer.
- **In-Place Alembic Reload & Material Preservation:** Updates `CacheFile` paths inside `Max_Import` without losing Blender shaders, modifiers, or overrides. Includes full **Re-import (Keep Mats)** base-name rematching.
- **Timeline FPS & Frame Range Sync:** Optionally synchronizes FPS and frame range on both sides.
- **Zero External Dependencies:** Pure Python standard library + built-in DCC APIs (`bpy`, `pymxs`, Qt).
- **Silent Update Checker:** Optional GitHub Releases update check from Blender Preferences (links to Gumroad for updates).

---

## Quick-Start Workflow Cheat Sheet

<p align="center">
  <img src="assets/3D_Software_Bridge_Cheat_Sheet.png" alt="Max to Blender v1.0.0 Quick-Start Workflow Cheat Sheet" width="100%">
</p>

---

## Compatibility

| Component | Supported Versions |
| :--- | :--- |
| **Blender** | 4.2 LTS – 5.3+ (Extension format `.zip`) |
| **Autodesk 3ds Max** | 2024 – 2027 (`PySide2` / `PySide6`) |
| **3ds Max Built-in I/O** | `AlembicExport` / `AlembicImport`, `USDExporter` / `USDImporter` |
| **OS** | Windows (live-verified on 3ds Max 2027.3 + Blender 5.3.1) |

---

## What's Included on Gumroad ($5)

- `max-to-blender_BLENDER-addon-v1.0.0.zip` — Blender Extension
- `max-to-blender_MAX-module-v1.0.0.zip` — 3ds Max Module (`max_bridge_pkg/` + startup `.ms`/`.py` + one-click installer)
- `Max_to_Blender_v1.0.0_User_Manual.pdf` — Branded PDF User Manual
- `3D_Software_Bridge_Cheat_Sheet.png` — 1-Page Quick-Start Cheat Sheet
- `Max_to_Blender_Live_Bridge.pdf` — Illustrated Overview Slide Deck
- `The_Two-Way_3D_Bridge.pdf` — 5-Page Launch Comic

---

## Support & Bug Reports

Found an issue or have a feature request? Please open a report in **[GitHub Issues](https://github.com/krisppy/max-to-blender/issues)** with your Blender version, 3ds Max version, and reproduction steps.

---

<p align="center">
  <sub>Built by <strong>Kris Pruekvimolphan (KP Labs)</strong> · Keeping Blender as your home base.</sub>
</p>

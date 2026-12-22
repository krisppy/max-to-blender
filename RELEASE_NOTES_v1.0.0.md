## Max to Blender v1.0.0 — Initial Release

**Two-way live bridge between Autodesk 3ds Max (2024–2027) and Blender (4.2 LTS – 5.3+) over Alembic & USD.**

- **Download:** Available on **[Gumroad ($5)](https://pkrisppy.gumroad.com/l/qnyfbd)** (includes Blender Extension `.zip`, 3ds Max Module `.zip`, PDF User Manual, Workflow Cheat Sheet, Overview Slide Deck, and 5-Page Comic).
- *Showcase release note only — no binary `.zip` assets are attached on GitHub.*

### Highlights
- Collision-free localhost TCP ports: `127.0.0.1:19901` (Blender) / `127.0.0.1:19902` (3ds Max)
- Symmetrical **1:1 scale** and **upright Z-up** Alembic round-tripping (`CoordinateSystem = #YUp`)
- Automatically hides 3ds Max's giant `AlembicContainer` logo helper and frames imported geometry (`max zoomext sel`)
- In-place Alembic `CacheFile` reload & material base-name rematching (`Max_Import`)
- On-demand **Cinema Slate** floating card in Blender (no viewport gizmo interference) + compact `336px` dark Qt dialog in 3ds Max (`PySide6`/`PySide2`, one-click installer + `.ms` startup loader)
- Zero external Python dependencies
- Live-verified two-way on **3ds Max 2027.3** and **Blender 5.3.1**

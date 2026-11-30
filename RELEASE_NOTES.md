# Drop & View GLB Exporter v1.2.1

## What's new

- The export settings window shows the add-on version and a **Check updates** button that opens the [GitHub Releases page](https://github.com/hildgyorgy/archicad-glb-exporter/releases) in the default browser.
- Release descriptions now include the full feature overview and instructions, so each release can be read on its own.

## What it exports

Drop & View GLB Exporter saves the visible contents of the active Archicad 3D window to a self-contained `.glb` file. It preserves the displayed geometry, 3D cuts, Graphical Overrides, surface colours, embedded base-colour textures, texture size and rotation, smooth and hard edges, and the active perspective or axonometric camera. It supports walls, slabs, columns, beams, roofs, shells, stairs, railings, objects, lamps, Morphs, terrain meshes, curtain walls, windows, doors and skylights.

Architectural glass can use glTF transmission and IOR. The export settings offer surface, layer or element-type grouping; optional design credits; and a clear-glass surface list. The GLB also stores the active sun position and experimental Archicad Window Light source metadata for viewers that understand it.

The **Allow material editing in Drop & View** checkbox controls `asset.extras.dropView.materialWorkbench.policy` in the GLB. It starts unchecked for every export. When checked, Drop & View may enable its Material Workbench for that file. This is a viewer policy, not file encryption or copy protection.

## How to export

1. Download the package for your platform below and install the add-on matching your Archicad major version through **Options > Add-On Manager**.
2. Open the project in Archicad and activate the 3D view you want to export.
3. Choose **Drop & View GLB Exporter > Export active 3D window to GLB…**.
4. Choose the grouping mode, material-editing policy, optional design credits and clear-glass surfaces. The version and **Check updates** control appear at the bottom of this window.
5. Save the `.glb` file and open it in [Drop & View](https://hildgyorgy.github.io/drop-3d-view/) or another compatible glTF viewer.

## Compatibility

- Archicad 28, 29 and 30 on Apple Silicon Macs with macOS 26 or later. The macOS DMG contains one bundle per Archicad version.
- Archicad 28, 29 and 30 on Windows 11 x64. The Windows ZIP contains one APX per Archicad version.
- Intel Macs and older macOS versions are not supported.

## Known limits

The exporter writes Archicad's basic-engine surface appearance. Maxon/Redshift materials are not exported as a second material set. Lighting, shadows, the Archicad environment and 2D drawings are not baked into the GLB. Window Light records are metadata and do not illuminate a standard glTF viewer unless the viewer interprets them. The material-editing policy is understood by Drop & View; other software can ignore it.

See the [README](https://github.com/hildgyorgy/archicad-glb-exporter#readme) for build instructions and more detail. The exporter processes models locally and does not upload project data.

# Telekinesis Test

An Unreal Engine Blueprint-focused prototype exploring telekinesis interactions.

## Project details

- **Engine:** Unreal Engine 5.4
- **Project:** `Telekenesis.uproject`
- **Implementation:** Blueprint assets are located under `Content/Telekinesis/`.
- **Enabled plugin:** Control Rig

## Features and assets

The project content includes:

- A telekinesis gameplay map: `Content/Telekinesis/Maps/L_Telekinesis`.
- Blueprint gameplay assets, including `BP_ControlCharacter`, `BP_PhysicsObject` and `BP_TelekineticObject`.
- A telekinesis Blueprint interface: `BPI_Telekinesis`.
- Character animation assets, audio, UI and visual effects.

These are asset-level observations; exact interaction controls and gameplay behavior should be confirmed by running the project.

## Open the project

1. Install Unreal Engine **5.4**.
2. Clone or download this repository.
3. Open `Telekenesis.uproject`.
4. Allow the Editor to load and compile any required shaders.
5. Open `Content/Telekinesis/Maps/L_Telekinesis` if it is not already the startup map.
6. Press **Play** and inspect the telekinesis interaction flow.

## Repository layout

- `Config/` — Unreal project configuration.
- `Content/Telekinesis/` — Blueprint assets, map, character assets, UI, audio and VFX.
- `Telekenesis.uproject` — Unreal project descriptor.

## Development notes

The project currently exposes Blueprint assets in its content tree; no project-specific C++ `Source/` module is present at the repository root. Keep the `.uasset`, `.umap` and required configuration files under version control. Unreal-generated build/cache folders and local IDE files are excluded by `.gitignore`.

Document verified input bindings, supported platforms and a short gameplay capture after testing in UE 5.4.

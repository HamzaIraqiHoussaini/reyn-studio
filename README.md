# Reyn Studio

A desktop application (developed in Rust using `egui` and `wgpu`, backed by a local PyTorch model) for analysing 3D CAD models using neural-based fluid dynamics and a native Rust graphics viewer.

Conventional computational fluid dynamics (CFD) software can take many hours to generate and solve a mesh for analysing a small change to a geometry. Reyn Studio allows you to load 2D and 3D CAD data without uploading anything to the cloud and run a neural-based fluid surrogate model on your local machine. You can then compare model outputs with those from a reference CFD solver to determine where the model works well and where it does not.

> **Input:** A 3D CAD model (STEP format) and basic airflow parameters (airspeed, direction)  
> **Output:** Interactive 3D visualisations of velocity, pressure, and vorticity, plus side-by-side comparisons of model and reference results

## Four-stage process

1. **Import** – Load 2D or 3D CAD data locally (nothing is sent to the cloud).
2. **Set up** – Select airspeed, direction, and which fields (velocity, pressure, and/or vorticity) you wish to analyse.
3. **Simulate** – Local Python and PyTorch sidecar software predicts airflow and sends the fields to a native Rust graphics viewer.
4. **Verify and store** – Compare model results with reference CFD data and store your project with Ed25519 cryptographic provenance so all results can be reproduced.

## Current status

Reyn Studio (`v0.4.1` downloads available from [reynflow.com](https://reynflow.com)) is an early research prototype and is not certified production CFD software.

- **macOS (Apple Silicon):** Ad-hoc signed ZIP
- **Windows 11 (x64):** Portable ZIP (currently CPU-only)
- **Ubuntu Linux (x86_64):** AppImage (currently CPU-only)

## Building from source

Requires Rust (`cargo`) and Python 3.11+ with PyTorch installed:

```bash
git clone https://github.com/HamzaIraqiHoussaini/reyn-studio.git
cd reyn-studio
cargo test
cargo run --release
```

## Licence

See [LICENSE](LICENSE).

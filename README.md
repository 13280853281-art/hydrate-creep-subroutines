# 子程序仓库（UMAT 和 USDFLD）

Abaqus/Standard subroutines for the time-dependent deformation of hydrate-bearing sediment.

**[Download both subroutines and the verification example](hydrate-creep-subroutines.zip?raw=true)**

Extract the ZIP before running the check. From the extracted folder, use Python 3.10 or later and run `python verify.py`. Only the Python standard library is needed to check the supplied results.

| File | Purpose |
| --- | --- |
| `split/UMAT.for` | Updates stress and internal variables, including fast and slow compaction. |
| `split/USDFLD.for` | Checks temperature, hydrate saturation, water saturation and gas pressure at each integration point. |
| `reservoir/creep.for` | Combines both subroutines in one file for compilation. |
| `example/hold.inp` | Applies a hydrostatic pressure increment to one C3D8 element and holds the pressure for one hour. |

The example checks all eight integration points against the analytical solution. The predicted compaction strain at one hour is 0.187147% and the total volumetric compression is 0.685458%. The check covers hydrostatic compaction and field transfer. The README inside the archive describes the equations, inputs and commands for running Abaqus/Standard 2025.

## Archive SHA-256

`dca1e8d692b81a7cda4acb2a9f13b80d795c8deaf4bc68294c7073ed1127f1ce`

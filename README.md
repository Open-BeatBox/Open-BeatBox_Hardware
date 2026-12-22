# Open-BEATBox — Hardware

CAD sources, electronics designs and production files for the Open-BEATBox
apparatus.

## Contents

- `mechanical/` — 3D models and production files (3D printing, laser cutting) for the enclosure and modules, two hardware generations, **V2** and **V3**.
- `electronics/` — KiCad circuit-board designs and manufacturing files for the V3 modules.

## `mechanical/`

### `mechanical/V2/`

SolidWorks sources (`.SLDPRT` parts, `.SLDASM` assemblies), reference renders
(`.png`) and one drawing (`cage_1feeder_2screens.pdf`), organised per module:

| Folder | Module |
| --- | --- |
| `baseCage/` | base cage |
| `cage_1feeder_2screens/` | cage assembly with one feeder and two screens |
| `camera/` | camera and NeoPixel ring support |
| `feeder/` | feeder part and assembly |
| `passage/` | passage |
| `screen/` | screen frame |

Each module has a `production/` subfolder with the files sent to manufacturing:
`.STL` meshes for 3D printing, `.DXF` outlines for laser cutting (the filenames
carry the intended material and thickness, e.g. `..._3mm_clear.DXF`), and
sliced `.gcode` whose filenames indicate a Creality K1 Max, 0.4 mm nozzle and
Hyper PLA.

### `mechanical/V3/`

Neutral-format sources per module — `feeder/`, `lighting/`, `main/` (Raspberry
Pi shield), `screen/`, `tunnel/` — each with a `.STEP` file, a `.zip` archive
of the native CAD project, and a `PRODUCTION/` subfolder of `.STL` files (plus
one `.DXF` under `lighting/`). Alongside the modules:

| Folder | Contents |
| --- | --- |
| `enclosure/` | 3 mm wall, door and ceiling panels and the 10 mm base plate as `.DXF` for laser cutting, plus the door knob `.STL` |
| `structure/` | base plate `.DXF` and pillar `.STL` |
| `final_assembly/` | `.zip` archive of the complete assembly |

## `electronics/`

One KiCad project per PCB (`BB_RPI_shield_V1`, `BB_feeder_main_V1`,
`BB_feeder_IRBarrier_V1`, `BB_lighting_V1`, `BB_screen_main_V1`,
`BB_IR_light_curtain_V2_38k`, `BB_tunnel_V1`, `BB_nosepoke_V1`), each with its
schematic exported to PDF and a `production/` folder holding the Gerber `.zip`,
BOM, pick-and-place files and IPC netlist. `STEPs/` has 3D models of the
boards and `pictures/` has renders. See
[`electronics/README.md`](./electronics/README.md) for what each board does.

Component datasheets are not included: they are the manufacturers' documents,
available from their websites (the BOM in each `production/` folder names the
parts).

## Large files

`.zip` and `.STEP` files are stored with [Git LFS](https://git-lfs.com/).
Install it before cloning (`git lfs install`), or those files will arrive as
small pointer files. Release archives and the Zenodo record contain the full
files.

## History

`mechanical/V3/` and `electronics/` were imported with their full commit history
from the ICM GitLab project `icm-institute/rnd/projects/burguiere_beatbox_website`
(`02_CAD_files/V3` and `03_ECAD_files` on its `main` branch). They were later
renamed from `CAD_files/` and `ECAD_files/`; use `git log --follow <file>` to
see a file's history across the renames.

`electronics/` now matches `03_ECAD_files` at commit
`ded4b8e3122fdc50eab23d60d66f0f1b48ab5376` of that project (18 December 2026),
confirmed by the ICM fab lab on 21 December 2026 as the revision to manufacture
for all eight boards. Compared with release `biorxiv-v1`, this includes the
4 December 2026 `BB_RPI_shield_V1` pin reassignment (RTC `I2C_SCL` moved from
GPIO9 to GPIO11 and user button from GPIO11 to GPIO9) and the 17–18 December
2026 JLCPCB manufacturing corrections across six boards (LCSC part numbers
populated, `BB_feeder_main_V1` terminal block `J501` updated, `BB_lighting_V1`
bottom DB9 connectors `J401`/`J402` added to BOM/placements, `BB_RPI_shield_V1`
light pipe `LG401` removed from BOM/placements to be ordered and fitted
separately, and production archives regenerated). Boards from this revision
have not been manufactured or tested yet (status on 22 December 2026), and the
`BB_RPI_shield_V1` schematic PDF still shows the previous pin assignment; see
[`electronics/README.md`](./electronics/README.md) for the pin table and
confirmed JLCPCB fabrication/assembly settings.
`mechanical/` is unchanged since release `biorxiv-v1` (a final mechanical pass
is pending).

## Licence

CERN Open Hardware Licence Version 2 — Strongly Reciprocal
(**CERN-OHL-S-2.0**). See [`LICENSE`](./LICENSE).

## Citing

If you use these designs in published work, please cite **both**:

1. the reference preprint of the platform:

   > Euvrard M, Benzina N, Domingues D, Mondragón-González SL, Huzard D, Penderia G, Travert-Jouanneau Y, Lavielle O, Lousada E, Schreiweis C, Lorenz A, Pavlov P, Ajili Z, Lebegue L, Tissier P, Burguière E. "Open-BEATBox: an open-source autonomous operant chamber for high-throughput data acquisition of complex behaviour." bioRxiv, 2026. doi: [10.64898/2026.11.07.765109](https://doi.org/10.64898/2026.11.07.765109)

2. the Zenodo record of the release you used. Each release of this repository
   is archived on Zenodo with its own DOI; the version described in the
   preprint is release `biorxiv-v1` (DOI [10.5281/zenodo.24080048](https://doi.org/10.5281/zenodo.24080048);
   all versions: [10.5281/zenodo.24080047](https://doi.org/10.5281/zenodo.24080047)). `CITATION.cff` carries the metadata (GitHub's
   *Cite this repository* button).

## Related repositories

- [Open-BeatBox_Software](https://github.com/Open-BeatBox/Open-BeatBox_Software) — PC application and module firmware (AGPL-3.0-or-later)
- [Open-BeatBox_Documentation](https://github.com/Open-BeatBox/Open-BeatBox_Documentation) — manual, assembly tutorials, Master BOM (CC-BY-4.0)
- [Open-BeatBox.github.io](https://github.com/Open-BeatBox/Open-BeatBox.github.io) — project website and manual build pipeline
- [Open-BeatBox_Firmware](https://github.com/Open-BeatBox/Open-BeatBox_Firmware) — placeholder pointing to the firmware in the Software repository

## Project links

- Project website: https://open-beatbox.github.io/
- Manual: https://open-beatbox.github.io/docs/manual/

## Issues

Please report problems with these CAD and electronics files in this repository's
[issue tracker](https://github.com/Open-BeatBox/Open-BeatBox_Hardware/issues).

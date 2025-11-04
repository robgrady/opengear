OpenPhantom/
└── Shared/
    └── VVI/                    # Vertical Velocity Indicator component
        ├── docs/              # high‑level documentation
        │   ├── vvi.md         # overview of the instrument and revision history
        │   ├── assembly.md    # step‑by‑step build instructions
        │   └── wiring.md      # description of the wiring and pin mappings
        ├── cad/               # parametric CAD files (FreeCAD, Fusion360, STEP)
        │   └── vvi.step
        ├── fabrication_exports/   # ready‑to‑print or machine files (STL, 3MF, DXF)
        │   ├── bezel.stl
        │   └── pointer.stl
        ├── electronics/       # wiring diagrams and PCB layouts
        │   ├── schematics/
        │   │   └── VVI_schematic.png
        │   └── pcb/           # KiCad/Eagle files if a custom PCB is used
        ├── firmware/          # Arduino or microcontroller code
        │   ├── 72_vvi.ino     # DCS‑BIOS sketch for driving the stepper/servo
        │   └── lib/           # optional: local copy or submodule of DCS‑BIOS library
        ├── bom/               # Bill of materials
        │   └── vvi_bom.csv    # printed parts, fasteners, stepper motor, electronics
        ├── images/            # renders, exploded views and photos
        │   ├── faceplate_render.png
        │   └── assembled_unit.jpg
        ├── slicing_profiles/  # optional: recommended Cura/Prusa slicer settings
        └── README.md          # brief description linking to the above folders
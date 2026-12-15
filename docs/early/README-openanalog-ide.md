# OpenAnalog IDE

> An open-source, Python-first IDE for analog chip design.
> Unified schematic, layout, and simulation — built on open tools.

---

## Vision

Analog chip design has long been locked behind expensive, proprietary tools.
**OpenAnalog IDE** aims to change that — a modern, open-source environment
that brings together schematic entry, layout editing, and SPICE simulation
in a single, Python-driven workflow.

It is built on the shoulders of the open EDA ecosystem:

| Tool | Role |
|---|---|
| [Xschem](https://xschem.sourceforge.io) | Schematic entry and SPICE netlisting |
| [ngspice](https://ngspice.sourceforge.io) | SPICE simulation engine |
| [gdstk](https://github.com/heitzmann/gdstk) | GDSII layout read/write |
| [IHP SG13G2](https://github.com/IHP-GmbH/IHP-Open-PDK) | Open 130nm BiCMOS PDK |
| [SkyWater 130nm](https://github.com/google/skywater-pdk) | Open 130nm CMOS PDK |

The IDE itself is written in Python, with a Rust/Tauri desktop shell for
native performance and a Monaco-based text editor for code and scripting.

---

## Architecture

```mermaid
flowchart TD
    subgraph IDE ["OpenAnalog IDE (Desktop — Tauri + Python)"]
        direction TB
        ME["Monaco Editor\nPython scripts, SPICE, HDL"]
        CV["Canvas\nskia-python · rtree\nSchematic · Layout · Waveforms"]
        CP["Command Palette\nActions · Launchers · Search"]
        ME --- IR
        CV --- IR
        CP --- IR
        IR[["IR — Intermediate Representation\nir.py · Single source of truth"]]
    end

    subgraph XSCHEM ["Xschem (headless)"]
        XP["xschem_parser.py\n.sch → IR"]
        XW["xschem_writer.py\nIR → .sch"]
        XN["xschem --netlist\n.sch → .spice"]
    end

    subgraph SIM ["Simulation"]
        SR["simulation_runner.py"]
        NG["ngspice -b -r\n.spice → .raw"]
        RP[".raw parser\n→ SimulationResults"]
    end

    subgraph PDK ["PDK"]
        IHP["IHP SG13G2"]
        SKY["SkyWater 130nm"]
        LIB["Symbol libraries\nModel corners\nDRC rules"]
        IHP --- LIB
        SKY --- LIB
    end

    subgraph OUT ["Outputs"]
        SPICE[".spice netlist"]
        GDSII[".gds layout"]
        RAW[".raw waveforms"]
    end

    IR -->|write| XW --> XN --> SPICE
    XP -->|read| IR
    SPICE --> SR --> NG --> RP --> RAW
    RAW -->|display| CV
    IR -->|export| GDSII
    LIB -->|symbols · models| IR
```

---

## Simulation Flowchart

```mermaid
flowchart LR
    SCH["Schematic\n.sch file"]
    IR[["IR\nPython dataclasses"]]
    XSCH["Xschem\nheadless netlist"]
    SPICE[".spice\nnetlist"]
    NGSP["ngspice\nbatch mode"]
    RAW[".raw\nbinary output"]
    RES["SimulationResults\nSignal objects"]
    PLOT["Canvas\nWaveform display"]

    SCH -->|parse_sch| IR
    IR -->|write_sch| XSCH
    XSCH -->|xschem --netlist| SPICE
    SPICE -->|ngspice -b -r| RAW
    RAW -->|_parse_raw| RES
    RES --> PLOT
```

---

## IR — Intermediate Representation

The IR (`ir.py`) is the **single source of truth** for the entire IDE.
Every view — schematic canvas, layout editor, simulation — reads from
and writes to the IR. No view talks to another directly.

### Structure

```
Design
└── Schematic (one per .sch file)
    ├── Electrical
    │   ├── Component      placed device / subcircuit instance
    │   ├── Wire           segment between two coordinates
    │   ├── Port           net label, hierarchical port, gnd/vdd symbol
    │   ├── Net            named electrical node (derived from wires)
    │   ├── PinConnection  maps component pin → net
    │   └── NoConnect      intentional unconnected pin marker
    │
    ├── Simulation
    │   ├── SpiceCodeBlock  inline .tran/.ac/.dc/.lib commands
    │   └── SimulationProbe current/voltage measurement point
    │
    └── Visual / GUI
        ├── GraphicLine     decorative line (no electrical meaning)
        ├── TextAnnotation  floating comment or title
        └── LauncherAction  clickable action → command palette entry
```

### Net naming conventions (from Xschem)

| Pattern | Meaning | Example |
|---|---|---|
| Plain name | Named net | `VDD`, `VBGP` |
| Starts with `#` | Auto-generated internal net | `#net1` |
| Ends with `!` | Global net — propagates through all hierarchy | `sub!` |
| Contains `[n:m]` | Bus | `doutpad[2:0]` |

### Key dataclasses

```python
@dataclass
class Net:
    name:      str
    is_auto:   bool   # True if name starts with '#'
    is_global: bool   # True if name ends with '!'
    is_bus:    bool   # True if name contains [n:m]
    bus_msb:   int | None
    bus_lsb:   int | None

@dataclass
class Component:
    name:         str          # instance name, e.g. 'x1', 'R4'
    symbol:       str          # symbol path, e.g. 'sg13g2_pr/nmos.sym'
    x:            float
    y:            float
    rotation:     int          # 0, 1, 2, 3  (multiples of 90°)
    mirror:       bool
    parameters:   dict         # all key=value pairs from .sch
    spice_prefix: str | None   # 'M', 'R', 'C', 'Q', 'X', 'V' …
    lvs_format:   str | None   # Tcl template for LVS netlist line

@dataclass
class SpiceCodeBlock:
    name:          str
    content:       str    # raw SPICE text
    only_toplevel: bool   # emit only at the top of the netlist hierarchy
    visible:       bool   # code_shown (True) vs code (False)

@dataclass
class Schematic:
    name:               str
    components:         list[Component]
    wires:              list[Wire]
    ports:              list[Port]
    no_connects:        list[NoConnect]
    probes:             list[SimulationProbe]
    spice_code_blocks:  list[SpiceCodeBlock]
    graphic_lines:      list[GraphicLine]
    text_annotations:   list[TextAnnotation]
    launcher_actions:   list[LauncherAction]
    nets:               dict[str, Net]     # populated by resolve_nets()
```

---

## Xschem Integration

### Why Xschem?

Xschem is the de facto schematic tool for open-source analog design.
The IHP SG13G2 and SkyWater 130nm PDKs are both tested and validated
using Xschem. Rather than re-implementing netlist generation, OpenAnalog
IDE uses Xschem as a headless netlisting engine.

### Xschem .sch file format

Xschem schematics are plain text files with five record types:

| Record | Format | Meaning |
|---|---|---|
| `v` | `v {xschem version=X file_version=Y}` | File header |
| `N` | `N x1 y1 x2 y2 {lab=NETNAME}` | Wire segment |
| `L` | `L layer x1 y1 x2 y2 {attrs}` | Decorative line |
| `T` | `T {text} x y rot mir sx sy {attrs}` | Text annotation |
| `C` | `C {symbol.sym} x y rot mir {attrs}` | Placed instance |

All `C` records share the same syntax but map to different IR classes
depending on the symbol name:

| Symbol | IR class |
|---|---|
| `lab_pin.sym`, `iopin.sym` | `Port` |
| `gnd.sym`, `vdd.sym` | `Port` (GND/VDD kind) |
| `noconn.sym` | `NoConnect` |
| `code_shown.sym`, `code.sym` | `SpiceCodeBlock` |
| `ngspice_probe.sym` | `SimulationProbe` |
| `launcher.sym` | `LauncherAction` |
| Any PDK symbol with `lab=` | `Port` (lab_pin kind) |
| Everything else | `Component` |

### Parser usage

```python
from xschem_parser import parse_sch, load_design, summarise

# Parse a single schematic
sch = parse_sch("path/to/myschematic.sch")
print(summarise(sch))

# Access the IR
for comp in sch.components:
    print(comp.name, comp.symbol, comp.parameters)

for net_name, net in sch.nets.items():
    print(net_name, "global" if net.is_global else "")

# Load a full hierarchical design
design = load_design(
    top_path    = "path/to/tb_top.sch",
    pdk_name    = "ihp-sg13g2",
    pdk_root    = "/path/to/ihp-sg13g2",
    search_paths= [Path("/path/to/ihp-sg13g2/libs.tech/xschem")],
)
print(f"Top cell: {design.top.name}")
print(f"Subcells: {list(design.cells.keys())}")
```

### Writer usage

```python
from xschem_writer import write_sch, write_sch_file

# Serialise IR back to .sch string
sch_text = write_sch(schematic)

# Write to disk
write_sch_file(schematic, Path("output/myschematic.sch"))
```

---

## Simulation Pipeline

### How it works

```
IR  →  write_sch_file()  →  .sch
                              ↓
              xschem --netlist --no_x --quit
                              ↓
                           .spice
                              ↓
                    ngspice -b -r output.raw
                              ↓
                           .raw  →  _parse_raw()  →  SimulationResults
```

### Adding simulation commands to a schematic

Simulation commands live inside `SpiceCodeBlock` objects in the IR,
which map to `code_shown.sym` instances in Xschem. Example:

```python
from ir import SpiceCodeBlock, Schematic

block = SpiceCodeBlock(
    name    = "ANALYSIS",
    content = """
.param temp=27
.save all v(VBGP) i(V1)
.tran 0.1u 150u
.control
  set filetype=ascii
  write mybgp.raw
.endc
""",
    only_toplevel = False,
    visible       = True,
)
schematic.spice_code_blocks.append(block)
```

PDK model libraries go in a separate `only_toplevel=True` block:

```python
models = SpiceCodeBlock(
    name    = "MODELS",
    content = """
.lib cornerMOSlv.lib mos_tt
.lib cornerMOShv.lib mos_tt
.lib cornerHBT.lib hbt_typ
""",
    only_toplevel = True,
    visible       = True,
)
```

### Running a simulation

```python
from simulation_runner import SimulationConfig, run_simulation

config = SimulationConfig(
    xschem_bin  = "/usr/bin/xschem",
    ngspice_bin = "/usr/bin/ngspice",
    pdk_root    = "/path/to/ihp-sg13g2",
    xschemrc    = "/path/to/ihp-sg13g2/libs.tech/xschem/xschemrc",
    work_dir    = Path("sim_work"),
)

results = run_simulation(schematic, config)

if results.success:
    vbgp = results.voltage("vbgp")
    print(f"VBGP: min={min(vbgp.data):.4f}V  max={max(vbgp.data):.4f}V")
    print(results.summary())
else:
    print(f"Simulation failed: {results.error}")
```

### Validating without tools installed

```python
from simulation_runner import dry_run
print(dry_run(schematic, config))
```

Output example:
```
=== Dry Run ===

✓ Schematic written : sim_work/tb_bgp_tran.sch
✓ xschem binary    : /usr/bin/xschem (found)
✓ ngspice binary   : /usr/bin/ngspice (found)
✓ xschemrc         : .../xschemrc (found)

Analysis commands found in schematic:
  .tran 0.1u 150u

Signals to save:
  .save all v(VBGP) i(V3) i(V4)
```

### SimulationResults API

```python
results.success           # bool
results.elapsed_s         # wall-clock seconds
results.signals           # list[Signal]
results.sweep             # Signal — time, frequency, or dc sweep variable

results.voltage("vbgp")   # Signal — v(vbgp)
results.current("v1")     # Signal — i(v1)
results.signal("time")    # Signal — by name, case-insensitive

sig = results.voltage("vbgp")
sig.name                  # 'v(vbgp)'
sig.data                  # list[float]
sig.signal_type           # SignalType.VOLTAGE
sig.unit                  # 'V'
sig.points                # number of simulation points
```

---

## Project Structure

```
openanalog/
├── ir.py                   # Intermediate Representation (core data model)
├── xschem_parser.py        # Xschem .sch → IR
├── xschem_writer.py        # IR → Xschem .sch
├── simulation_runner.py    # Full simulation pipeline (IR → results)
│
├── canvas/                 # (next) 2D schematic/layout rendering
│   ├── renderer.py         # skia-python canvas
│   └── spatial.py          # rtree spatial index
│
├── pdk/                    # (next) PDK abstraction layer
│   ├── base.py             # PDK descriptor interface
│   ├── ihp_sg13g2.py       # IHP SG13G2 PDK descriptor
│   └── sky130.py           # SkyWater 130nm PDK descriptor
│
├── layout/                 # (future) GDSII layout engine
│   └── gdsii.py            # gdstk wrapper
│
├── tests/
│   └── schematics/         # .sch test fixtures
│
└── LOG_SESSION_001.md      # Development log — session 1
```

---

## Development Roadmap

### ✅ Session 1 — Foundation (complete)
- [x] IR design (`ir.py`)
- [x] Xschem parser (`xschem_parser.py`)
- [x] Xschem writer + round-trip test (`xschem_writer.py`)
- [x] Simulation runner + .raw parser (`simulation_runner.py`)

### 🔲 Session 2 — Canvas
- [ ] skia-python canvas with pan/zoom
- [ ] Wire and component rendering from IR
- [ ] Grid snapping and alignment
- [ ] Layer visibility controls

### 🔲 Session 3 — PDK Integration
- [ ] PDK descriptor base class
- [ ] IHP SG13G2 descriptor (layers, devices, corners)
- [ ] Symbol library loading from PDK xschem dirs
- [ ] SkyWater 130nm descriptor

### 🔲 Session 4 — Layout
- [ ] GDSII import/export via gdstk
- [ ] Layer stack rendering on canvas
- [ ] Basic polygon draw/edit tools
- [ ] DRC integration via KLayout Python API

### 🔲 Session 5 — Integration
- [ ] Schematic-driven layout (net highlighting)
- [ ] LVS (layout vs schematic) comparison
- [ ] Waveform viewer on canvas
- [ ] Git interface in IDE shell
- [ ] Community plugin system

---

## Dependencies

```bash
# Python packages
pip install skia-python rtree gdstk

# System tools (install via package manager)
# Ubuntu/Debian:
sudo apt install xschem ngspice

# Or build from source:
# Xschem: https://xschem.sourceforge.io/stefan/xschem_man/install.html
# ngspice: https://ngspice.sourceforge.io/download.html
```

---

## Contributing

This project is in its early foundation phase.
The best way to contribute right now:

1. Test the parser against your own Xschem schematics and report issues
2. Contribute PDK descriptors for other open PDKs
3. Propose canvas architecture (skia-python integration)

---

## License

MIT — see LICENSE file.
All dependencies retain their own licenses.

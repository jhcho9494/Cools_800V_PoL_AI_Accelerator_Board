# Cools 800V Point-of-Load AI Accelerator Board

[한국어](README_KR.md) | [中文](README_ZH.md) | [Patent Portfolio](PATENT_PORTFOLIO.md) | [Public Notice](PUBLIC_NOTICE.md)

## Distribute at high voltage. Convert beside each die. Cool directly through the board.

**800 V across the accelerator board. Low-voltage, high-current conversion beside each compute die. The high-current loop remains local to the power-compute tile.**

Cools proposes a power-delivery and thermal architecture for multi-die artificial-intelligence accelerator boards. Instead of transporting very low voltage and extremely high current across a large board, the architecture distributes higher-voltage direct current at lower current and performs point-of-load conversion adjacent to each compute die.

The same board uses a conductive high-thermal-conductivity core, local insulating inlays, vertically oriented power devices, and directly aligned cooling channels to combine:

- board-level high-voltage distribution,
- per-die point-of-load conversion,
- local low-voltage high-current loops,
- electrical isolation of high-voltage switching nodes,
- direct heat extraction through the structural core, and
- integrated fault isolation and telemetry.

---

## 1. The conventional power-delivery bottleneck

Modern graphics-processing and accelerator dies operate at core voltages near or below 1 V while demanding hundreds of amperes or more. When conversion is performed at the board edge, the low-voltage high-current path becomes long.

```text
Board-edge voltage regulator
          ↓
Long low-voltage / very-high-current path
          ↓
Compute die
```

This architecture accumulates conductor loss, voltage drop, loop inductance, copper area, and transient-delivery difficulty as the number and power of compute dies increase.

---

## 2. Cools architecture

```text
400–800 V class board-level DC distribution
                    ↓
       Per-die distributed GaN PoL cell
                    ↓
       Local low-voltage high-current loop
                    ↓
      Compute die / HBM power input region
                    ↓
 Conductive thermal core + direct cooling channel
```

A compute die and its adjacent power-conversion cell form a **power-compute tile**. The converter output terminals, local capacitors, and die power terminals are placed within or immediately adjacent to the tile, reducing the area and inductance of the high-current loop.

The board-level high-voltage bus may be segmented and protected by branch fuses, current limiting, disconnect switches, hot-swap circuits, or fault-isolation elements. Each tile can form an independently controlled voltage domain.

---

## 3. Conductive thermal core with insulating functional islands

The structural board core may comprise reaction-bonded silicon carbide or another electrically conductive or semiconductive high-thermal-conductivity material.

Because the core is not necessarily electrically insulating, local insulating inlays are embedded only where required for:

- high-voltage conversion devices,
- switching nodes,
- compute dies,
- high-voltage buses and pads, or
- isolated backside electrodes.

The inlay provides electrical isolation while transferring heat into the surrounding core. Candidate inlay materials include glass, aluminum nitride, and silicon nitride.

The inlay pocket may be formed at the green-body stage by net-shape molding, avoiding difficult pocket machining after ceramic densification. After insertion, the inlay surface can be planarized substantially coplanar with the core surface.

---

## 4. Vertical GaN beside the load

A vertical gallium-nitride power device may be used as the switching element of each distributed point-of-load cell.

Its high-voltage backside drain is electrically isolated from the conductive core by a heat-transmitting insulating inlay. The drain is routed through an electrically isolated lateral or edge extraction path, while heat flows downward through the inlay and optional electrically isolated thermal vias into the core.

This separates two functions that are conventionally forced into the same path:

> **Electrical isolation of the backside drain — thermal connection of the backside heat source.**

---

## 5. Directly aligned cooling

Cooling channels are positioned beneath the inlay pocket and power-compute placement area so that the primary downward thermal path does not detour through an organic package substrate or a separately attached heat sink.

```text
Compute die / PoL converter
          ↓
Thermally conductive insulating inlay
          ↓
Short RBSC thickness section
          ↓
Directly aligned cooling channel
```

The pocket, cooling channel, manifold features, and selected vias can be formed during green-body molding and reaction sintering. This reduces post-sinter machining, machining-induced microcracks, interface count, and assembly complexity.

---

## 6. Built-in bonding material

Residual free silicon already present within reaction-bonded silicon carbide can be selectively melted near the interface and used to fusion-bond an insulating layer to the thermal core.

The process is designed so that the interfacial silicon absorbs the selected optical energy more strongly than the insulating layer and the silicon-carbide matrix. The matrix remains structurally intact while the local free-silicon phase melts and resolidifies at the interface.

> **The bonding material is already inside the RBSC.**

This route can reduce dependence on a separate solder or brazing layer and the additional thermal and reliability interfaces associated with it.

---

## 7. Double-sided thermal and reference-potential frame

For power-module embodiments, upper and lower RBSC heat spreaders can be joined by an integral conductive sidewall. The three members form a mechanically closed, double-sided cooling frame and a common reference-potential structure without a separate conductive housing or external grounding link.

Internal conductors remain isolated from the common-reference frame by local insulating layers and controlled creepage structures.

---

## 8. Platform building blocks

| Building block | System function |
|---|---|
| High-voltage board bus | Low-current board-level distribution |
| Distributed point-of-load cells | Conversion adjacent to each compute die |
| Power-compute tile | Localizes the high-current loop |
| Insulating inlay | Electrical isolation with downward heat transfer |
| Vertical GaN switching device | High-density local conversion |
| Net-shape conductive core | Structural, thermal, and manufacturing integration |
| Directly aligned cooling channel | Short die-to-coolant thermal path |
| Residual-Si fusion bonding | Separate solder/braze reduction |
| Branch protection and telemetry | Per-tile fault isolation and control |
| Conductive sidewall frame | Double-sided cooling and common reference potential |

---

## 9. Target applications

- multi-GPU artificial-intelligence accelerator boards,
- high-bandwidth-memory accelerator modules,
- rack-scale high-voltage direct-current distribution,
- high-current computing blades,
- chiplet and multi-die compute systems,
- high-density data-center power conversion, and
- double-sided-cooled power modules.

---

## 10. Related Cools platforms

- [Package-Substrate-Less SystemBoard](https://github.com/jhcho9494/Cools_Package_Substrate_Less_SystemBoard) — transferred fine-line routing and system-board integration
- [RBSC WBG Power Platform](https://github.com/jhcho9494/Cools_RBSC_WBG_Power_Platform) — WBG/UWBG device and RBSC thermal-platform integration
- [RBSC Backside Busbar Platform](https://github.com/jhcho9494/Cools_RBSC_Backside_Busbar_Platform) — backside power and current-distribution architecture
- [HBM Thermal Clutch](https://github.com/jhcho9494/Cools_HBM_Thermal_Clutch) — conductive-contact cooling for HBM manufacturing

---

## Public disclosure scope

This repository contains a public technology overview only. It does **not** contain the original patent specifications, complete claims, filing documents, unpublished drawings, detailed process recipes, or confidential implementation know-how.

See [PUBLIC_NOTICE.md](PUBLIC_NOTICE.md) for the disclosure and intellectual-property notice.

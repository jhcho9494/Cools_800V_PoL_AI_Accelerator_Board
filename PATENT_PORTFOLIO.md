# Public Patent Portfolio Map

This document presents a **public architectural map** of the technology families associated with the Cools 800V Point-of-Load AI Accelerator Board.

It does not reproduce patent specifications, complete claims, filing documents, unpublished drawings, or confidential process conditions.

---

## 1. High-voltage distributed point-of-load accelerator board

### Public concept

Higher-voltage direct current is distributed at board level with lower current. One or more power-conversion cells are placed adjacent to each compute die and perform per-die step-down conversion.

The output capacitor, converter output, and compute-die power terminals form a localized low-voltage high-current loop within or immediately adjacent to a power-compute tile.

### Public functional scope

- multi-die accelerator board,
- board-level high-voltage bus,
- per-die distributed point-of-load conversion,
- independently controlled voltage domains,
- branch protection and fault isolation,
- telemetry-based voltage and current control, and
- compute-die and high-bandwidth-memory power rails.

---

## 2. Net-shape insulating-inlay substrate

### Public concept

Pockets for electrically isolated functional regions are formed in a conductive or semiconductive high-thermal-conductivity core during the green-body or molding stage. Insulating inlays are then embedded and planarized substantially coplanar with the core surface.

### Public functional scope

- reduced post-sinter pocket machining,
- local electrical isolation on a conductive thermal core,
- heat-transmitting insulating inlays,
- molded taper, rounded corner, undercut, or mechanical-interlock features,
- multi-zone inlay layouts, and
- co-formed or embedded via structures.

---

## 3. Vertical GaN with an isolated backside drain

### Public concept

A vertical gallium-nitride device having a high-voltage backside drain is mounted on a heat-transmitting insulating inlay above a conductive thermal core.

The backside drain is electrically isolated from the core and routed through an isolated lateral, edge, or redistribution path, while backside heat is conducted downward through the inlay and optional isolated thermal vias.

### Public functional scope

- vertical or quasi-vertical GaN switching devices,
- isolated backside high-voltage node,
- lateral or edge drain extraction,
- field-management structures,
- normally-off device embodiments,
- isolated thermal vias, and
- co-location with a compute die for point-of-load conversion.

---

## 4. Net-shape RBSC pocket and directly aligned cooling channel

### Public concept

A device or insulating-layer pocket is formed on one side of an RBSC structure, and a cooling channel is formed on the opposite side in thickness-direction overlap with the pocket.

The primary heat source is therefore positioned directly above the cooling path.

### Public functional scope

- pocket-to-channel direct cooling alignment,
- green-body-derived pocket and channel surfaces,
- reduced post-sinter cutting,
- embedded or co-formed vias,
- manifolds, fins, ribs, jet-impingement or vortex features, and
- direct backside cooling of the mounted device region.

---

## 5. Residual-free-silicon fusion bonding

### Public concept

Residual free silicon contained in reaction-bonded silicon carbide is selectively heated near an interface and used as an internal fusion-bonding phase for joining an insulating layer to the RBSC thermal body.

The silicon-carbide matrix remains structurally intact while the interfacial silicon phase melts and resolidifies.

### Public functional scope

- separate solder or brazing-layer reduction,
- optically selective interfacial heating,
- insulating ceramic attachment,
- fusion interface derived from material already present in RBSC,
- integration with molded pockets and cooling channels, and
- power-substrate formation above the insulating layer.

---

## 6. Double-sided cooling common-reference frame

### Public concept

Upper and lower RBSC heat spreaders are electrically connected through an integral conductive sidewall. The heat spreaders and sidewall form a double-sided cooling frame and a common electrical reference potential.

Internal power conductors remain isolated from the frame through local insulating structures and controlled creepage paths.

### Public functional scope

- double-sided cooling,
- common-reference or ground frame,
- integral sidewall and lower heat spreader,
- upper heat spreader bonded to the sidewall,
- reduced external grounding hardware,
- isolated conductor feedthroughs, and
- vertical power-device module integration.

---

## Portfolio hierarchy

```text
System architecture
└── High-voltage board distribution + per-die PoL conversion

Substrate architecture
├── Conductive high-thermal-conductivity core
├── Net-shape insulating inlays
└── Co-formed vias and local isolated regions

Power-device architecture
└── Vertical GaN with isolated backside drain and downward heat path

Thermal architecture
├── Pocket-aligned direct cooling channels
├── Double-sided cooling frame
└── Common-reference conductive sidewall

Bonding architecture
└── Residual-free-silicon fusion bonding without a separate solder/braze layer
```

---

## Relationship to other Cools platforms

- **Package-Substrate-Less SystemBoard:** fine-line signal routing and package-substrate removal
- **RBSC WBG Power Platform:** WBG/UWBG device integration with an RBSC thermal base
- **RBSC Backside Busbar Platform:** backside power delivery and current-distribution structures
- **HBM Thermal Clutch:** conductive-contact cooling for HBM manufacturing

Together, these platforms address signal routing, power conversion, power distribution, mechanical support, and thermal removal as one system-level architecture.

---

## Notice

The descriptions above are simplified public summaries. Patent scope is determined only by the applicable filed or granted claims and the relevant official records.

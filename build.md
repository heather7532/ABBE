# ABBE Build Specification and Cost Plan

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

Revision: working draft r01. Cost baseline: October 9, 2026.
Scope: ABBE 645 prototypes first; identify reusable modules for later bodies.

## Document map

| Section | Purpose |
| --- | --- |
| [1. Rules and costing](#1-rules-and-costing) | Authority, estimate labels, quantities, and double-counting rules. |
| [2. Camera parts and assemblies](#2-camera-parts-and-assemblies) | All currently identified candidate parts and custom assembly approaches. |
| [3. Software and integration work](#3-software-and-integration-work) | Work required to turn the hardware into a camera. |
| [4. Prototype builds](#4-prototype-builds) | What to prove before committing to a complete body. |
| [5. Cost and procurement ledger](#5-cost-and-procurement-ledger) | Prototype, 100-unit, and 300-unit pricing and actual spend. |
| [6. Prototype tooling and workshop](#6-prototype-tooling-and-workshop) | CF-capable printer, CNC, Fusion, cutters, fixtures, inspection, and electronics tools. |

## 1. Rules and costing

### Authority and build scope

This is the build inventory and cost worksheet, not a replacement for the
[shared architecture](ABBE_Shared_Architecture.md),
[645 specification](ABBE_645_Product_Spec.md), or
[component qualification shortlist](ABBE_Component_Candidates.md).

- Parts listed here remain candidates unless a selection is explicitly
  recorded with qualification evidence.
- 645 is first; selected legacy lenses permit testing before native optics.
- The production-representative body remains CNC-machined 6061-T6 with an
  integral structural grip and tripod load path.
- Printed parts serve mock-ups, fixtures, carriers, and nonstructural
  studies. A printed chassis is not evidence of the aluminum body's
  structural, optical, sealing, or manufacturing performance.
- A separately powered MCU preserves shutter/mirror/film state and fault
  authority. Development boards are bench-only.
- No procurement, vendor disclosure, account creation, cloud upload,
  manufacturing release, or machine operation is authorized by this plan.

### Cost labels

All amounts are USD unless stated otherwise. Camera estimates below are
**low-confidence planning allowances for prototype quantities**, not
supplier prices, proven attainable prices, or production cost targets.

| Label | Meaning | How to use |
| --- | --- | --- |
| **P** | Public manufacturer price observed on the baseline date. | Recheck configuration, region, promotions, tax, shipping, and availability before ordering. |
| **E** | Unverified engineering planning allowance. | Useful for initial budgeting only; replace with an actual quotation. |
| **Q** | Quote or design definition required; no defensible numeric allowance assigned. | Unknown, not zero; prevents a complete BOM total. |
| **Included** | Cost belongs to a selected parent assembly. | Do not count it a second time. |
| **Optional** | Excluded from the baseline unless explicitly enabled. | Track separately from required launch hardware. |

Published prices are linked at the relevant tooling entries. Component
characteristics and manufacturer references remain in the linked
shortlist. No private supplier quotation has been obtained.

**Quantities:** provisional installed quantity per body, not the quantity
to buy for development. Order quantities include rigs, spares, damaged
samples, and assembly yield. Counts become final only after CAD/electrical
definition.

**Alternatives:** choose one solution per mutually exclusive group. Do not
sum every Sony sensor, EVF, motor, MCU, processor, printer, or CNC option.

### Keep five cost buckets separate

| Bucket | Contents |
| --- | --- |
| Camera direct material | Purchased components, custom mechanical parts, PCBs, harnesses, seals, and the included battery. |
| Camera conversion | Assembly, programming, calibration, inspection, yield/rework, finishing, packaging. |
| Prototype expendables | Bench boards, extra components, film/development, repeated PCB orders and machined/printed trials. |
| Engineering / NRE | Optical/mechanical/electrical/software design, fixtures, tooling design, qualification, compliance, and supplier setup. |
| Workshop | Machines, measurement tools, software subscriptions, installation, consumables, maintenance, and training. |

NRE means non-recurring engineering. Workshop purchases are not a
one-for-one addition to each camera's BOM. Production quotations at 100
and 300 bodies must be collected separately from these prototype figures.

## 2. Camera parts and assemblies

Identifiers are stable cost-ledger keys. A row may be a part, a set, or an
assembly: the quantity column and inclusion notes determine which.

### A. Viewing sensor and relay

Reference: [sensor candidates](ABBE_Component_Candidates.md#viewing-sensors)
and [relay approaches](ABBE_Component_Candidates.md#optical-and-exposure-assemblies).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| V01 | 1 | Sony **IMX571**, **IMX299**, or **IMX283** viewing sensor. | **Q** for each; exact SKU, focus-data access, sample terms, and modes required. |
| V02 | 1 set | CMOS carrier/PCB, socket or retention, power/clock support, protection, flex/connector, heat path. | **Q**; distinguish bare sensor from a complete supplied camera module. |
| V03 | 0–1 | Qualified SLVS-EC receiver/bridge or FPGA implementation; direct MIPI route may omit it. | **Q**; include receiver IP, board, firmware, and support. |
| V04 | 1 | Custom reduction relay from an optical partner; alternatively commercial optical elements in an adjustable custom carrier. | **Q**; separate optical design/NRE from manufactured assembly. |
| V05 | 1 set | Relay alignment carrier, shims, datums, light baffles, seals, locking features. | **Q**; included in V04 if supplied as a complete assembly. |
| V06 | 1 data set | Factory viewing-to-film calibration record and service replacement procedure. | Software/calibration labor, not an extra purchased sensor. |

**Hard gate:** public sensor listings do not confirm ABBE-accessible dense
PDAF/dual-pixel or equivalent focus-confidence data. Verify this before
designing a production sensor board. Ordinary peaking does not silently
replace the Active Focus Point requirement.

### B. EVF, diopter, and rear screen

References: [EVF](ABBE_Component_Candidates.md#evf-displays),
[diopter](ABBE_Component_Candidates.md#eyepiece-and-diopter),
[rear screen](ABBE_Component_Candidates.md#rear-display).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| D01 | 1 | Sony **ECX339A**, **ECX342A**, or **ECX339F** OLED EVF panel. | **Q** for each; panel and complete finder-module prices are not interchangeable. |
| D02 | 1 set | EVF controller/bridge, power rails, sequencing, connector/flex and protection. | **Q** pending exact panel/processor compatibility. |
| D03 | 1 | Custom eyepiece lens group, eyecup, alignment housing and light seals. | **Q**; optical design and production assembly priced separately. |
| D04 | 1 | Manual wheel/cam diopter; manual slider/helicoid alternative. | **Q** or included in D03; preferred passive first-product mechanism. |
| D05 | 0–1 | Menu-controlled motorized optical diopter. | **Optional, Q**; later study, replaces D04 rather than adds to it. |
| D06 | 1 | Newhaven **NHD-3.5-640480EF-MSXP** or **NHD-3.5-640480EF-MSXP-CTP**. | **Q** per variant; establish current module quotation before assigning a price. |
| D07 | 1 set | Rear cover lens, bonded/sealed mount, harness, display/backlight supply and controller support. | **Q**; avoid counting electronics included with D06 twice. |
| D08 | 0–1 set | Eye-presence and ambient-light sensing; no exact component identified. | **E $5–20/set**, if enabled; includes small support circuit, not gaze tracking. |
| D09 | 0–1 system | Dedicated gaze-tracking hardware/illumination and calibration. | **Optional, Q**; separate feasibility, privacy, and usability work. |

EVF acceptance covers the exact negative frame, apparent image size,
eye relief, edge clarity, manual diopter, overlays, and end-to-end latency.
Rear touch is optional; physical capture controls remain required.

### C. Compute, memory, boards, and connectivity

References: [processors](ABBE_Component_Candidates.md#application-processors),
[MCUs](ABBE_Component_Candidates.md#real-time-mcus),
[storage](ABBE_Component_Candidates.md#persistent-storage),
[wireless](ABBE_Component_Candidates.md#wireless-modules).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| E01 | 1 | **NXP i.MX 8M Plus**, **ST STM32MP25** family, or **TI AM62A7** application processor. | **Q** per exact SKU; bare IC price is not module/board cost. |
| E02 | 1 route | Qualified industrial SoM + custom carrier, or custom processor/DDR/PMIC PCB. | **Q**; mutually exclusive integration routes. |
| E03 | 1 memory set | DDR, PMIC/regulators, oscillators and processor support parts. | **Q**; included when the selected E02 SoM contains them. |
| E04 | 1 | **STM32H563** or **NXP MCX N24 / MCXN247** real-time MCU. | **E $8–25/IC**; exact package/peripherals remain open. |
| E05 | 1 | **Kingston industrial eMMC / EMMC04G-WT32** or **Micron industrial eMMC**. | **E $8–30/device**; verify software capacity and grade. |
| E06 | 0–1 | **Infineon CY15B104Q** SPI F-RAM; alternative MCU internal-flash journal. | **E $8–25/device** if fitted; internal flash is included in E04. |
| E07 | 1 board set | Application carrier, MCU/control board, power board, sensor/display interfaces as needed. | **Q** fabrication/assembly; partition and panelization not established. |
| E08 | 1 set | Connectors, flexes/harness, strain relief, service/debug interface, ESD protection. | **E $30–100/set**; exclude components already in supplied modules. |
| E09 | 1 set | Reset/watchdog supervision, retained timekeeping where needed, rail/current/temperature monitoring. | **E $10–35/set**; avoid duplicates in PMIC/MCU/BMS. |
| E10 | 0–1 | **Murata Type 1YN** or **Murata Type 2AE** wireless module. | **E $15–45/module**; radio provision and exact variant require selection. |
| E11 | 0–1 set | Antenna, feed/connector, tuning provisions and RF enclosure interface. | **E $5–20/set**; final-host compliance separate. |
| E12 | 1 set | Thermal spreaders/interfaces, standoffs and mechanical board retention. | **E $10–40/set**; measured thermal loads govern design. |

E01/E03/E05 may be included in a purchased E02 SoM. E07 is fabrication and
assembly only when ICs are costed individually; a turnkey PCBA quotation
may instead include those ICs. Record the supplier's scope explicitly.

### D. Film transport and motion sensing

References: [motors](ABBE_Component_Candidates.md#wind-motors),
[drivers](ABBE_Component_Candidates.md#motor-drivers),
[sensing](ABBE_Component_Candidates.md#film-motion-sensing).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| T01 | 1 | **Maxon DCX 16 S** + gearbox; **FAULHABER 1524 SR** + gearbox; **Maxon ECX SPEED 16** brushless drive. | **Q** per winding/gear ratio/encoder configuration. |
| T02 | 1 | **TI DRV8876** for brushed motor, or **TI DRV8316** for brushless. | **E $3–12/IC**, excluding PCB/support circuit. |
| T03 | 1 set | Motor mount, coupling, transmission, clutch/compliance if justified. | **Q**; exclude gearbox supplied with T01. |
| T04 | 1 sensor set | **ams OSRAM AS5047P**, **TI TMAG5170**, or enclosed optical-quadrature roller encoder. | **E $10–35/set** for magnetic IC/magnet/support; optical custom assembly **Q**. |
| T05 | 1 set | Calibrated travel roller, bearings/shafts, guides, traction/tension elements and light traps. | **Q**; actual film/backing-paper tests establish geometry/materials. |
| T06 | 2 supports | Supply and take-up spool seats, retention and loading latches; standard 120 envelope. | **Q**; camera hardware, not two new film rolls per body. |
| T07 | 1 set | Door/latch, spool/end-of-roll and additional load/tension sensing as required. | **E $10–35/set**; quantity/type to be proven. |
| T08 | 1 data set | 645 advance/spacing/tension/slip and recovery calibration. | Firmware/calibration labor; not a substitute for travel sensing. |

Forward-only; no rewind motor. Motor revolutions alone do not determine
travel. Shared sensing/control does not require identical gearing in 67.

### E. Mirror, shutter, film gate, and mount

References: [precision assemblies](ABBE_Component_Candidates.md#optical-and-exposure-assemblies)
and [mount/adapters](ABBE_Component_Candidates.md#mount-and-adapter-approaches).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| O01 | 1 | Opaque mirror substrate/mount, pivots/bearings, stops, damping and light control. | **Q**; format-specific size, mass, and tolerance stack. |
| O02 | 1 | Geared motor/cam mirror drive or direct-drive actuator with position feedback. | **Q**; not automatically the T01 wind-motor assembly. |
| O03 | 1 set | Mirror position/clearance sensing and safe interlocks. | **E $5–20/set**; actuator/board scope must be checked. |
| O04 | 1 | Specialist-supplied medium-format focal-plane shutter or ABBE custom curtain/blade assembly. | **Q** including driver, light sealing, timing feedback and service scope. |
| O05 | 1 | Chassis gate datum + replaceable polished wear surfaces; or metal gate insert + matched pressure plate. | **Q**; one approach, not two gates. |
| O06 | 1 set | Pressure springs, film-contact rails/treatments, inspection/cleaning features and stray-light mask. | **Q** or included in O05. |
| O07 | 1 | Replaceable wear-resistant bayonet insert or machined mount ring with qualified finish. | **Q**; register/throat and wear process remain open. |
| O08 | 1 set | Lens release/lock, anti-rotation/load features, mount seals and lens-present sensing. | **Q** or included in O07 assembly quotation. |
| O09 | 1 set | Native-lens contacts, protocol interface, mating/ESD/current protection. | **E $10–40/set**; geometry and protocol not released. |
| O10 | 0–1 | Passive legacy adapter; mechanical aperture-linked adapter; electronic protocol-translating adapter. | **Q** per supported mount/lens; baseline test adapter tracked separately unless included in product. |

Shutter clear aperture must cover the 645 negative. A donor 35 mm shutter
is not a qualified full-body solution. A used lens/shutter can be a rig
reference without becoming the production design.

### F. Chassis, back, exterior, and controls

References: [shared manufacture](ABBE_Shared_Architecture.md#8-structure-and-manufacture),
[controls](ABBE_Component_Candidates.md#controls-and-inputs),
[RF panels](ABBE_Component_Candidates.md#panels-and-rf-window).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| M01 | 1 | CNC **6061-T6** primary chassis with integral mount support, grip backbone and tripod load path. | **Q**; stock, cycle/setup time, finishing, inspection and scrap require CAD/process definition. |
| M02 | As needed | Local steel/wear inserts; **7075** only if analysis justifies a specific part. | **Q**; do not silently change the whole chassis material. |
| M03 | 1 | Film access/back assembly, hinges/latches, light traps and screen mounting interfaces. | **Q**; film-back service/light tightness included in scope. |
| M04 | 1 set | Nonstructural aluminum/magnesium/polymer covers, grip skins, fasteners, gaskets, port doors and markings. | **Q**; exact split and manufacturing process open. |
| M05 | 0–1 set | Glass-fiber-reinforced polymer RF cover/window; unfilled polymer; or aluminum cover with local polymer window. | **Q**; exclude if already in M04. |
| M06 | 1 release | Two-stage shutter-release mechanism and switches. | **E $10–35/assembly**; qualified tactile stages/sealing required. |
| M07 | Count TBD | **Alps SKRA** sealed variants or **SKRP / SKRPASE010** tactile switches. | **E $0.50–4/switch**; caps, seals and PCBs separate. |
| M08 | 2 wheels | Magnetic angle sensing + detents, AS5047P-class; or qualified contact rotary encoders. | **E $10–35/finished wheel**; do not add raw encoder cost again if included. |
| M09 | 1 set | Mode/EI/AE/AF/DOF/Low-Light controls, rear assignable buttons, menu/playback/display, directional input and switches/locks. | **Q** complete mechanical/control set; M06–M08 may be included. |
| M10 | As needed | Indicators, optional vertical-grip controls, later speaker/microphone openings. | **Optional, Q**; no baseline audio requirement. |

At least two assignable rear controls can invoke Active Focus Point.
Logical controls stay common; placement may differ. Carbon-fiber-filled
printed material is not assumed RF-transparent.

Later near-net aluminum/magnesium castings, low-tooling/investment
castings, and hybrid structures remain manufacturing alternatives, not
additional launch-body parts. Revisit them only with demonstrated demand
and complete quotations.

### G. Grip battery and power

References: [charging](ABBE_Component_Candidates.md#charging-and-usb-c-pd),
[batteries](ABBE_Component_Candidates.md#battery-construction),
[monitoring](ABBE_Component_Candidates.md#pack-monitoring-and-protection).

| ID | Qty/body | Identified part or assembly options | Prototype allowance |
| --- | --- | --- | --- |
| P01 | 1 pack | Protected removable 2S cylindrical pack using **Panasonic NCR18650GA** or **NCR18500A**; qualified custom prismatic alternative. | **Q** complete pack; 2S remains a study, not a frozen requirement. |
| P02 | 2 if 2S | Cells, tabs/interconnect, temperature sensing and pack enclosure. | Included in P01 supplier pack, otherwise quote separately. |
| P03 | 1 per pack | **TI BQ28Z610** or **TI BQ40Z50-R2**, protection FETs/fusing and pack sensing. | **E $10–30/set** only if not already included in P01. |
| P04 | 1 | **TI TPS25751** PD controller or **ST STUSB4500** sink-controller alternative. | **E $3–12/IC**, with implementation/support parts separate. |
| P05 | 1 | **TI BQ25798** charger/power-path implementation. | **E $5–15/IC**, not a complete charge board. |
| P06 | 1 set | USB-C connector, ESD, input switching/inrush control, charge thermal sensing and support circuit. | **E $10–35/set**, excluding P04/P05 and PCB assembly. |
| P07 | 1 set | Clean logic/imaging regulators, actuator power rails, current limiting and power supervision. | **E $15–50/set**; PMIC/BMS duplication excluded. |
| P08 | 1 set | Keyed grip compartment, terminals, latch/eject, nonstructural sealed door and pack identification interface. | **Q**; machined cavity included in M01, not billed again. |
| P09 | 0–1 accessory | Charger for a removed pack, with enclosure/cable/power supply as specified. | **Q**; practical accessory, not assumed included with every body. |
| P10 | 0–1 | Hold-up energy/storage and safe power-removal support beyond the basic journal. | **Optional, Q**; no implicit hot-swap promise. |

Preserve MCU operation during stalls and source transitions. A removable
pack is not a hot-swappable pack. External charging, camera charging,
and battery protection are separate functions.

### H. Native lenses and optional later hardware

These remain visible to prevent scope loss, but do not inflate the
first body-only prototype BOM.

| ID | Qty | Item | Cost treatment |
| --- | --- | --- | --- |
| L01 | Separate product | Initial native **75–80 mm f/2.8** 645 normal-lens class: optics, barrel/mount, AF drive, aperture, lens electronics and calibration memory. | **Q**, separate lens program/NRE; no exact parts selected. |
| L02 | Separate study | **100 mm f/2.8** 67 normal-lens class. | **Q**, follow-on scope. |
| X01 | Optional | Film-edge Roll/Frame ID optical/LED or equivalent writer. | **Q**, later fogging/archival/scanning study, not launch requirement. |
| X02 | Optional | Future leaf-shutter lens/interoperability hardware. | **Q**, not a second launch shutter. |
| X03 | Optional | Dedicated GPS receiver, proprietary connected meter, or companion hardware. | No such baseline part selected; phone GPS and ordinary external meters do not require adding these. |
| X04 | TBD | Qualified external flash connector/interface and trigger protection. | **Q**, physical connector and timing envelope remain open. |

## 3. Software and integration work

Software has no per-camera purchase price unless licensing says otherwise,
but it has substantial development, support, calibration and test costs.
Record engineering hours and contractor quotations separately.

| ID | Deliverable | Cost and acceptance boundary |
| --- | --- | --- |
| SW01 | Sensor acquisition, mode control, ISP tuning, relay mapping and calibration. | **Q** engineering/licensing; verify documented focus-data access and interface compatibility first. |
| SW02 | EVF/rear rendering, frame mapping, overlays, wake/capture/fault states and optical-diopter independence. | **Q** development; shared state, measured latency, accessibility/localization and honest stale-preview behavior. |
| SW03 | Active Focus Point, AF, peaking/magnification and confidence-qualified DOF. | **Q** algorithms/validation; automatic region selection, two rear invocations, no invented passive-lens distance data. |
| SW04 | M/Av/Tv/P, AE lock, TTL meter, film-aware view, Low-Light Assist and reciprocity guidance. | **Q** development/calibration; correct lens capability limits and box ISO/EI separation. |
| SW05 | MCU shutter/mirror/transport sequencing, stall/door/power faults, state journal and recovery. | **Q** deterministic firmware and fault-injection tests. |
| SW06 | Film profiles, Roll/Frame Records, contact-sheet modes, timestamps, open EXIF/XMP/sidecars and FieldLight handoff. | **Q** schema/software; Offline operation and open interchange remain required. |
| SW07 | Lens protocol, identity, aperture/focus calibration and tested adapter matrix. | **Q** development/tools; native system stewardship and service rights retained. |
| SW08 | USB/wireless, updates, boot/recovery, diagnostics, versioned calibration and manufacturing tests. | **Q** development, third-party obligations, signing/key management where needed. |
| SW09 | Gaze guidance. | **Optional, Q** feasibility before implementation; eye presence is not gaze tracking. |

Third-party runtime/ISP/receiver-IP fees, minimums, royalties, and
redistribution permissions belong in the ledger. Do not assume vendor
evaluation software may ship in the camera.

## 4. Prototype builds

### Suggested sequence

| Stage | Build | Reused inventory | Exit evidence |
| --- | --- | --- | --- |
| B0 | Ergonomic/packaging mock-up. | Printed shell, grip/battery placeholders, display/control mock-ups, legacy-lens dimensions. | Reach at the eye, clearance, balance, battery insertion and screen placement; not structural qualification. |
| B1 | Forward-only film-transport rig. | T01–T08, E04/E06, controlled power circuit. | Real-roll travel/spacing, torque/tension, slip/stall recovery, faults and state preservation. |
| B2 | Viewing/focus/EVF bench. | V01–V06, D01–D04, processor path, selected legacy lens/adapter. | Written focus-data access followed by film-plane agreement, field coverage, low light, display quality and latency. |
| B3 | Mirror/shutter/film-plane rig. | O01–O09, MCU and interlocks, machined datums. | Clearance, settling, exposure uniformity/timing, light tightness and repeatable viewing registration. |
| B4 | Integrated 645 engineering body. | Qualified preceding assemblies, M01–M09, power and rear display. | Actual film exposures, faults/thermal behavior, calibration/reassembly and photographic workflow. |
| B5 | Production-representative pilot. | Controlled camera PCB/mechanics, test fixtures, traceability and service procedures. | Reliability, manufacturing yield/cost, compliance and released revision evidence. |

These stages may overlap where their dependencies permit. The whole
camera need not be purchased before a high-risk subsystem is tested.

### Prototype-only and consumable inventory

| ID | Item | Initial planning allowance |
| --- | --- | --- |
| R01 | Qualified processor/MCU evaluation hardware, debugger and sensor/display vendor boards. | **Q** specific boards; often much more than bare ICs; bench-only. |
| R02 | Compatible used 645 lens or existing owned lens; passive test adapter and lens support. | **Q** condition/ownership; do not infer current used-market prices. |
| R03 | 120 film, empty test spools/backing paper, processing and scanning. | **E $200–600** initial testing batch, expand with sample matrix. |
| R04 | PCB fabrication/assembly revisions, stencils, small component overbuy and shipping. | **Q** per board/revision; not a one-board production quotation. |
| R05 | Outsourced prototype chassis/mount/gate machining and external metrology. | **Q** released drawing scope; preserve this option even with a desktop mill. |
| R06 | Optical sample/relay/eyepiece development and precision alignment fixtures. | **Q**; likely a major unknown, not hidden in the printer budget. |
| R07 | Spare motors, bearings, switches, seals, test cables, breakage and scrap. | **E $200–600** starting reserve; actual selected parts determine it. |
| R08 | Environmental, electrical-safety, EMC/radio and battery compliance work. | **Q** test-lab/pack-vendor scope; workshop tools do not replace certification. |

## 5. Cost and procurement ledger

### Per-item record

Use an inventory ID plus option suffix, for example V01-A / V01-B, so
alternatives can retain their own quotes without being counted together.

| Field | Record |
| --- | --- |
| Inventory / revision | ID, assembly drawing/PCB revision, exact ordering code and configuration. |
| State | Candidate / selected for rig / selected for pilot / qualified / rejected. |
| Scope | Bare part, kit, finished assembly, SoM, or turnkey PCBA; included/excluded items. |
| Quantity | Installed per body; prototype buy quantity; spare/yield assumptions. |
| Prototype price | Unit price × buy quantity; P/E/Q label, currency, date and source. |
| Production price | Separate quotations at 100 and 300 bodies; MOQ/order increments and annual vs per-order quantities. |
| One-time costs | Design, tooling, programming, calibration fixtures, supplier setup and qualification. |
| Other costs | Shipping, duties/tax where applicable, lead time, cancellation risk and service spares. |
| Evidence | Public URL or private quotation reference; do not publish private supplier material. |
| Ownership | Person responsible for follow-up, next evidence needed and decision date. |
| Actuals | Ordered quantity, received quantity, invoice/payment and cost variance. |

### Starting quote worksheet

These are unfilled working cells, not zero-cost commitments.

| ID / option | Proto unit USD | 100-body unit USD | 300-body unit USD | NRE USD | Quote / next action |
| --- | --- | --- | --- | --- | --- |
| V01-A / IMX571 | Q | Q | Q | Q | Verify phase-data access and usable readout modes. |
| V01-B / IMX299 | Q | Q | Q | Q | Confirm MIPI mode and focus-data access. |
| V01-C / IMX283 | Q | Q | Q | Q | Confirm focus-data access and relay/low-light suitability. |
| D01-A / ECX339A | Q | Q | Q | Q | Obtain panel vs full-finder scope. |
| D01-B / ECX342A | Q | Q | Q | Q | Compare measured benefit and drive requirements. |
| D01-C / ECX339F | Q | Q | Q | Q | Compare brightness-headroom cost/power. |
| V04 / relay | Q | Q | Q | Q | Optical prescription, tolerance and assembly quotation. |
| D03 / eyepiece | Q | Q | Q | Q | Eyepiece/diopter prescription and supply scope. |
| O04 / shutter | Q | Q | Q | Q | Supplier feasibility and real 645 aperture. |
| E02 / compute path | Q | Q | Q | Q | SoM vs custom PCBA full-system cost. |
| T01 / motor + gearbox | Q | Q | Q | Q | Torque/life data and configured-drive quotation. |
| M01 / chassis | Q | Q | Q | Q | CAD stock envelope, setups, finish and inspection. |
| P01 / battery pack | Q | Q | Q | Q | Pack vendor, protection, transport/compliance scope. |

Extend the table using the stable inventory IDs as quotes arrive. Retain
the initial E allowances in revision history rather than replacing them
without an explanation.

### Roll-up rules

- Camera material subtotal = installed quantities × selected unit prices,
  excluding items included in parent assemblies.
- Camera manufacturing cost adds conversion, calibration, finish,
  packaging and a measured yield/rework allowance.
- Prototype cash budget uses actual buy quantities and repeated revisions,
  plus prototype-only costs and new workshop purchases.
- Engineering/NRE and recurring software licenses remain separate.
- Do not add every alternative or optional feature to the baseline.
- Do not publish a complete camera-cost or margin claim while V01, relay,
  EVF/eyepiece, shutter, chassis and PCBA costs remain unknown.
- A $2,000+ selling-price objective is not evidence that the design fits
  that commercial envelope; validate production cost and support burden.

**Current status:** full camera BOM total is **not yet computable**.
Initial E figures give us editable placeholders for smaller parts;
the major custom and supplier-restricted assemblies still require quotes.

## 6. Prototype tooling and workshop

This final section specifies potential tools for making and measuring the
prototype. Options are research candidates, not purchases or proof of
camera manufacturing capability.

### 6.1 Carbon-fiber-capable 3D printer

The initial requirement is **chopped-carbon-fiber-filled engineering
filament** such as PA-CF or PC-CF—not continuous-fiber reinforcement.
Continuous-fiber printing is a different process and not currently needed.

| Candidate | Price basis | Relevant capability | ABBE fit / qualification |
| --- | --- | --- | --- |
| **Prusa CORE One+ (Gen 2), assembled** | **P from $1,299**; kit from $999. | Enclosed; 250 × 220 × 270 mm build volume; listed 290°C nozzle / 55°C chamber limits. | First serviceable desktop comparison; add abrasion-resistant nozzle, appropriate sheet, drying and ventilation. Qualify the exact CF material within the thermal limits. |
| **Bambu Lab H2D, printing configuration** | **E $1,500–2,200** planning allowance; current US checkout/configuration not verified. | Manufacturer documentation describes 350°C hotend and active chamber heating; dual-nozzle workflow can help support interfaces. | Alternative for hotter engineering materials/support workflows. No laser bundle needed; verify offline/private-project operation and wear parts. |
| **QIDI Plus5** | **E $600–1,000** planning allowance; confirm current US configuration price. | Manufacturer advertises heated chamber and engineering-material capability. | Lower-capital-cost comparison; verify reliability, chamber/electrical revisions, support, consumables and exact nozzle/material setup. |

Sources: [Prusa CORE One+](https://www.prusa3d.com/p/core-one-plus/),
[Bambu H2D manufacturer documentation](https://csm.bblcdn.com/hub/default/afc8b81112794109ab591822bb6f7152.pdf),
[QIDI Plus5](https://us.qidi3d.com/products/plus5).

**Required printer setup:**

- Abrasion-resistant nozzle/extrusion path; a 0.6 mm nozzle is a starting
  study for filled filament, subject to the material/printer instructions.
- Filament dryer and dry storage; use the filament supplier's drying
  profile, not an arbitrary temperature.
- Material-appropriate build sheet, adhesion method and spare nozzle.
- Enclosure/ventilation selected from the material safety instructions.
- Cheap unfilled filament for early ergonomic iterations; CF material only
  where its measured properties justify cost.
- Dimensional coupons for shrinkage, fit, inserts, creep and layer
  orientation before trusting fixtures.

**Initial accessories/material allowance:** **E $300–700** for dryer,
storage, nozzle/sheet and starter filament; excludes room-level extraction
if needed. Prusament **PA11-CF** and **PC Blend CF** are material candidates,
not universally compatible defaults. Check each supplier's processing
and safety instructions before printing.

Use prints for grip/control mock-ups, noncritical covers, cable routing,
lens-support concepts and fixture trials. Do not assume printed CF is
light-tight, RF-transparent, isotropic, dimensionally stable, or suitable
for precision film-plane datums without testing.

### 6.2 Quality desktop / compact CNC

| Candidate | Public price basis | Relevant machine scale | ABBE role and limits |
| --- | --- | --- | --- |
| **Carbide 3D Nomad 4** | **P $5,400**, before freight/tax. | 10 × 8 × 3.5-inch cutting area; 1.2 kW spindle, ER16, approximately 120 lb. | First desktop comparison for aluminum fixtures, carriers, mount/gate studies and possibly chassis operations if the complete setup fits. Not yet qualified to hold ABBE optical tolerances. |
| **Carbide 3D Nomad 3** | **P $2,800**, before shipping/tax. | Smaller/lower-power desktop machine; manufacturer lists a 130 W spindle. | Lower-capital option for small plates, fixtures and light cuts. Slower removal and stock/tool-clearance limitations make it a less attractive full-chassis candidate. |
| **Langmuir MR-1** | **P $5,195 base**; **$8,351 advanced package**; **$10,846 factory-assembled advanced package**. | Floor-standing workshop machine, roughly 750–900 lb depending on options—not a desktop mill. | Larger-work-envelope alternative if the desktop options cannot fit or productively machine the chassis. Requires space, installation, coolant and setup/tramming planning. |

Sources: [Nomad 4](https://shop.carbide3d.com/products/nomad-4),
[Nomad 3](https://shop.carbide3d.com/products/nomad-3),
[MR-1 specifications](https://www.langmuirsystems.com/pages/mr1),
[MR-1 package contents/prices](https://www.langmuirsystems.com/pages/mr1-build).

Public storefront availability/configuration is not confirmed delivery.
Do not equate motion resolution, ballscrew ratings, or repeatability with
finished-part dimensional accuracy.

**Purchase gate for an integral aluminum camera body:**

1. Model raw stock, grip cavity, all orientations, fixture/vice, cutter
   stickout, spindle clearance and datum access—not only finished-body size.
2. Check achievable depth/reach and chip evacuation; redesign inaccessible
   pockets rather than assume tiny long cutters solve them.
3. Obtain or make a representative 6061 coupon and inspect bore/register,
   flatness, squareness, finish and repeatability across setups.
4. Estimate actual machining time, tool wear, operator time and scrap.
5. Verify software/controller/postprocessor compatibility, safety,
   service parts, installation and electrical requirements.
6. Outsource the full chassis or final precision operations if the machine
   fails the geometry, accuracy or productivity gate.

The Nomad 4 is an investigation priority, not a claim that a 3.5-inch Z
envelope accommodates the final chassis, fixtures and tool approach.

### 6.3 Fusion 360 / Autodesk Fusion license and CAM

| Option | Price / treatment | Intended use |
| --- | --- | --- |
| **Commercial Autodesk Fusion** | **P $680/user/year**, or $85/user/month. | Baseline licensed CAD, assemblies, drawings and included CAM capabilities; verify the operations actually included in the current plan. |
| **Fusion for qualifying startups** | **P $150/user for three years**, conditional on acceptance and current eligibility. | Investigate eligibility; do not assume approval or book the discount into the baseline. |
| **Manufacturing extensions / advanced CAM** | **Q**, only when a needed operation exceeds the base plan. | Probe/advanced machining/multi-axis requirements must be checked individually; no extension is a default purchase. |

Source: [Autodesk subscription and startup FAQ](https://www.autodesk.com/solutions/autodesk-fusion-subscription-faq).

Do not use the personal/noncommercial entitlement as the assumed license
for this commercial project. Budget one properly assigned commercial
seat initially; future automation/integration rights and account terms
are separate checks.

**Controlled CAD/CAM workflow:**

- Parametric 645 chassis/assemblies with explicit optical/mechanical datums.
- Released drawing/model revision, material/temper, tolerances and
  inspection plan before real machining.
- Workholding and setup sheets, measured tools/holders and stickout,
  feeds/speeds appropriate to the actual machine, and stock definitions.
- Verified machine-specific postprocessor, simulation and collision checks,
  followed by supervised prove-out. Do not run generated code blindly.
- Keep released source CAD/CAM and inspection records under controlled
  revision; mark generated trials clearly.
- Review Autodesk cloud storage/access before putting confidential designs
  into Fusion. This document does not authorize uploading project material.

No Fusion integration, account, model, blueprint or CNC program exists
merely because the license is listed here.

### 6.4 Cutting bits, collets and workholding

Exact cutters follow the released pocket depths, corner radii, holes,
materials and spindle. Metric and imperial stock/tooling may coexist only
with explicit unit control.

| Item | Initial specification / potential suppliers | Planning allowance |
| --- | --- | --- |
| Aluminum roughing/finishing end mills | Short rigid 1/4-inch or 6 mm, 1/8-inch or 3 mm; 2–3-flute aluminum geometry. Compare **Harvey Tool**, **Helical**, or machine-vendor carbide tooling. | **E $100–250** starter set. |
| Small-detail cutters | 1–2 mm or equivalent for justified fine features; short reach where possible. | **E $40–120**; avoid defining the chassis around fragile microtools. |
| Ball, chamfer and spot tools | Small ball mill for specified surfaces, chamfer/deburr tool and spot drill. | **E $60–150**. |
| Drills/reamers/taps or thread mills | Sizes from actual released holes/threads; choose process based on spindle/control capability. | **E $50–130**. |
| Replacement/breakage reserve | Duplicates of the highest-use tools. | **E $50–150**, ongoing consumable. |
| Collets/holders | Correct **ER16 for Nomad 4** or the selected spindle; verify included sizes and measured runout. | **E $75–200** incremental, only if not supplied. |
| Workholding | Low-profile vise, soft jaws, parallels, toe clamps, sacrificial/fixture plate and locating features. | **E $325–800** starter set. |
| Machine setup/probing | Tool setter, touch probe/edge finder, indicator and tramming provisions as supported. | **Q/E $200–700** provisional; deduct items included in the chosen package. |

Source examples: [Harvey Tool application parameters](https://www.harveytool.com/resources/speeds-feeds),
[Carbide 3D cutters](https://shop.carbide3d.com/collections/cutters).
Supplier examples are not a released tool list or verified basket price.

Start with 6061-T6 stock, plastic/wax setup blanks and spare fixture
material. **E $250–600** initial stock/fixture-material allowance; scrap
and repeated chassis blanks may exceed it.

Machine CF-filled plastics only with an appropriate dust-control method
and tool/process plan; keep abrasive dust out of the optical/electronics
assembly area. Printed composite fixtures are not a default milling vise.

### 6.5 Inspection, optical bench and electronics lab

| Tool group | Requirement / candidate class | Initial allowance |
| --- | --- | --- |
| Basic dimensional inspection | Caliper, outside micrometer, depth measurement, indicator/base and suitable references; compare **Mitutoyo**, **Starrett**, or qualified equivalents. | **E $400–1,200** starter set; capabilities follow tolerances. |
| Precision datum verification | Surface reference, gauge blocks/pins, bore/register measurements and outsourced CMM/flatness checks as needed. | **Q** beyond starter set; calibration and uncertainty budget required. |
| Optical test bench | Stable rail/mounts, targets/collimator or qualified distant target, film-plane reference and alignment tools. | **Q** from relay/finder test plan. |
| Shutter/latency measurement | Photodiode/light fixture, controlled illumination and oscilloscope timing setup. | Fixture **Q**; scope included in electronics allowance if purchased there. |
| Electronics bring-up | Current-limited bench supply, DMM, oscilloscope/current measurement, logic analyzer, debugger. Compare professional **Rigol/Siglent**, **Keysight**, or task-appropriate equivalents. | Within **E $1,000–3,000** electronics starter allowance below; exact models TBD. |
| Assembly/rework | ESD bench/mat, temperature-controlled soldering, magnification, extraction and basic rework tools. | Same electronics allowance; difficult sensor/BGA assembly can be outsourced. |
| Battery testing | Protected fixtures, electronic load or suitable measurement setup, temperature logging and safe pack-handling provisions. | **Q** incremental equipment from power test plan. |
| Machine safety/environment | Appropriate eye/hearing protection, enclosure/interlocks, chip/coolant handling, safe bench and extraction where required. | **E $250–750** starter provision; room modifications separate. |

A caliper alone cannot validate the coupled lens/mirror/relay/film-plane
tolerance stack. Machine vendor accuracy claims need independent
inspection of ABBE's actual parts.

### 6.6 Illustrative first-workshop budget

This example chooses **one assembled Prusa CORE One+**, **one Nomad 4**,
and **one annual commercial Fusion seat**. It is an editable cash-planning
scenario, not a purchase recommendation or complete prototype budget.

| Budget line | USD low | USD high | Basis / exclusions |
| --- | --- | --- | --- |
| Printer | 1,299 | 1,299 | P; no kit/second printer. |
| Printer accessories + initial filament | 300 | 700 | E; incremental items only. |
| Desktop CNC | 5,400 | 5,400 | P; Nomad 4 only. |
| Collets + workholding | 400 | 1,000 | E; deduct supplied items. |
| Cutting tools + breakage reserve | 300 | 800 | E; starter basket, not annual usage. |
| Machine setup/probing additions | 200 | 700 | E; deduct supplied tools. |
| Basic inspection tools | 400 | 1,200 | E; not a complete optical metrology lab. |
| Electronics assembly/bring-up tools | 1,000 | 3,000 | E; inventory existing equipment first. |
| Initial stock/fixture material | 250 | 600 | E. |
| Safety/bench provisions | 250 | 750 | E; major room changes excluded. |
| Fusion, one year | 680 | 680 | P; no assumed startup approval. |
| Delivery/installation allowance | 500 | 1,500 | E; region and machine freight matter. |
| **Illustrative subtotal** | **10,979** | **17,629** | Before tax, contingency and the exclusions below. |

Arithmetic is scenario-based; it does not make E allowances verified
prices. A provisional **20% planning contingency** adds approximately
$2,196–3,526, giving **$13,175–21,155** before tax and excluded scope.
Twenty percent is a working choice, not demonstrated risk coverage.

**Excluded:** actual camera parts, sensor/EVF vendor boards, relay/eyepiece
samples, prototype PCB revisions, engineering labor, native lenses,
outsourced precision machining/metrology, film/processing, compliance,
advanced CAD/CAM extensions, room alterations and recurring replenishment.
A large supplier MOQ or optical/shutter NRE can outweigh this workshop.

**Before buying:** check owned tools, choose the first rig, define chassis
and fixtures, qualify material/machine capability, then replace E/Q
entries with configuration-specific quotations. Buying both CNC
alternatives or a continuous-fiber/laser system is not required to start.


# ABBE Component Candidates

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

Research baseline: October 10, 2026. Companion to the
[shared architecture](ABBE_Shared_Architecture.md), not a released BOM.

**Active scope:** a complete single-MCU, screen-reading 645 prototype,
with B2/B3 as the preceding bench. [build.md](build.md) separately costs
the complete enclosure, transport, rear display/controls, grip battery/
charging, wireless and shutter. Those are now prototype candidates, not
omitted cash. Native-lens and commercial qualification programs remain
separate. No listed assembly is yet qualified.

## How to use this shortlist

Each open component class has two or three potential solutions. Listed
order is an engineering investigation priority, not a measured ranking.
Catalogue facts are linked to manufacturer sources; ABBE fit and suggested
priorities are engineering judgments.

- **Part candidate:** identified commercial part or family; exact ordering
  code, lifecycle, procurement, and qualification remain open.
- **Assembly approach:** proposed custom design where no complete,
  qualified catalogue assembly has been identified.
- **Not selected:** no entry authorizes procurement or freezes interfaces.
  Development/evaluation boards are bench tools, not production modules.
- **Cost:** obtain actual low-quantity first-order prices and minimums.
  Distinguish bare chips from modules and included support/bridges. Keep
  owner effort separate from material cash and reusable workshop tools.
  No production tooling, certification or outsourced yield model is used
  for the active bench.

Public listings do not establish low-quantity sensor/panel access, a
compatible video path, affordable delivered prices or scene-focus accuracy
through a matte screen. No end-to-end combination is qualified.

## Navigation

| Group | Comparisons |
| --- | --- |
| Viewing | [Sensors](#viewing-sensors), [EVF displays](#evf-displays), [eyepiece/diopter](#eyepiece-and-diopter), [rear screen](#rear-display). |
| Compute | [Single MCUs](#real-time-mcus), [standard bridges](#standard-interface-bridges), [memory/persistence](#persistent-storage). |
| Transport | [Motors](#wind-motors), [drivers](#motor-drivers), [motion sensing](#film-motion-sensing). |
| Power | [Charging/PD](#charging-and-usb-c-pd), [battery construction](#battery-construction), [pack protection](#pack-monitoring-and-protection). |
| Body | [Optical/exposure assemblies](#optical-and-exposure-assemblies), [controls](#controls-and-inputs), [mount/adapters](#mount-and-adapter-approaches), [panels](#panels-and-rf-window). |
| Connectivity | [Wireless modules](#wireless-modules). |

## Viewing sensors

**New gate:** one CMOS images the matte focusing screen through a fixed
reduction relay. That same stream supplies live view, contrast metrics
and peaking. The previous mandatory dense phase/dual-pixel gate is
superseded; no secondary AF sensor or sub-mirror is permitted.

| Candidate | Manufacturer baseline | Investigation role | Qualification gap |
| --- | --- | --- | --- |
| **Sony IMX283** | One-inch, approximately 20 MP; MIPI output listed. | First smaller-sensor/simple-relay investigation. | Actual low-quantity price/docs; reduced-resolution mode/rate and lane packing; screen texture, light loss and usable scene detail. |
| **Sony IMX299** | Four Thirds, approximately 11 MP; MIPI and SLVS-EC listed. | Larger image-plane sampling comparison. | Select a documented MIPI mode, not SLVS-EC; low-volume access, mode-specific rates, relay size and total subsystem cost. |

Source: [Sony camera-sensor lineup](https://www.sony-semicon.com/en/products/is/camera/index.html).

These are sensor **classes/candidates**, not quoted low-cost purchases.
Use a documented reduced-resolution readout, not their full megapixel
stream. Sensor output may require Bayer conversion and exposure/color
control in firmware. A simple interface bridge does not supply those.

### Sensor-to-MCU compatibility

| Route | Status / required proof |
| --- | --- |
| Sony MIPI CSI-2 → fixed-function parallel bridge → MCU DCMI | Active investigation. Prove exact sensor lane/mode and bridge throughput/format, board layout and MCU DMA/buffer budget. |
| Documented parallel-output CMOS module → MCU DCMI | Alternative integration approach, Q pending a real module SKU and optical fit. Must use one sensor and no hidden application processor. |
| SLVS-EC, FPGA receiver or separate AF chain | Excluded from the current prototype, not an implied future purchase. |

A sensor's “MIPI” interface is not the MCU's display DSI interface.
Capture acceptance requires scene-focused contrast through the actual
screen, film-plane agreement across the field, low-light behavior and
measured latency. A clear image of screen grain is a failure, not success.

## EVF displays

Retain a rigid integrated high-density Micro-OLED capsule. Panel and
eyepiece together determine apparent finder size and eye relief.

| Candidate / approach | Public baseline / role | Qualification work |
| --- | --- | --- |
| **Sony ECX339A** | 0.5-inch UXGA class, LVDS; first high-density panel investigation. | Full timing/pixel mapping, documented standard bridge/controller, power sequence, actual panel price and eyepiece fit. |
| **Sony ECX339F** | Similar high-density LVDS class with greater listed brightness headroom. | Compare actual visibility, power and price; not an extra panel in the BOM. |
| **Documented native-MIPI-DSI Micro-OLED module** | Alternative assembly approach, **Q; no SKU selected**. Avoids an LVDS conversion if a compatible module exists. | Identify a supplier, full native timings, interface configuration, controller contents, low-quantity price and professional optical quality. |

Source: [Sony OLED microdisplay lineup](https://www.sony-semicon.com/en/products/microdisplay/oled.html).

**Do not call ECX339A a MIPI panel.** Standard DSI-to-LVDS bridging is the
active approach to investigate, not proof that any generic LVDS bridge
can drive Sony's mapping. No custom Sub-LVDS translator or FPGA is
allowed in the current architecture. A vendor controller/module is
acceptable only after its contents and compatibility are documented.

**Acceptance:** correctly bounded negative area/aspect ratio, sharp
corners, low distortion, eyeglass clearance, manual diopter, overlays and
measured sensor-to-eye latency. A high-density panel does not imply that
the chosen MCU can feed full-native resolution at 60 Hz. Qualify a real
mode with enough memory, link bandwidth and CPU margin.

See [standard interface bridges](#standard-interface-bridges) and the
[build-plan link/memory gates](build.md#bounded-compute-and-pcb-design).

## Eyepiece and diopter

These are custom optical/mechanical approaches, not qualified catalogue
eyepiece assemblies.

| Approach | Benefit | Cost or risk | Status |
| --- | --- | --- | --- |
| **Manual wheel/cam moving an eyepiece lens group** | Preferred tactile, passive adjustment; no actuator or power draw. | Prescription, cam travel, backlash, adjustment retention, and sealing need design. | Baseline investigation. |
| **Manual slider/helicoid adjustment** | Alternative passive mechanism if simpler to package or machine. | Accidental movement, friction, ergonomic reach, and travel calibration. | Compare against wheel on a physical mock-up. |
| **Motorized optical adjustment through a menu** | Removes external adjustment hardware; could store settings. | Adds motor, sensing, power, failure modes, and software; pixel sharpening cannot replace optical diopter adjustment. | Later study only, not baseline. |

Specify the diopter range and eye-relief target after prescription and
user testing. Do not freeze a range by copying an unrelated camera.

## Rear display

**Complete-prototype shortlist; not installed in the B2/B3 bench.**
First investigate a standard SPI-controller module to leave MCU DSI
available to the EVF. No Arduino shield/development carrier belongs in
the camera. A dedicated display controller remains a peripheral, not a
second camera application processor.

| Candidate | Catalogue baseline | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **Newhaven NHD-3.5-320240FT-CSXP-T** | 3.5-inch SPI FT812-controller IPS module, 320 × 240. | First lower-complexity prototype menu/status route; no shared DSI output. | Resolution/label legibility, module depth/fit, bounded SPI updates, sunlight behavior and custom carrier. |
| **Newhaven NHD-3.5-640480EF-MSXP** | 3.5-inch IPS, 640 × 480, MIPI interface, without touch. | Physical-controls-first rear display with no touch stack. | Outdoor readability, cover bonding, sealing, backlight supply, and viewing angle. |
| **Newhaven NHD-3.5-640480EF-MSXP-CTP** | Same nominal size/resolution class, capacitive touch; vendor specifies MIPI DSI. | Optional touch for menus, playback, and profiles—not required routine shooting. | Wet/gloved behavior, touch controller, cover geometry, and additional power/cost. |

Sources: [SPI-controller module](https://newhavendisplay.com/3-5-inch-ips-eve-resistive-tft-lcd-module/),
[non-touch module](https://newhavendisplay.com/3-5-inch-ips-tft-mipi-interface-without-touchscreen/),
[touch module](https://newhavendisplay.com/3-5-inch-tft-display-640x480-sunlight-readable-capacitive-touchscreen-ips-mipi-dsi-interface/),
[CTP specification](https://newhavendisplay.com/content/specs/NHD-3.5-640480EF-MSXP-CTP.pdf).

These are comparison baselines, not a frozen size or resolution. Evaluate
overlay/menu readability before accepting VGA. The module itself does
not establish body sealing. Check the specified backlight voltage and
budget a boost supply where required. The VGA listing specifies four-lane
DSI; two-lane MCU compatibility and any dual-display routing are unproved.
The SPI proposal is not a frozen final panel or equivalent-resolution swap.

## Real-time MCUs

A **single** MCU owns viewing, focus/overlays, controls and deterministic
mirror/shutter sequencing. Bare metal or lightweight RTOS only. No
application processor, compute module, companion control MCU, complex
compute power-management IC or DDR subsystem is shortlisted.

| Candidate | Relevant baseline | Investigation priority | Qualification work |
| --- | --- | --- | --- |
| **ST STM32U5A9NJ** | Cortex-M33, 2.5 MB SRAM, parallel DCMI, graphics/display peripherals and two-lane MIPI DSI. | First single-MCU investigation for the full viewing/EVF path. | Exact package/pin multiplexing, camera bridge, display timings, external static framebuffer needs, DMA/graphics contention and worst-case timer margin. No native CSI-2 receiver. |
| **ST STM32H563** | Cortex-M33, 640 KB RAM and parallel DCMI; strong real-time-control peripherals. | Lower-memory alternative for reduced-resolution experiments, **not a direct-MIPI EVF solution**. | No native MIPI DSI/LTDC display engine. A qualified standard controller path is required; do not imply bare H563 drives ECX339A. Acquisition, rendering and timing must fit memory/bandwidth. |

Sources: [STM32U5A9NJ](https://www.st.com/en/microcontrollers-microprocessors/stm32u5a9nj.html),
[STM32H563 family](https://www.st.com/en/microcontrollers-microprocessors/stm32h563-573.html),
[ST DCMI/peripheral comparison](https://www.st.com/resource/en/application_note/an5020-introduction-to-digital-camera-interface-dcmi-for-stm32-mcus-stmicroelectronics.pdf).

Hardware timer/interlock authority, watchdogs, current limits and reset/
brownout behavior remain necessary. Prove that video DMA and display
composition cannot compromise shutter timing or actuator shutdown.
Keeping firmware on one MCU does not make all tasks equal priority.

## Standard interface bridges

These are separate camera and display functions, not competing chips.

| Function / candidate | Manufacturer role | Main integration gate |
| --- | --- | --- |
| **Camera: Toshiba TC358746AXBG** | CSI-2/parallel interface conversion. | Exact lane/rate and pixel format, input/output clocks, voltages, fine-pitch package and MCU DCMI mapping; verify current availability. Not an ISP or scaler. |
| **EVF: TI SN65DSI83** | MIPI DSI-to-LVDS bridge. | Actual Sony-compatible LVDS pixel/timing mapping and supported panel mode; generic LVDS compatibility is insufficient. Not a framebuffer or scaler. |
| **Qualified module/controller route** | Alternative packaging for either function, Q pending supplier documentation. | Identify contents and included costs. No FPGA/custom translator or hidden application processor; do not add module prices to already included bare chips. |

Sources: [Toshiba TC358746AXBG](https://toshiba.semicon-storage.com/eu/semiconductor/product/interface-bridge-ics-for-mobile-peripheral-devices/camera-interface-bridge-ics/detail.TC358746AXBG.html),
[TI SN65DSI83](https://www.ti.com/product/SN65DSI83).

A matched lane count alone does not establish compatibility. First
bring-up uses documented modes/test patterns and controlled PCB layouts.
Two-to-four-layer feasibility must be demonstrated for the exact packages
and high-speed links before accepting the fabrication allowance.

## Persistent storage

### Bench memory and firmware

| Approach | Role | Qualification work |
| --- | --- | --- |
| **MCU internal flash/SRAM** | Firmware, calibration and bounded low-resolution luma buffers; preferred minimum parts. | Frame/DMA buffers, stack, code and control-task headroom; flash update/recovery and wear limits. |
| **Small external static SRAM/PSRAM, approximately 4–8 MB if needed** | Optional framebuffer capacity, **not DDR**. | Actual part/interface selection, concurrent scanout/write bandwidth, burst latency and PCB routing. The build allowance is not a chosen memory SKU. |

No gigabyte managed-storage array or operating-system image is needed
for B2/B3. High-density EVF buffering can still exceed MCU SRAM; calculate
it explicitly. Optional external memory cannot be counted as zero unless
a working alternative removes the need.

### Complete-prototype state journal

| Approach | Benefit | Qualification work |
| --- | --- | --- |
| **Internal flash with bounded wear-leveled journal** | No extra part if update frequency/power-fail timing fit. | Redundant records, sequence numbers, CRC, lifetime writes and brownout tests. |
| **External SPI F-RAM; Infineon CY15B104Q family as a reference** | Optional endurance comparison for actual transport/exposure journaling; F07 includes a small persistence allowance. | Size appropriately; interrupted writes must not create a valid but incorrect exposure/transport state. No extra F-RAM cost if internal flash meets the requirement. |

Source: [Infineon CY15B104Q](https://www.infineon.com/part/CY15B104Q-SXI).

F-RAM does not make a multi-field transaction atomic. Contact-sheet
storage/export is deferred and must be sized separately if implemented.

## Complete-prototype assemblies

Wind/transport, rear screen, battery/charging, controls, mount, enclosure
and wireless are now explicitly included in the complete F-ledger
prototype. They remain excluded only from the B2/B3 bench, not the
current complete-camera cost. Selection and qualification are still open.

## Wind motors

Measure spool torque, roller drag, start/stall behavior, gearing, noise,
and duty cycle using real film before fixing motor size or winding.

| Candidate | Type | Why investigate | Main qualification risk |
| --- | --- | --- | --- |
| **Maxon DCX 16 S with a qualified gearbox** | Brushed DC. | Compact professional motor family; straightforward bidirectional electrical control, used forward-only for film. | Brush life, gearbox noise/backlash, winding voltage, torque/current, and recurring cost. |
| **FAULHABER 1524 SR with a qualified gearbox** | Brushed coreless DC. | Comparable small precision-drive alternative. | Same real-roll life/torque tests; do not compare bare-motor prices against complete geared drives. |
| **Maxon ECX SPEED 16 drive family** | Brushless. | Alternative if measured brush-life/noise requirements justify commutation complexity. | High-speed family needs appropriate gearing; driver/Hall configuration, startup torque, EMI, and cost. |

Sources: [Maxon DCX 16 S catalogue](https://www.maxongroup.com/medias/sys_master/root/9394601394206/Cataloge-Page-EN-105.pdf),
[FAULHABER 1524 SR datasheet](https://www.faulhaber.com/fileadmin/Import/Media/DE_1524_SR_DFF.pdf),
[Maxon ECX SPEED 16 family](https://www.maxongroup.com/maxon/view/driven/s/maxon_driven_ios/906a17a018bd4184b68d5023af30432c/driven_0114_web_en/systems).

A premium motor is a candidate, not a requirement. Select the least costly
qualified drive meeting lifetime and film-handling needs. Shared drive
electronics do not require identical gearing or motors in every format.

## Motor drivers

| Candidate | Compatible motor approach | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **TI DRV8876** | Brushed DC / H-bridge. | Integrated current regulation and feedback for transport supervision. | Continuous current and thermal limits; catalogue peak current is not a sustained torque budget. |
| **TI DRV8316** | Three-phase brushless. | Integrated driver route for the brushless study. | Commutation firmware, sensors, startup behavior, fault response, EMI, and actual battery rail compatibility. |

Sources: [DRV8876](https://www.ti.com/product/DRV8876),
[DRV8316](https://www.ti.com/product/DRV8316).

These are alternatives for different motor topologies, not interchangeable
parts. Motor faults must not collapse the MCU or corrupt film state.

## Film-motion sensing

Measure **linear film travel at a qualified roller**, not motor/spool
rotation alone. Roller grip, runout, circumference, backing-paper
thickness, and slip dominate the complete error budget.

| Candidate / approach | Sensing principle | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **ams OSRAM AS5047P on the travel roller** | Magnetic rotary angle measurement, SPI. | Direct angle feedback with no exposed optical slot. | Magnet geometry/alignment, field interference, rollover handling, roller calibration, and current supply status. |
| **TI TMAG5170 on the travel roller** | Precision three-axis magnetic field sensing; angle computed/calibrated by MCU. | Alternative magnetic geometry and control integration. | Angle reconstruction, offset/drift, magnet tolerances, stray fields, and travel accuracy. |
| **Enclosed optical quadrature encoder on the roller** | Custom encoder assembly; exact sensor/scale not selected. | Independent comparison where magnetic interference is troublesome. | Dust/light isolation, optical aging, alignment, quadrature counts, and roller slip. |

Sources: [AS5047P datasheet](https://look.ams-osram.com/m/d05ee39221f9857/original/AS5047P-DS000324.pdf),
[TMAG5170](https://www.ti.com/product/TMAG5170).

Encoder bit depth is not film-position accuracy. Qualify start/middle/end
of roll and forward-only recovery without scratching film.

## Charging and USB-C PD

| Candidate system | Why investigate | Main qualification work |
| --- | --- | --- |
| **TI TPS25751 + BQ25798** | Vendor-documented PD-controller/charger pairing provides a coherent first reference. | Adapt power path, charge settings, PD policy, connectors, ESD, thermal limits, and camera load sharing. |
| **ST STUSB4500 + TI BQ25798** | Alternative sink-only PD controller with independently engineered charger integration. | This is an ABBE proposed pairing, not a verified reference design. Validate PD contract changes, inrush, charger limits, and safe fallback. |

Sources: [TPS25751](https://www.ti.com/product/TPS25751),
[BQ25798](https://www.ti.com/product/BQ25798),
[TI paired evaluation design](https://www.ti.com/tool/USB-PD-CHG-EVM-01),
[STUSB4500](https://www.st.com/en/interfaces-and-transceivers/stusb4500.html).

Evaluation designs are references, not camera battery boards. A PD
controller does not regulate the battery charge by itself. Charger
ratings do not require ABBE to use maximum power/current.

Prove operation at the selected minimum supported input, battery charge
temperature limits, concurrent viewing/charging, motor surge, connector
heating, and source removal during an exposure or advance.

## Battery construction

The user removes a complete protected, keyed pack—not individual cells.
The following 2S options are packaging studies, not a frozen series count
or a DIY pack specification.

| Approach | Candidate cell basis | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **Protected removable pack using two 18650 cells** | Panasonic NCR18650GA as an initial cell reference. | Established cylindrical form; capacity-first grip packaging study. | Grip dimensions, mass, pack-vendor qualification, peak discharge, charging, contact retention, and transport certification. |
| **Protected removable pack using two 18500 cells** | Panasonic NCR18500A as a shorter-cell reference. | Reduced compartment length if ergonomics outweigh capacity. | Runtime/current margin, sourcing, pack protection, and volume inside the structural grip. |
| **Qualified custom prismatic pack** | Cell/vendor not yet selected. | Alternative if cylindrical geometry prevents a comfortable grip. | Tooling/MOQ, swelling clearance, mechanical protection, lifecycle, and safe field replacement. |

Sources: [Panasonic NCR18650GA](https://energy.panasonic.com/eu/business/products/lithium-ion/models/NCR18650GA),
[Panasonic industrial battery catalogue](https://energy.panasonic.com/dam/master/pdf/eu/catalog/Panasonic_Industrial-Batteries-For-Professionals_Short-Form-Catalog.pdf).

Compare usable watt-hours at actual loads and temperatures, not only mAh.
Pack latch/door, terminal shrouding, seals, charger, protection, and grip
load path form one assembly. A battery door is not a structural handhold.

## Pack monitoring and protection

| Candidate | Role | Qualification work |
| --- | --- | --- |
| **TI BQ28Z610** | Gauge/protection approach for a 1–2-series-cell pack. | Cell model/learning, external components, cutoff behavior, temperature sensing, current calibration, and pack firmware. |
| **TI BQ40Z50-R2** | Wider 1–4-series-cell gauge/protection family comparison. | Select only if its capability is needed; compare complexity and supplier support against the smaller topology. |

Sources: [BQ28Z610](https://www.ti.com/product/BQ28Z610),
[BQ40Z50-R2](https://www.ti.com/product/BQ40Z50-R2).

These do not replace a charger or a complete qualified pack. Validate
protection FETs, fusing, thermistors, fault independence, and safe battery
removal under camera load.

Qualify the owner-directed provisional 3% shutdown reserve against
load/temperature/aging-dependent usable energy, voltage sag, gauge error
and protection cutoff. Verify early shutter closure, unpowered retention,
sudden-disconnection closure and persistent state recovery under
[shutter.md](shutter.md#battery-reserve-and-film-safe-shutdown). No gauge
candidate or percentage alone establishes film-safe shutdown.

## Optical and exposure assemblies

Complete medium-format screen/relay, mirror, gate, and shutter assemblies have
not been sourced. The following are **custom design approaches**, not
claims that catalogue parts are ready to purchase.

### Focusing screen and fixed relay

One matte screen is imaged by one CMOS above it. No secondary AF path.

| Approach | Role | Main qualification work |
| --- | --- | --- |
| **Available matte medium-format screen + small fixed reduction lens** | Active simple bench route; custom machined/printed carrier and screen shims. | Full field, screen/film-plane equivalence, grain rejection, light loss, aberrations and low-light scene detail. |
| **Available optical elements in a fixed custom carrier** | Alternative inexpensive relay assembled in-house after optical simulation. | Prescription, conjugates, baffling and measured field performance. Adjustment may be used during calibration, then locked. |
| **Custom screen/relay prescription** | Deferred only if simple routes fail and owner approves new effort/cost. | No optical-design/manufacturing contract is assumed by the current parts allowance. |

Focus metrics must follow taking-lens scene focus, not the stationary
matte grain. Test field corners, apertures and real lens behavior.
Eyepiece diopter is separate and cannot correct screen-to-film misalignment.

### Mirror actuation

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Rotary VCA / limited-angle torquer at a fixed mirror pivot** | Owner-preferred VCA direction; first study in [mirror.md](mirror.md), superseding spring/sear/geared-return motion. | Swept lens/screen clearance, actual inertia, torque versus angle, current/voltage, angle feedback, active braking, unpowered retention and optical registration. No selected actuator or proven fit. |
| **Linear VCA with short linkage** | Active central-floor comparison under the owner's 645 packaging direction; compare with side rotary drive. No selected part or demonstrated fit. | Lever ratio, compliance/lost motion, reflected inertia, stroke, moving cables/magnets, tripod/driver keep-outs and all mirror timing/registration tests. |
| **Progressive brake / rotary or eddy-current damping** | Investigate reduced launch/stop vibration and rebound. | Size, drag, temperature, aging, magnetic interference and measured settling; damping must not define the optical stop. |

Use **one primary mirror only**, with repeatable down/up stops, position
sensing and clearance. No sub-mirror, secondary linkages or second-mirror
stop set. Reuse control methods/parts where qualified; mirror geometry
remains format-specific. Wind-motor candidates are not automatically suitable
mirror actuators.

### Focal-plane shutter

| Approach | Role | Main qualification work |
| --- | --- | --- |
| **Custom guided blade packs with one VCA per curtain** | Owner-selected direct drive; four blades per pack is the initial geometry study in [shutter.md](shutter.md). Replaces spring/sear/cocking baseline. | Opacity/fatigue, guided overlap, actual force/current/voltage, matched feedback trajectories, covered return, active braking, isolated emergency closing energy and complete 2 fps. F16/F17 are Q. |
| **Rolled flexible curtains with VCA leading-edge drive** | Separate geometry alternative if blade-pack trials justify comparison. | Winding/tape/bend fatigue and changing inertia/radius in addition to the same timing/safety qualification; not a drop-in substitute. |

A 35 mm shutter opening does not cover 645. The complete prototype studies
645 30 s–1/4000 s plus Bulb and 1/125 s normal sync following owner
refinement October 11, 2026; 1/2000 s and 1/30–1/60 sync remain
development checkpoints, not accepted lower product objectives. These are unvalidated targets,
not frozen product claims. B3's slow proof mechanism is insufficient for
that complete scope. Owner direction, October 10, 2026 supersedes donor-
first and complete-module purchasing: design the mechanism ourselves,
with qualified purchased subcomponents/specialist processes as needed.
Scale the parameterized design to other formats with independent
mechanical/timing verification. The owner-corrected shutter endurance target
is 100,000–150,000 cycles; actual lifetime remains unvalidated.

Compare modest blade-thickness increases for measured opacity, wear/life,
stiffness, mass and pack clearance. Carbon/CNT materials remain
unqualified; VCA drive is selected as an architecture direction, with
actual components and performance unqualified. Lens-release sensing
and a positive unlock interlock must verify body coverage before removal,
including passive adapters and an unpowered body; mount implementation
and any additional parts remain open.

Owner direction also adds optional native leaf-shutter interoperability
to current body/mount design for higher qualified flash sync. Define
capability/timing contacts, fully-open body state and film-safe sequencing
under [shutter.md](shutter.md#optional-leaf-shutter-lens-mode). The lens
mechanism itself is a separate optional program, not a selected part.

Actuator/control principles: [H2W voice-coil control](https://www.cdn.h2wtech.com/category/voice-coil-stages)
and [H2W linear/limited-angle motion integration](https://h2wtech.com/page/linear-stages).
These are manufacturer technology leads, not a selected compact camera
actuator, documented body fit or quote. Obtain exact force/torque curves,
stroke, resistance/inductance/back EMF, moving mass, thermal/current
limits, feedback interface, dimensions, lifecycle and delivered price.

### Film gate and pressure plate

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Precision gate datum in the chassis with replaceable polished wear surfaces** | Integrated structure while keeping film-contact parts serviceable. | Flatness, rail height, finish, scratches, tolerance stack, and reassembly. |
| **Precision metal gate insert and matched pressure-plate module** | Independently inspectable/serviceable film-contact assembly. | Mounting datums, fastening distortion, calibration, and repeatable film plane. |

Compare inspection and repair cost, not just part count. Format-specific
film geometry must not be compromised to make an insert universal.

## Controls and inputs

### Buttons

| Candidate family | Investigation role | Qualification work |
| --- | --- | --- |
| **Alps Alpine SKRA sealed tactile-switch variants** | First comparison where switch-level sealing and life are useful. | Exact suffix, force/travel, supplier life conditions, soldering, and body seal stack. |
| **Alps Alpine SKRP; SKRPASE010 as a compact reference** | Smaller tactile switch for protected internal button assemblies. | Not assumed sealed; evaluate external gasket, cycle life, actuation feel, and service replacement. |

Sources: [Alps tactile-switch selection guide](https://tech.alpsalpine.com/assets/pdf/TSW_SelectionGuide_250801.en.pdf),
[Alps SKRPASE010](https://tech.alpsalpine.com/c/products/detail/SKRPASE010/).

Neither entry establishes a two-stage shutter-release assembly.
Prototype shutter stages separately for tactile distinction, debounce,
sealed mechanics, and life.

### Command wheels

| Approach | Benefit | Qualification work |
| --- | --- | --- |
| **Magnetic encoder plus mechanical detents; AS5047P-class sensing** | Noncontact electrical measurement; tactile feel designed independently. | Power budget, magnet interference, detent wear, sealing, event accuracy, and manufacturing cost. |
| **Qualified contact rotary encoder from Alps or comparable industrial supplier** | Potentially simpler/less expensive electrical integration. | Exact SKU must meet measured wheel-life needs; standard catalogue encoders with low rotation-life ratings are not automatically acceptable. |

Source: [Alps encoder catalogue](https://tech.alpsalpine.com/e/products/category/encorders/sub/02/).
A noncontact sensor does not eliminate mechanical wear.

The same logical controls and assignments apply across bodies; placement
may differ. At least two assignable rear buttons support momentary Active
Focus Point activation. Automatic assistance is the baseline interaction;
no joystick-directed focus-box requirement is introduced.

## Mount and adapter approaches

### Native mount construction

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Replaceable wear-resistant metal bayonet insert on the integral aluminum chassis** | Preserves chassis load path while making the wear surface serviceable. | Register, concentricity, preload, lock, fasteners, wear, galvanic behavior, and flange calibration after service. |
| **Machined mount ring with a qualified surface-hardening/finish system** | Alternative material/process balance. | Repeated lens changes, finish thickness, distortion, wear debris, and repairability. |

Material and treatment remain open. Do not freeze the register, diameter,
or native lens design around an unverified legacy adapter.

### Legacy adapters

| Approach | Launch role | Main qualification work |
| --- | --- | --- |
| **Passive precision adapter** | First route to compatible manual lenses and M/stopped-down Av testing. | Register, infinity focus, image coverage, mirror clearance, aperture operation, and lens support. |
| **Mechanical aperture-linked adapter** | Broader operation where the donor mechanism permits. | Stop-down sequencing, calibration, spring forces, wear, and actual mode support. |
| **Electronic adapter with qualified protocol translation** | Later compatibility product where useful and legally/supportably implementable. | Communication rights, contacts, lens identity, aperture/focus operation, firmware matrices, and failures. |

These are compatibility products, not claims that every medium-format
lens adapts. Keep exact supported lens/adapter combinations in a tested
matrix; do not advertise unsupported Tv/P or autofocus.

## Panels and RF window

The structural baseline stays CNC-machined aluminum. These options concern
nonstructural covers or localized antenna windows.

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Glass-fiber-reinforced engineering polymer upper cover/window** | Potential stiffness and RF access without a full metal enclosure. | Resin/filler, frequency-dependent loss, dimensional stability, molding/machining cost, seals, and antenna test. |
| **Unfilled engineering polymer upper cover/window** | Alternative RF/material and prototype-machining balance. | Creep, impact, UV, heat, finish, screw retention, and antenna performance. |
| **Aluminum exterior with a localized polymer antenna window** | Retains metal finish over most of the body. | Window size/location, nearby conductors, hand loading, sealing, and final antenna tuning. |

These are proposed material architectures, not validated RF claims.
Do not substitute carbon-fiber-filled material and assume equivalent RF
transparency. Antenna performance must be tested in the assembled camera,
including grip/hand, lens, battery, cables, and charging states.

## Wireless modules

| Candidate | Manufacturer baseline | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **TI CC3301MOD** | Wi-Fi/BLE companion radio with SPI/SDIO host paths and an MCU/RTOS driver route. | First complete-prototype connectivity investigation without Linux or another camera-control MCU. | Driver port, stack/firmware RAM, bus/pin conflicts, antenna and actual host performance; module is not a camera processor. |
| **Murata Type 1YN** | CYW43439-based 2.4 GHz Wi-Fi/Bluetooth module; SDIO Wi-Fi interface. | Restrained first comparison for profiles, metadata, and contact sheets. | Linux driver/firmware, antenna layout, throughput, sleep power, module SKU and lifecycle. |
| **Murata Type 2AE** | Dual-band Wi-Fi/Bluetooth module family. | Alternative where 5 GHz or stronger transfer performance has demonstrated value. | Exact bus/variant, software support, additional power/cost, antenna arrangement, and regional approval. |

Sources: [TI CC3301MOD](https://www.ti.com/product/CC3301MOD),
[TI MCU/RTOS software](https://www.ti.com/tool/CC33XX-SOFTWARE),
[Murata Type 1YN datasheet](https://www.murata.com/products/productdata/8815814344734/TYPE1YN.pdf?1743996616000=),
[Murata Type 2AE](https://www.murata.com/en-us/products/connectivitymodule/wi-fi-bluetooth/overview/lineup/type2ae).

Module certifications do not eliminate final-host compliance work.
Wireless is not on the critical shutter/transport path, and required
photographic operations work offline. Do not choose an obsolete module
merely because an old evaluation board supports it.

## Selection record and next comparison

Before promoting any entry, record:

| Evidence | Required answer |
| --- | --- |
| Requirements | Which shared/product requirements does it satisfy, and with what margin? |
| Integration | Exact SKU, interface modes, drivers/tools, optics, bridges, power, and calibration. |
| Supply | Written availability/lifecycle, volume terms, access restrictions, lead time, spares, and change notifications. |
| Cost | Actual first-order material cash and included support; separate owner effort and reusable tooling. Later product costs are not bench charges. |
| Tests | What has actually been measured, on which revision, and what remains uncertain? |
| Reuse | Which formats can use it unchanged; which need carriers, optics, gearing, or recalibration? |
| Alternatives | Why the other shortlisted option was rejected; what would trigger reconsideration? |

**First system proof:** obtain sensor/panel mode documentation, then
qualify one camera-bridge → single-MCU → display-bridge/panel chain before
committing to the complete optical fixture. Compare IMX283/IMX299 optical
and mode fit without buying every candidate.

The fallback is a different documented sensor/panel/interface combination
within the single-MCU and single-screen-sensor rules, not restoration of
the removed application-compute or dual-sensor architecture. Request an
explicit owner decision if no allowed combination meets the viewing/focus
tests. No complete end-to-end parts combination is qualified yet.


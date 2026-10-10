# ABBE Component Candidates

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

Research baseline: October 9, 2026. Companion to the
[shared architecture](ABBE_Shared_Architecture.md), not a released BOM.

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
- **Cost:** obtain quotations at prototype, 100-unit, and 300-unit volumes.
  Include tooling, optics, bridges, tuning, royalties, test, assembly,
  yield, spare parts, and engineering effort—not just semiconductor price.

Public listings do not establish sensor PDAF access, supplier willingness
to sell at ABBE volumes, or affordable complete camera integration.

## Navigation

| Group | Comparisons |
| --- | --- |
| Viewing | [Sensors](#viewing-sensors), [EVF displays](#evf-displays), [eyepiece/diopter](#eyepiece-and-diopter), [rear screen](#rear-display). |
| Compute | [Application processors](#application-processors), [MCUs](#real-time-mcus), [storage](#persistent-storage). |
| Transport | [Motors](#wind-motors), [drivers](#motor-drivers), [motion sensing](#film-motion-sensing). |
| Power | [Charging/PD](#charging-and-usb-c-pd), [battery construction](#battery-construction), [pack protection](#pack-monitoring-and-protection). |
| Body | [Optical/exposure assemblies](#optical-and-exposure-assemblies), [controls](#controls-and-inputs), [mount/adapters](#mount-and-adapter-approaches), [panels](#panels-and-rf-window). |
| Connectivity | [Wireless modules](#wireless-modules). |

## Viewing sensors

**Selection gate:** ABBE-accessible dense phase-detection, dual-pixel, or
equivalent focus measurements, plus adequate reduced-resolution live-view
rate, low-light performance, and calibrated focus-plane equivalence.
Megapixels alone do not qualify a sensor.

The following Sony parts are **image-sensor investigation candidates,
not confirmed Active Focus Point solutions**. Supplier confirmation of
focus-data access is a prerequisite for promotion to a system prototype.

| Candidate | Publicly listed characteristics | Why investigate | Main qualification risk |
| --- | --- | --- | --- |
| **Sony IMX571** | APS-C, approximately 26 MP, 3.76 µm pixels, SLVS-EC. | Matches the desired APS-C sensor class; larger photosites are attractive for the viewing study. | Listed full-resolution rate is 16 fps. Obtain actual binning/windowing modes; SLVS-EC reception and focus-data access are unresolved. |
| **Sony IMX299** | Four Thirds, approximately 11 MP, 4.63 µm pixels; MIPI and SLVS-EC listed. | Useful lower-resolution system comparison with a potentially simpler MIPI path. | Confirm which modes/rates use MIPI; catalogue 60 fps is not proof of the desired interface/mode combination. |
| **Sony IMX283** | One-inch, approximately 20 MP, 2.4 µm pixels, MIPI; listed full-resolution rate 22 fps. | Smaller sensor/relay packaging and a direct-MIPI investigation route. | Low-light margin, stronger optical reduction, usable live-view modes, and accessible focus measurements need evidence. |

Source: [Sony camera-sensor lineup](https://www.sony-semicon.com/en/products/is/camera/index.html).

### Sensor-to-processor compatibility

| Sensor interface | Consequence for ABBE |
| --- | --- |
| MIPI CSI-2 | Investigate a direct connection to the shortlisted processors; lane rate, RAW packing, embedded focus data, and drivers still must match. |
| SLVS-EC | Not directly interchangeable with MIPI CSI-2. Budget a qualified receiver/bridge, potentially FPGA-based, or change the sensor/processor combination. |

Sony describes receiver implementation in its
[SLVS-EC technology overview](https://www.sony-semicon.com/en/technology/is/slvsec.html).
A bridge adds power, board area, firmware, cost, and lifecycle exposure.
Do not assume an inexpensive APS-C sensor yields an inexpensive subsystem.

**Next evidence:** written sensor mode/interface documentation, access
terms for focus data and calibration, sample availability, and a measured
relay-to-EVF prototype. If none passes the focus gate, replace this list;
do not silently downgrade the feature to ordinary peaking.

## EVF displays

All three are genuine camera-oriented OLED microdisplay candidates.
The apparent finder size comes from the eyepiece as well as the panel;
diagonal size alone does not establish a professional finder.

| Candidate | Public catalogue baseline | Investigation role | Qualification work |
| --- | --- | --- | --- |
| **Sony ECX339A** | 0.5-inch UXGA, 1600 × RGB × 1200, LVDS, listed 1,000 cd/m². | Balanced first comparison for detail, cost, and packaging. | Eyepiece magnification, frame-rate modes, optical efficiency, dark adaptation, drive electronics. |
| **Sony ECX342A** | 0.64-inch QXGA, 2048 × RGB × 1536, LVDS, listed 1,000 cd/m². | Higher-detail/larger-panel alternative if viewing benefit justifies cost and volume. | Larger optics/envelope, power, thermal behavior, and usable eye relief. |
| **Sony ECX339F** | 0.5-inch UXGA, LVDS, listed 3,000 cd/m². | Brightness-headroom alternative in a similar panel class. | Compare measured outdoor usability against extra cost/power; maximum luminance need not be normal operating brightness. |

Source: [Sony OLED microdisplay lineup](https://www.sony-semicon.com/en/products/microdisplay/oled.html).

**Drive-interface caution:** a processor advertising LVDS is not proof
it directly drives a Sony panel. Confirm pixel mapping, clocks, signaling,
power sequencing, frame rates, and any required controller/bridge.

**Optical acceptance:** exact film-frame coverage, format-dependent aspect
ratio, sharp corners, low distortion, eyeglass clearance, adjustable
diopter, overlay legibility, and low end-to-end latency. Test the complete
finder, not an exposed display on a bench.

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

| Candidate | Catalogue baseline | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **Newhaven NHD-3.5-640480EF-MSXP** | 3.5-inch IPS, 640 × 480, MIPI interface, without touch. | Physical-controls-first rear display with no touch stack. | Outdoor readability, cover bonding, sealing, backlight supply, and viewing angle. |
| **Newhaven NHD-3.5-640480EF-MSXP-CTP** | Same nominal size/resolution class, capacitive touch; vendor specifies MIPI DSI. | Optional touch for menus, playback, and profiles—not required routine shooting. | Wet/gloved behavior, touch controller, cover geometry, and additional power/cost. |

Sources: [non-touch module](https://newhavendisplay.com/3-5-inch-ips-tft-mipi-interface-without-touchscreen/),
[touch module](https://newhavendisplay.com/3-5-inch-tft-display-640x480-sunlight-readable-capacitive-touchscreen-ips-mipi-dsi-interface/),
[CTP specification](https://newhavendisplay.com/content/specs/NHD-3.5-640480EF-MSXP-CTP.pdf).

These are comparison baselines, not a frozen size or resolution. Evaluate
overlay/menu readability before accepting VGA. The module itself does
not establish body sealing. Check the specified backlight voltage and
budget a boost supply where required.

## Application processors

**Workload:** reduced-resolution viewing, focus analysis, metering,
display composition, profiles/contact sheets, connectivity, and updates.
Do not size DDR/storage for high-resolution final-image processing that
this film camera does not perform.

| Candidate | Relevant manufacturer capabilities | Investigation role | Main integration risk |
| --- | --- | --- | --- |
| **NXP i.MX 8M Plus** | Camera CSI interfaces, integrated ISP, display interfaces including DSI/LVDS. | First balanced camera/UI integration comparison. | Sensor driver and ISP tuning availability, continuous-view power, display compatibility, BSP maintenance. |
| **ST STM32MP25 family** | Camera/ISP and display capabilities depend on exact variant. | Alternative industrial embedded platform; select the smallest SKU meeting the complete pipeline. | Verify actual SKU/package features, ISP tools, sensor support, simultaneous displays, and software maturity. |
| **TI AM62A7** | CSI-2 input, ISP/vision acceleration; display output is parallel DPI. | Useful if focus/vision algorithms justify its accelerators. | DPI is not DSI. EVF/rear routing may require bridges or switching; prove power and tuning costs before choosing it. |

Sources: [NXP i.MX 8M Plus](https://www.nxp.com/products/i.MX8MPLUS),
[ST STM32MP25 overview](https://blog.st.com/stm32mp25/),
[ST family datasheet](https://www.st.com/resource/en/datasheet/stm32mp255d.pdf),
[TI AM62A7](https://www.ti.com/product/AM62A7),
[TI ISP integration guidance](https://e2e.ti.com/support/processors-group/processors/f/processors-forum/1304287/faq-am62a7-how-to-use-the-isp-on-am62a).

None has been demonstrated with an ABBE sensor and EVF. “Integrated ISP”
does not imply a ready driver, unrestricted tuning tools, or phase-data
support. Measure acquisition → focus analysis → overlay → display latency.

### Processor packaging options

| Approach | When useful | Acceptance condition |
| --- | --- | --- |
| **Professional industrial SoM on a custom carrier** | Small volume; reduces DDR/BGA bring-up risk and engineering cost. | Contractual lifecycle/support, qualified connector retention, boot/update control, thermal and EMC evidence. |
| **Custom processor/DDR/PMIC PCB** | When module size, recurring cost, supply, or interfaces justify extra engineering. | Controlled layout, manufacturing yield, firmware support, and service strategy. |

A commercial SoM is not inherently hobby-grade; an unqualified evaluation
board is not inherently production-ready. Compare full program cost.

## Real-time MCUs

A separately powered MCU owns shutter/mirror/transport sequencing,
interlocks, and fault-safe state. Cores inside the application processor
do not automatically provide that power/fault independence.

| Candidate | Relevant baseline | Why investigate | Qualification work |
| --- | --- | --- | --- |
| **ST STM32H563** | Cortex-M33 MCU with timers, ADCs, watchdogs, and embedded nonvolatile memory. | Broad control-tooling ecosystem and headroom for deterministic camera control. | Timer mapping, worst-case interrupt latency, memory protection, brownout behavior, and SKU/package selection. |
| **NXP MCX N24 / MCXN247** | Single Cortex-M33 variant within the MCX N family; avoids selecting a dual-core part merely for unused capability. | Alternative control ecosystem and peripheral mix. | Exact variant peripherals, pin multiplexing, retention, watchdog coverage, and measured control margin. |

Sources: [STM32H563](https://www.st.com/en/microcontrollers-microprocessors/stm32h563ri.html),
[NXP MCX N family](https://www.nxp.com/products/MCX-N94-N54-N53-N52-N24).

Neither makes a camera safe by itself. Hardware interlocks, current
limits, reset supervision, and validated state transitions remain needed.

## Persistent storage

### Application software and contact sheets

| Candidate | Role | Qualification work |
| --- | --- | --- |
| **Kingston industrial eMMC family; 4 GB EMMC04G-WT32 as an initial sizing reference** | Managed embedded storage for a restrained OS, profiles, and optional contact sheets. | Confirm BSP/image size, available capacity, endurance, power-loss behavior, temperature grade, and lifecycle. |
| **Micron industrial eMMC family** | Second sourcing/design comparison for managed NAND. | Choose capacity from the software budget, not a large catalogue example; validate boot compatibility and endurance. |

Sources: [Kingston embedded eMMC](https://www.kingston.com/unitedkingdom/en/embedded/emmc-embedded-flash?navigMW=mm),
[Micron eMMC](https://www.micron.com/products/storage/managed-nand/emmc).

“Second supplier” does not mean drop-in firmware/timing compatibility.
Keep metadata portable; do not depend on a single storage vendor.

### MCU-owned film-state journal

| Approach | Benefit | Qualification work |
| --- | --- | --- |
| **MCU internal flash with bounded, wear-leveled journal** | Lowest extra component count if write rate and power-fail timing fit. | Calculate lifetime writes; redundant records, sequence numbers, CRC, and brownout tests. |
| **External SPI F-RAM; Infineon CY15B104Q family as a reference** | High-endurance state storage if frequent journal writes justify another part. | Size downward if appropriate; ensure interrupted writes cannot create a valid but incorrect transport state. |

Source: [Infineon CY15B104Q](https://www.infineon.com/part/CY15B104Q-SXI).

F-RAM does not make a multi-field transaction atomic. Preserve the known
exposure state and explicitly represent uncertain advance position.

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

## Optical and exposure assemblies

Complete medium-format relay, mirror, gate, and shutter assemblies have
not been sourced. The following are **custom design approaches**, not
claims that catalogue parts are ready to purchase.

### Relay optics

| Approach | Use | Main qualification work |
| --- | --- | --- |
| **Custom reduction relay from an optical design/manufacturing partner** | Preferred production study matched to film format and viewing sensor. | Image-circle capture, optical conjugates, telecentricity where needed, aberrations, throughput, alignment, and thermal drift. |
| **Commercial optical elements in a custom adjustable carrier** | Lower-commitment proof-of-principle rig and possible production starting point. | Demonstrate full field, focus-plane equivalence, low-light performance, stability, and affordable tolerances before promotion. |

A sharp center image is insufficient. Focus assistance must agree with
the negative across the field, apertures, supported lenses, and diopters.

### Mirror actuation

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Geared motor/cam with controlled acceleration and positive stops** | Explicit mechanical sequencing and programmable settling behavior. | Noise, impulse, repeatability, wear, return registration, and jam recovery. |
| **Direct-drive actuator with position feedback** | Potentially less gearing and tunable motion. | Holding power, heat, controller complexity, stable end positions, and failure-safe behavior. |

Reuse control methods/parts where qualified; mirror geometry remains
format-specific. Wind-motor candidates are not automatically suitable
mirror actuators.

### Focal-plane shutter

| Approach | Benefit | Main qualification work |
| --- | --- | --- |
| **Partner-designed/supplied medium-format shutter module** | Uses specialist shutter engineering if a supplier accepts the project. | Actual clear aperture, timing/flash synchronization, lifetime, vibration, interface, low-volume supply, and service rights. |
| **ABBE custom curtain/blade assembly with contracted specialist parts** | Control over geometry and supply if a suitable module cannot be sourced. | Substantial design/test effort: travel, slit uniformity, light tightness, durability, environmental and failure testing. |

No supplier commitment is established. A 35 mm camera shutter with a
36 × 24 mm opening does not cover the proposed 645 negative.
Adapter use must not introduce an unqualified shutter restriction.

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
| **Murata Type 1YN** | CYW43439-based 2.4 GHz Wi-Fi/Bluetooth module; SDIO Wi-Fi interface. | Restrained first comparison for profiles, metadata, and contact sheets. | Linux driver/firmware, antenna layout, throughput, sleep power, module SKU and lifecycle. |
| **Murata Type 2AE** | Dual-band Wi-Fi/Bluetooth module family. | Alternative where 5 GHz or stronger transfer performance has demonstrated value. | Exact bus/variant, software support, additional power/cost, antenna arrangement, and regional approval. |

Sources: [Murata Type 1YN datasheet](https://www.murata.com/products/productdata/8815814344734/TYPE1YN.pdf?1743996616000=),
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
| Cost | Complete assembly/program cost at ABBE volumes, including qualification and service. |
| Tests | What has actually been measured, on which revision, and what remains uncertain? |
| Reuse | Which formats can use it unchanged; which need carriers, optics, gearing, or recalibration? |
| Alternatives | Why the other shortlisted option was rejected; what would trigger reconsideration? |

**First system comparison:** build two qualified bench paths only after
sensor documentation clears the focus-data gate:

1. APS-C Sony route + explicitly budgeted interface conversion + processor
   and EVF selected for the verified modes.
2. Smaller-format direct-MIPI route + the same viewing/focus acceptance
   tests, to measure whether it meaningfully reduces cost and integration.

This is a comparative study, not permission to weaken the sensor
requirement. No complete end-to-end parts combination is qualified yet.


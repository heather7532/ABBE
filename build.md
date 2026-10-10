# ABBE Build Specification and Cost Plan

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL — PROPRIETARY CONCEPT DOCUMENT**

Revision r04 — October 10, 2026. Active cost target: **complete, battery-powered
ABBE 645 functional prototype**, built in an independent CNC workshop.
B2/B3 remains the preceding risk-reduction bench, not the final budget.

Owner-directed scope expansion: restore enclosure, automatic transport,
rear display, grip battery/charging, wireless and full shutter performance
to the prototype ledger. Keep the simplified single-MCU/single-screen-
sensor architecture. No mass-production tooling, certification campaign,
outsourced yield framework or application-compute platform is reintroduced.

## 1. Fully functional 645 prototype — best-guess costs

**Plan on $2,877 in installed parts/accessories, or approximately $4,206
of prototype-build cash before tax, with owner implementation.**
This is the complete camera prototype estimate requested after the
B2/B3-only estimate—not a promise of a production-qualified camera.

The prototype runs from its removable grip battery, loads/advances/exposes
real 120 film, provides integrated EVF/focus assistance and rear controls/
screen, charges over USB-C, and demonstrates wireless metadata transfer.
All functions must pass the acceptance tests below before it is described
as fully functional.

P = observed public price; E = unverified engineering estimate;
Q = actual quote/design required. Unless marked otherwise, **all camera
figures are E**, in USD for one prototype, not volume-production prices.

### Complete prototype parts table

The **F ledger stands alone**: do not add the $1,010 B2/B3 parts total.
It already includes the viewing/MCU/EVF/mirror parts once, plus the
complete-body hardware. A set's cost covers the entire stated set.
Named parts remain candidates pending pin/interface/power qualification.

#### Viewing, electronics and exposure

| ID | Part / assembly cost basis | Qty | Best guess E | Planning range E |
| --- | --- | --- | ---: | ---: |
| F01 | Single STM32U5A9-class MCU | 1 | **$20** | $12–$35 |
| F02 | MCU clocks, passives and simple logic regulators | 1 set | **$25** | $15–$40 |
| F03 | Single IMX283/IMX299-class viewing CMOS | 1 | **$140** | $80–$240 |
| F04 | Sensor carrier/support components | 1 set | **$22** | $12–$40 |
| F05 | Standard CSI-2-to-parallel bridge | 1 | **$20** | $10–$40 |
| F06 | Small static framebuffer memory, 4–8 MB study | 1 | **$20** | $10–$35 |
| F07 | Small SPI NOR plus state-journal memory/support | 1 set | **$15** | $8–$30 |
| F08 | ECX339A-class Micro-OLED panel | 1 | **$140** | $80–$240 |
| F09 | Standard EVF display bridge | 1 | **$25** | $12–$50 |
| F10 | EVF rails, sequencing and connectors | 1 set | **$20** | $12–$35 |
| F11 | Eyepiece, manual diopter and capsule-specific materials | 1 set | **$80** | $40–$150 |
| F12 | Matte focusing screen/holder-specific parts | 1 | **$40** | $20–$70 |
| F13 | Fixed reduction relay lens/elements | 1 | **$75** | $40–$140 |
| F14 | Primary reflex mirror and mount-specific parts | 1 | **$60** | $35–$100 |
| F15 | Mirror actuator, stops, damping and position sensing | 1 set | **$60** | $35–$100 |
| F16 | Full-645 shutter mechanism; serviced donor first investigation | 1 | **$450** | $250–$900 |
| F17 | Shutter actuation, drivers and timing feedback not included in F16 | 1 set | **$60** | $30–$120 |
| F18 | Gate, pressure plate, rails and film-contact treatments | 1 set | **$80** | $45–$140 |
| F19 | Isolated flash-sync hardware / shoe or sync connector | 1 set | **$20** | $10–$35 |

#### Automatic film transport and finished body

| ID | Part / assembly cost basis | Qty | Best guess E | Planning range E |
| --- | --- | --- | ---: | ---: |
| F20 | Precision wind motor and gearbox; Maxon/Faulhaber class | 1 | **$250** | $160–$400 |
| F21 | Wind driver, current sensing and protection | 1 set | **$20** | $12–$35 |
| F22 | Travel-roller encoder, magnet and support | 1 set | **$25** | $15–$45 |
| F23 | Rollers, spool seats, gearing/coupling and tension hardware | 1 set | **$85** | $45–$150 |
| F24 | Door/load/roll-end sensors and supporting switches | 1 set | **$20** | $10–$35 |
| F25 | Raw 6061-T6 for primary chassis, integral grip and carriers | 1 stock batch | **$150** | $90–$250 |
| F26 | Film-back, cover, grip-skin and RF-window materials | 1 set | **$60** | $30–$110 |
| F27 | Hinges/latches, gaskets, light traps and strap hardware | 1 set | **$50** | $25–$90 |
| F28 | Wear-resistant mount ring, lock and native contacts | 1 set | **$80** | $45–$140 |
| F29 | One passive legacy-lens adapter / adapter materials | 1 | **$75** | $40–$150 |
| F30 | Common bearings, shafts, springs, inserts and fasteners | 1 set | **$65** | $35–$110 |
| F31 | Prototype surface finishing, blackening and markings | 1 lot | **$60** | $25–$120 |

#### Rear screen, controls, battery, charging and wireless

| ID | Part / assembly cost basis | Qty | Best guess E | Planning range E |
| --- | --- | --- | ---: | ---: |
| F32 | Rear LCD with SPI display controller; Newhaven EVE-class | 1 | **$110** | $70–$170 |
| F33 | Rear cover lens, mount, backlight/power and flex support | 1 set | **$30** | $15–$55 |
| F34 | Two-stage release, mode dial, two command wheels and buttons | 1 set | **$65** | $35–$110 |
| F35 | Protected removable 2S pack with cells, BMS and temperature sensing | 1 | **$65** | $40–$110 |
| F36 | Grip contacts, keying, latch/eject and battery door hardware | 1 set | **$30** | $15–$55 |
| F37 | USB-C PD controller plus charger/power-path ICs | 1 pair | **$20** | $12–$35 |
| F38 | USB-C connector, passives, protection and thermal sensing | 1 set | **$20** | $12–$35 |
| F39 | Separated camera rails, motor power and fault supervision | 1 set | **$30** | $18–$55 |
| F40 | MCU-hosted Wi-Fi/BLE radio module; CC3301MOD candidate | 1 | **$25** | $15–$45 |
| F41 | Antenna/feed/connector and RF support | 1 set | **$10** | $5–$20 |
| F42 | Bare 2–4-layer camera/control/power prototype PCBs | 1 first order | **$80** | $45–$150 |
| F43 | Remaining camera harnesses, FFCs, strain relief and ESD | 1 set | **$50** | $25–$90 |
| F44 | USB-C PD wall supply and cable | 1 set | **$30** | $20–$50 |
| **F01–F44** | **Complete prototype parts/accessory subtotal** | **One camera** | **$2,877** | **$1,615–$5,155** |

### Where the parts money goes

| Assembly group | Best guess E |
| --- | ---: |
| Compute | $80 |
| Viewing | $562 |
| Exposure | $730 |
| Transport | $400 |
| Body | $540 |
| Display/controls | $205 |
| Power | $165 |
| Connectivity | $35 |
| Integration | $130 |
| Accessories | $30 |
| **Total** | **$2,877** |

**Largest individual estimates:** shutter mechanism $450; wind motor/
gearbox $250; aluminum stock $150; sensor $140; Micro-OLED $140.
These are not supplier quotes. Actual shutter sourcing, sensor/panel
access, optical performance and high-speed PCB feasibility can move the
total substantially; the planning range is not a cap.

### Camera cash versus workshop investment

| Cash category | Lean E | Best guess | Higher E |
| --- | ---: | ---: | ---: |
| Complete parts/accessories, F01–F44 | $1,615 | **$2,877** | $5,155 |
| Replacement-component reserve, 25%, rounded | $404 | $719 | $1,289 |
| Extra prototype PCB fabrication orders | $100 | $200 | $400 |
| Extra CNC/print trial material, not installed parts | $75 | $150 | $300 |
| Film, processing and exposure/focus test consumables | $60 | $120 | $250 |
| Component/accessory shipping | $80 | $140 | $250 |
| **Complete prototype cash, owner implementation, before tax** | **$2,334** | **$4,206** | **$7,644** |
| One-time workshop equipment | $7,869 | $8,619 | $9,729 |
| Workshop delivery/setup allowance | $250 | $400 | $700 |
| First-year Fusion license, separately recurring | $680 | $680 | $680 |
| **Workshop initialization plus first-year CAD** | **$8,799** | **$9,699** | **$11,109** |
| **Complete prototype + new workshop, before tax** | **$11,133** | **$13,905** | **$18,753** |

The reserve covers replacement camera components; extra fabrication rows
cover bare PCB respins and noninstalled trial stock, not a second charge
for those components. These are visible planning choices, not production
yield or outsourced manufacturing calculations. Higher-cost interface
redesigns and custom shutter/optical development are not guaranteed covered.

**Lens assumption:** an existing compatible legacy taking lens is supplied
by the owner. F29 now includes one adapter; a purchased lens must be
added at its actual price. This is a body/accessory prototype budget,
not a native-lens development program.

**Ownership versus purchased labor:** the parts/cash totals assume the
owner performs CAD/CAM, fabrication, assembly and firmware with agent
assistance. That is zero external labor cash, not zero work or a guarantee
that an agent can replace optical/mechanical/electrical specialists.
Optional paid help is explicitly priced in the next section.

### Paid engineering — separate, optional outlay

All hours/rates here are E budget assumptions, not market quotations.
They buy bounded reviews/troubleshooting, **not outsourced delivery of the
entire camera**.

| Assistance package | Best-guess effort | Assumed rate E | Best-guess cash E |
| --- | ---: | ---: | ---: |
| Optical/screen/film-plane design review and calibration advice | 20 hours | $125/hour | $2,500 |
| PCB, rails, battery/charger and interface review | 20 hours | $125/hour | $2,500 |
| Mirror/shutter/transport mechanical and timing review | 20 hours | $125/hour | $2,500 |
| Firmware concurrency, fault handling and integration review | 20 hours | $125/hour | $2,500 |
| **Optional targeted paid engineering** | **80 hours** | | **$10,000** |

Owner-led prototype: **$4,206** cash before tax, excluding workshop.
With the complete optional review package: **$14,206**, excluding workshop,
or **$23,905** including a new workshop and first-year CAD. Buy only help
actually needed. Full outsourced CAD/firmware/assembly is **Q**, not
silently included in these 80 review hours. Commercial firmware/license
fees, if a supplier requires them, need a separate actual quote.

### Complete assembly specifications and acceptance

| Assembly / ledger | Prototype specification | Definition of functional |
| --- | --- | --- |
| Enclosure / mount, F25–F31 | CNC 6061-T6 primary structure with integral grip/tripod load path; full light-tight film back, hinges/latches, grip skin, RF-transparent panel and wear-resistant mount/lock. One passive adapter. | Assembly is handheld and self-contained; lens/mirror/shutter/gate datums remain repeatable; mount and strap/tripod loads tested; light leaks checked on real film. No weatherproof or drop rating claimed yet. |
| Automatic 120 transport, F20–F24 | One geared precision brushed motor, DRV8876-class driver, travel-roller magnetic encoder and current/load monitoring; supply/take-up seats, tension hardware, door/roll-end sensing. | Guided load/start, calibrated 645 frame spacing/count, one advance per exposure, end-of-roll wind; no rewind. Test start/middle/end roll, slip, jam and power interruption. Spool rotation alone is insufficient. |
| Rear display / controls, F32–F34 | Integrated 3.5-inch SPI-controller display for menus, roll/frame/battery status and modest review; two-stage release, physical M/Av/Tv/P selection, two wheels, AE/AF/DOF/assist controls and at least two assignable focus-assist rear buttons. | Readable status and settings while EVF operates; bounded SPI updates do not affect capture timing. Manual-lens assistance is automatic-region/peaking, not joystick placement. Touch is optional; no rear high-rate live-video requirement. |
| Grip battery, F35–F36 | Removable keyed protected 2S Li-ion pack, initially 18650-class with BMS/temperature sensing, retained contacts and nonstructural latch/door. | Camera shoots and winds unplugged; pack fits grip and supports measured actuator peaks; cutoff/temperature/battery removal safely preserve film state. No hot-swap promise or frozen runtime until measured. |
| Charging / power, F37–F39, F44 | TPS25751 + BQ25798 reference pairing or qualified STUSB4500 alternative; protected USB-C input, separate clean viewing/logic rails and actuator power; included PD wall supply/cable. | In-camera charging, safe current/temperature settings, source insertion/removal and operation/charging load sharing verified. A full custom compute PMIC is still excluded; necessary battery charger/protection ICs are not optional. |
| Wireless, F40–F41 | CC3301MOD-class Wi-Fi/BLE radio peripheral over documented MCU host interfaces; appropriate antenna, RF window and bounded RTOS driver/stack. | At least one actual metadata/profile export or transfer and BLE pairing/status function; capture works offline. Radio firmware is not a second camera-control/application processor. Validate memory, pins, antenna placement and coexistence with viewing. |
| Shutter / flash, F16–F19 | Full-645-aperture focal-plane mechanism; initial performance targets 30 s–1/1000 s plus Bulb and 1/60 s flash sync. Serviced donor medium-format mechanism first; new/custom module only with a real quote/design. | Clear aperture covers the negative; actual installed timing/uniformity, light tightness and flash coverage measured. A slow B3 proof shutter does not satisfy the full-camera target. Factory rating of a donor does not transfer automatically after integration. |
| Firmware / persistence, F01–F07 | Single real-time MCU; view/contrast/overlays, calibrated metering, camera state, transport, safety, screen UI, charging/status, update/recovery, timestamp and roll/frame records. Small static RAM and SPI persistence only. | Actual developed and tested functions, not just fitted ICs. M and stopped-down Av work with the chosen passive lens; Tv/P require a qualified aperture-controlled lens/adapter. Numeric DOF, motor autofocus and lens metadata are shown only when actual lens data/actuation support them. |

**Commercial shutter rating:** the performance targets above are included
in the engineering scope, but a new commercially supplied/rated 645
shutter has **not been sourced or quoted**. F16's $450 best guess is an
unverified serviced-donor procurement allowance, not a catalog price for
a new production shutter. Do not claim a supplier life/warranty rating
or an ABBE professional lifetime without evidence. If a newly supplied
rated mechanism is mandatory rather than a functional donor prototype,
replace F16 with that quotation; custom development may exceed the range.

The [Pentax 645NII factory specification](https://www.ricoh-imaging.co.jp/english/products/filmcamera/medium/645n2/spec.html)
is a historical example of 645-format 1/1000 s and 1/60 s sync, not proof
that its mechanism is compatible with ABBE or available for $450.

### Candidate routes for the added assemblies

| Class | First investigation | Alternative | Cost / integration caution |
| --- | --- | --- | --- |
| Wind motor | Maxon DCX 16 S with gearbox | FAULHABER 1524 SR with gearbox | F20 is the complete geared-drive allowance; winding/ratio/torque must follow real-roll tests. A bare motor price is not the geared-drive price. |
| Film-motion sensor | AS5047P-class sensor on travel roller | TMAG5170 plus calibrated angle computation | Sensor resolution does not fix roller slip or frame-position accuracy. |
| Rear display | Newhaven NHD-3.5-320240FT-CSXP-T, SPI FT812 module | Qualified bare SPI/8080 LCD with standard controller; higher-resolution DSI only after lane/multiplexing proof | F32 budgets $110 E for controller/display integration selection; observed module listing is $65.10 P. No Arduino shield is included. The SPI approach preserves the DSI port for the EVF. |
| Grip pack | Vendor-built protected 2S 18650-class pack | Protected 2S 18500-class pack if grip clearance requires shorter cells | F35 includes cells, protection/BMS and pack enclosure; do not add a second BMS row. No loose-cell user compartment or unqualified homemade pack. |
| Charger | TPS25751 + BQ25798 | STUSB4500 + BQ25798 after separate integration proof | Count charger support once; protect cells regardless of USB-C power state. |
| Wireless | TI CC3301MOD | Murata Type 1YN only after suitable RTOS/MCU driver proof | No Linux application-processor assumption; firmware download, stack RAM and bus contention require measurement. |
| Shutter | Serviced, documented 645 donor mechanism | Newly sourced compatible 645 module, or explicit custom-development quote | No 35 mm mechanism or lens-only shutter substituted. F16 is a source-dependent allowance, not a selected commercial part. |

Sources: [Newhaven SPI display](https://newhavendisplay.com/3-5-inch-ips-eve-resistive-tft-lcd-module/),
[Newhaven VGA DSI panel](https://newhavendisplay.com/3-5-inch-ips-tft-mipi-interface-without-touchscreen/),
[TI CC3301MOD](https://www.ti.com/product/CC3301MOD),
[TI MCU/RTOS radio driver](https://www.ti.com/tool/CC33XX-SOFTWARE),
[Maxon bare DCX16 listing](https://www.maxongroup.com/maxon/view/product/motor/dcmotor/DCX/DCX16/DCX16S01GBSL553),
[TI charging reference](https://www.ti.com/tool/USB-PD-CHG-EVM-01).
These source facts inform candidates; all assembly cost predictions remain E.

### Full-camera integration gates and remaining exclusions

- **Shared MCU resources:** allocate simultaneous camera DCMI, EVF DSI,
  rear SPI, radio SPI/SDIO/UART, memory, timers and ADCs on the actual
  package. Screen/menu/radio work may not compromise shutter/transport
  safety. No restored application processor or FPGA is allowed.
- **Rear screen:** the earlier Newhaven VGA candidate specifies four-lane
  DSI. Neither a two-lane MCU nor a passive switch proves it works.
  The SPI-controller route is a prototype proposal with lower resolution,
  not a frozen final rear-screen selection. Verify menus/labels, brightness
  and physical fit; reselect/recost if it fails.
- **CNC:** verify the full structural chassis, grip and all setups fit the
  Nomad's travel and workholding/tool-clearance limits. Raw stock prices
  do not prove that the full chassis is machinable in-house. Outsourced
  machining, if necessary, is Q and must be added rather than hidden.
- **Optical/EVF:** existing screen-grain, film-plane, raw/color-conversion,
  bridge/panel and memory/bandwidth gates still apply. Adding a complete
  enclosure does not qualify the viewing architecture.
- **Battery:** pack safety, charging and rail/fault protection are part of
  the complete prototype. Bench power is a bring-up tool, not the final
  operating source.
- **Still separate:** taking-lens purchase/native-lens development, powered
  aperture/AF adapters, gaze/subject tracking, factory lifetime/environmental
  qualifications and commercial launch/certification programs. Paid
  engineering is now a priced optional scenario, not folded into parts.

## 2. B2/B3 bench reference — not the full camera cost

The previous bench ledger is retained for staged risk reduction.
Its $1,010 parts / $1,222 cash estimate must **not** be presented as the
cost of the complete prototype or added wholesale to the F ledger.
If purchased bench parts are reusable, credit their actual reuse; spent
or incompatible boards/fixtures belong in trial expenditure.

### Bench budget at a glance

All amounts are USD. **P** = observed public price; **E** = unverified planning allowance; **Q** = quote/design required. Camera prices below are **E**, not supplier quotations or evidence that an end-to-end combination works.

| Cash category | Lean allowance | Best guess | Higher allowance |
| --- | ---: | ---: | ---: |
| Direct B2/B3 camera materials, B01–B23 | $540 | **$1,010** | $1,845 |
| Material experiment/replacement reserve, 15%, rounded | $81 | $152 | $277 |
| Component-order shipping allowance, E | $30 | $60 | $120 |
| **Provisional bench-build cash, before tax** | **$651** | **$1,222** | **$2,242** |
| One-time workshop equipment, W01–W11 | $7,869 | **$8,619** | $9,729 |
| Initial workshop delivery/setup allowance, E | $250 | $400 | $700 |
| Autodesk Fusion, first year, P; recurring, not equipment | $680 | $680 | $680 |
| **Workshop initialization plus first-year CAD, before tax** | **$8,799** | **$9,699** | **$11,109** |
| **Combined first cycle if starting with no workshop** | **$9,450** | **$10,921** | **$13,351** |

The specified Nomad 4 and assembled Prusa together account for **$6,699** of workshop equipment. If usable tools are already owned, their incremental cash cost is zero: subtract them individually, not from the camera BOM.

These are funding scenarios, **not a validated range or spending cap**. Sensor/panel access, compatible bridges, and the DIY shutter are unresolved. Replace their allowances with actual order prices before purchasing. Do not represent $1,010 as the cost of a finished ABBE 645.

### Prototype parts costs — best guess

**Best current estimate: $1,010 in parts for one B2/B3 bench prototype.**
Use **$1,222 before tax** as the first-build cash allowance after the
separate reserve and shipping below. Workshop tools and Fusion are not
included in either number.

This table makes the existing working estimates explicit; it does not
introduce fresh supplier quotes or change the architecture. Every price
is **E, an unverified best guess**, in USD at prototype quantities.
A set's price covers the whole set, not each fastener or component.
Named parts are investigation candidates, not a verified compatible BOM.

| ID | Part / material being estimated | Qty / cost basis | Best-guess cost E | Planning range E |
| --- | --- | --- | ---: | ---: |
| B01 | Single real-time MCU — STM32U5A9NJ-class | 1 | **$20** | $12–$35 |
| B02 | MCU clocks, passives and simple logic regulators | 1 set | **$20** | $12–$35 |
| B03 | One viewing CMOS — Sony IMX283 / IMX299-class | 1 | **$140** | $80–$240 |
| B04 | Viewing-sensor support/carrier components | 1 set | **$22** | $12–$40 |
| B05 | Standard camera bridge — TC358746AXBG candidate | 1 | **$20** | $10–$40 |
| B06 | Small static framebuffer RAM, if needed | 1 | **$10** | $0–$20 |
| B07 | High-density Micro-OLED — Sony ECX339A-class | 1 | **$140** | $80–$240 |
| B08 | Standard EVF bridge — SN65DSI83 candidate | 1 | **$25** | $12–$50 |
| B09 | EVF power rails, connectors and support | 1 set | **$18** | $10–$30 |
| B10 | Eyepiece, manual diopter and rigid EVF capsule | 1 set | **$50** | $25–$90 |
| B11 | Matte focusing screen | 1 | **$30** | $15–$60 |
| B12 | Fixed reduction relay lens/elements | 1 | **$50** | $25–$100 |
| B13 | Primary reflex mirror and mount | 1 | **$50** | $30–$90 |
| B14 | Mirror actuator, primary-mirror stops and position sensors | 1 set | **$40** | $20–$75 |
| B15 | Workshop-built 645 shutter mechanism materials | 1 set | **$90** | $45–$180 |
| B16 | Shutter actuator, driver and timing sensors | 1 set | **$25** | $12–$50 |
| B17 | Film-plane/gate reference and light traps | 1 set | **$40** | $20–$80 |
| B18 | Raw 6061-T6 aluminum for bench supports/carriers | 1 stock batch | **$45** | $25–$80 |
| B19 | Common bearings, shafts, springs and fasteners | 1 set | **$45** | $25–$75 |
| B20 | Bare 2–4-layer prototype PCBs | 1 small order | **$40** | $20–$80 |
| B21 | Buttons, connectors and harnesses; at least two focus-assist buttons | 1 set | **$35** | $20–$60 |
| B22 | Low-voltage input protection | 1 set | **$20** | $10–$35 |
| B23 | Temporary manual-lens focus-sweep actuator/fixture | 1 | **$35** | $20–$60 |
| **B01–B23** | **Prototype parts subtotal** | **One bench** | **$1,010** | **$540–$1,845** |

| First-build cash calculation | Best guess E |
| --- | ---: |
| Parts subtotal above | $1,010 |
| Experiment/replacement reserve — 15%, rounded | $152 |
| Component shipping | $60 |
| **Prototype cash allowance, before tax** | **$1,222** |

**What could move this estimate:** the $140 sensor, $140 Micro-OLED,
$50 fixed relay, $50 eyepiece/diopter/capsule and $90 DIY shutter
allowances have no supplier quotes or validated assembly designs.
They are the main procurement/design uncertainties, not guaranteed prices.
The range is not a spending cap; documentation restrictions, order
minimums, incompatible bridges or repeated PCB/optical trials can exceed it.

**Scope assumptions:** owner-supplied legacy lens; owner machining,
soldering and firmware work; protected workshop bench supply rather than
a camera battery. No finished camera enclosure, automatic film transport,
rear display, battery/charging, wireless, commercial shutter rating or
paid engineering is included. See [cost assumptions](#4-bench-materials-inclusions)
for row inclusions and [bench exclusions](#what-the-bench-subtotal-deliberately-excludes).
Those excluded camera assemblies are now costed in the complete F ledger
at the beginning of this document, not left out of the full prototype.

## 3. Common architecture and bench rules

### Scope reset

Build a functional optical/electromechanical bench first, in an independent workshop:

- One legacy taking lens, one primary reflex mirror, one matte focusing screen, one fixed reduction relay, and **one viewing CMOS sensor** above the screen.
- One real-time MCU running bare-metal code or a lightweight RTOS owns viewing, focus metrics, overlays, controls, mirror/shutter sequencing, and fault handling.
- One rigid integrated Micro-OLED EVF capsule with a manual optical diopter.
- A workshop-made 645-aperture shutter test mechanism and reference film plane; adjustable optical fixtures are allowed.
- Hand-assembled **2–4-layer prototype PCBs**, raw **6061-T6 aluminum**, ordinary mechanical hardware, and simple regulated/protected bench power.

Do not budget application processors, industrial compute modules, complex compute PMICs, gigabyte memory, DDR, a second control MCU, FPGA/custom high-speed translation, a separate autofocus sensor, or secondary/sub-mirror mechanics. The primary mirror still needs repeatable down and up positions, stops, and sensing; these are not a dual-mirror mechanism.

Mass-production tooling, injection/casting setup, certification campaigns, FCC/CE testing, outsourced manufacturing/yield models, and launch inventory are outside this phase. Their phase allowance is **not applicable**, not an assertion that selling a future camera has no legal or manufacturing obligations.

This is a scope/architecture reset, not a claim of measured dollar savings: the prior active documents did not contain a separately costed AF sensor/sub-mirror or mass injection-tooling line. Do not invent a removed expense to justify the new total.

### Unified optical and electronic path

`Taking lens → single primary mirror → matte focusing screen → fixed reduction relay → one CMOS sensor → standard camera bridge if needed → single MCU → standard display bridge if needed → Micro-OLED → diopter eyepiece`

For exposure: `taking lens → mirror raised → focal-plane shutter → reference film plane`.

The screen is the taking-lens image plane in the viewing path; the relay images that screen onto the sensor. Sensor size need not match the negative. Calibrate screen position and mirror geometry to the film plane, then relay magnification, field coverage, distortion, and tilt. A sensor focused sharply on screen grain alone does not prove scene-focus accuracy.

### Interface reality: candidates, not a qualified chain

| Element | Investigation choices | Required evidence before purchase |
| --- | --- | --- |
| Single MCU | **STM32U5A9NJ** graphics-capable first investigation; **STM32H563** lower-memory/control-oriented alternative. | H563 has parallel DCMI but no native MIPI DSI output or full graphics-display engine. U5A9 provides DCMI and DSI, but not a CSI-2 camera receiver. Confirm simultaneous pins, clocks, DMA, memory, package, and timer operation. |
| One viewing sensor | **Sony IMX283** or **IMX299**, using a documented reduced-resolution MIPI camera mode. | Price, low-quantity availability, mode documentation, optical fit, screen-grain rejection, exposure control, and usable rate. Do not depend on their high-resolution modes or phase-detect data. |
| Camera bridge if needed | **Toshiba TC358746AXBG** fixed-function CSI-2/parallel bridge candidate; alternatively a documented parallel-output sensor module. | Exact lane/rate, pixel packing, voltage, package routing and MCU DCMI compatibility. The bridge is not an ISP, scaler, or demosaicer. A module must not conceal an application processor or add a second viewing sensor. |
| Micro-OLED | **Sony ECX339A** class; alternatively a documented high-density native-DSI module with suitable eyepiece. | ECX339A is **LVDS, not MIPI DSI**. Obtain its full timing, pixel mapping, drive and power-sequencing requirements. An unidentified native-DSI module is a Q item, not a selected SKU. |
| Display bridge if needed | **TI SN65DSI83** standard DSI-to-LVDS candidate; alternatively a panel-vendor documented controller. | Generic LVDS does not prove compatibility with Sony's panel mapping/timing. No custom Sub-LVDS translator or FPGA fallback is authorized. If no standard chain qualifies, change panel/MCU selection within the single-MCU rule. |

Sources: [ST H563 family](https://www.st.com/en/microcontrollers-microprocessors/stm32h563-573.html), [ST camera-interface comparison](https://www.st.com/resource/en/application_note/an5020-introduction-to-digital-camera-interface-dcmi-for-stm32-mcus-stmicroelectronics.pdf), [ST U5A9NJ](https://www.st.com/en/microcontrollers-microprocessors/stm32u5a9nj.html), [Sony camera sensors](https://www.sony-semicon.com/en/products/is/camera/index.html), [Sony OLEDs](https://www.sony-semicon.com/en/products/microdisplay/oled.html), [Toshiba camera bridge](https://toshiba.semicon-storage.com/eu/semiconductor/product/interface-bridge-ics-for-mobile-peripheral-devices/camera-interface-bridge-ics/detail.TC358746AXBG.html), [TI display bridge](https://www.ti.com/product/SN65DSI83).

**MIPI CSI-2 camera input and MIPI DSI display output are different interfaces.** The presence of either is not proof of the other. A standard bridge still needs a PCB, configuration, and validated signal integrity.

### Bounded compute and PCB design

- Start with a documented reduced-resolution luma stream, contrast metrics, peaking, automatic region selection, and minimal overlays. No operating-system image stack or subject-recognition model is assumed.
- At 640 × 480, an 8-bit luma frame is 307,200 bytes; RGB565 is 614,400 bytes. Budget DMA buffers, firmware, stack, graphics, and control tasks separately.
- A native 1600 × 1200 RGB565 framebuffer is 3,840,000 bytes; double buffering is 7,680,000 bytes. U5A9's 2.5 MB SRAM cannot hold even one such full buffer. If needed, qualify **4–8 MB static SRAM/PSRAM**, not DDR. B06 is conditional; it may be omitted only with a demonstrated buffer/scanout alternative.
- U5A9's specified two-lane DSI link is 500 Mbit/s per lane. UXGA RGB565 at 30 Hz already uses 921.6 Mbit/s of active pixels before overhead; full-native 60 Hz does not fit that link. Prove an accepted resolution/refresh/format rather than promising it.
- Specify who performs Bayer conversion, gamma/color correction, scaling, and overlay composition. Neither listed bridge supplies a free image-processing pipeline.
- Two layers are suitable only where routing/return paths permit; budget **four layers for high-speed camera/display boards**. Confirm fine-pitch package escape, impedance, rails, and lane mapping before accepting the PCB allowance. If the required package cannot be routed in four layers, reselect or record an explicit exception and recost—do not silently assume success.
- Hardware timers, interlocks, watchdogs, current limits, and bounded interrupt/DMA load protect shutter/mirror sequencing from video work. A stalled view must not authorize exposure or prevent actuator shutdown.

## 4. Bench materials inclusions

The single itemized cost table is [Prototype parts costs — best guess](#prototype-parts-costs--best-guess) above. B01–B23 are counted once; alternatives are not added together. The notes below define what each estimate includes. Costs are materials only, not labor or development-board prices.

### Viewing, compute and EVF


B03 is the bare sensor allowance, not a quoted camera module; B04 covers its support parts, and B05 covers the optional fixed-function interface IC. A purchased sensor module replaces those included rows rather than adding to them. B07 is the bare panel; B08/B09 cover its bridge and support. A documented controller/display module similarly replaces included rows. B02 excludes panel-specific power in B09; necessary simple analog rails and sequencing remain.

B10 includes purchased eyepiece elements, manual adjustment hardware, and capsule-specific printed consumables. B12 is a simple fixed relay built from available elements or a small reduction lens—not a paid custom optical development program. Neither optical allowance establishes adequate full-field performance.

### Reflex, shutter and bench mechanics


B13–B16 buy mirror material, actuators/drivers/sensors, and shutter-specific curtains/blades/rollers. B18 is raw stock for shared fixtures, carriers, and supports; B19 is common hardware not already included in an assembly row. B20 covers one small fabrication order of bare prototype boards, including spare blanks—not turnkey PCBA, outsourced assembly, or an extra complete camera.

**Shutter limitation:** B15 is a workshop-built full-645-aperture proof mechanism, initially at conservative speeds. It is not a quote for a commercial rated shutter or evidence of high-speed slit uniformity, flash sync, or lifetime. A 35 mm shutter does not cover 645. Required B3 timing and light-tight performance must be demonstrated before calling the stage functional.

**Existing lens assumption:** the owner supplies a compatible legacy lens at no incremental cost. Its bench mounting hardware is covered by the fixtures/stock rows. If a lens or adapter must be bought, add that actual quote separately; it is not silently free.

B23 is a temporary focus-sweep fixture/actuator for a manual lens. It allows contrast-loop experiments without claiming the body can autofocus every passive adapter. Omit and subtract it if the first test uses only manual lens adjustment.

## 5. Bench milestones and acceptance gates

| Stage | Demonstration | Evidence to retain |
| --- | --- | --- |
| B2a — interface bring-up | One sensor → one MCU → one EVF; test patterns, camera acquisition and overlays. | Exact SKUs, pin map, mode tables, supply sequence, PCB revision, measured bandwidth, RAM and CPU load. Do this before machining the complete optical fixture. |
| B2b — screen-reading view | Single mirror/screen/relay gives correctly bounded 645 framing. | Field coverage, corners, relay distortion, screen illumination, actual latency, low-light image, manual diopter and eye relief. |
| B2c — focus assistance | Scene-edge peaking and automatic active-region selection; controlled lens sweep tests contrast-loop behavior. | Film-plane agreement, screen-grain rejection, false positives, confidence/unavailable indications, and repeated best-focus measurements. Two assignable physical buttons invoke assistance; no joystick placement required. |
| B3a — mirror/shutter sequence | Mirror clears exposure path; shutter opens/closes at defined conservative times; view returns safely. | Position and timing traces, clear aperture, collision-free motion, repeatable mirror/screen alignment, light-leak tests. |
| B3b — integrated bench | Viewing tasks cannot corrupt shutter timing or safety; film-plane target or manually loaded film demonstrates exposure. | Worst-case DMA/interrupt loading, jam/current-limit/reset tests, timing variation, protected film state, and restart behavior. |

Contrast/peaking is the new baseline, replacing the previous dense phase-data prerequisite. It does **not** establish signed focus direction, calibrated subject distance, subject-eye AF, or numerical DOF from an arbitrary manual lens. Focus-distance/DOF claims require lens/aperture data and calibration. An autofocus loop additionally requires controllable lens motion. Gaze guidance, subject recognition and advanced DOF remain outside B2/B3.

Screen texture is a critical risk: the relay always sees a physical matte surface. Verify that the focus metric responds to the scene image rather than the surface grain, across light levels and apertures. Reject an attractive display that cannot predict focus on film.

No B2/B3 hardware or firmware has yet been validated by this document.

## 6. Cash and procurement rules

### What the bench subtotal deliberately excludes

- Finished camera enclosure and integral grip/battery bay; cosmetic panels, weather sealing, finish/anodizing.
- Automatic 120 wind motor, roller encoder, tension control, final pressure plate/back, transport qualification.
- Integrated rear screen, full command-wheel/control set, removable battery/charger/USB-C PD, wireless and radio window.
- Native lenses, powered legacy adapters, contact-sheet storage/export, film-edge marking and advanced recognition.
- Paid design/firmware/CAD labor, vendor tuning/royalties, outsourced assembly, production calibration/service programs.
- Production tooling, certification, production yield/volume economics and launch stock.

The complete-camera enclosure, transport, rear display, grip battery/charging and wireless are now explicitly priced in F01–F44. They remain excluded only from the bench subtotal. Native lenses, advanced recognition and production launch programs stay separate. The B and F ledgers are alternative installed-build scopes, not additive totals.

### First-order checks

Record for each selected item: exact SKU/revision, seller/date, actual order quantity and minimum, unit and order price, shipping/tax, inclusions, and tested interface mode. Confirm sensor and display access before ordering high-risk bare components.

- Use delivered order cash, not amortized 100/300-unit pricing, for this prototype.
- Count an included bridge/regulator/carrier once. A change from bare parts to modules requires a revised ledger.
- The 15% reserve is a visible allowance for small experiments/replacement components, **not a manufacturing yield formula**. It may not fund a substantial PCB respin or replacement display.
- Eval kits/vendor breakout boards are not assumed necessary or included in B01–B23. If required, list their actual cash cost separately before committing; do not substitute their price for the bare MCU.
- Owner time is excluded cash, not zero effort. There is no claim of a commercial margin or $2,000 retail viability from this bench estimate.
- Shipping allowances are E, sales tax/duties are not calculated, and no unquoted row is a purchase authorization. Procurement gaps can exceed the higher allowance.

### Agile workshop loop

Requirements/test → simple CAD fixture → printed fit check → CAM simulation → CNC 6061 part → inspect → assemble → instrument → update one datum/interface at a time.

Keep released drawing/model revisions, datum/tolerance notes, fixture setups, measurements, and firmware/PCB revisions together. Preserve safety and calibration; skip production bureaucracy that provides no bench evidence. Archive failing tests rather than hiding them.

## 7. Workshop initialization and prototype tooling

Equipment is reusable capital, not camera material. Do not amortize these purchases into either the B or F prototype BOM. Buy only missing tools.

### Equipment ledger

P rows are manufacturer listings observed for this revision; E rows are budget allowances, not quotes for a particular model.

| ID | Workshop asset | Lean | Working | Higher |
| --- | --- | ---: | ---: | ---: |
| W01 | Carbide 3D Nomad 4 | $5,400 | $5,400 | $5,400 |
| W02 | Prusa CORE One / CORE One+ assembled | $1,299 | $1,299 | $1,299 |
| W03 | CF-compatible nozzle/sheet and filament drying | $150 | $250 | $400 |
| W04 | Basic carbide cutters and spare collets | $120 | $200 | $300 |
| W05 | Workholding, fixture plate and sacrificial surfaces | $150 | $250 | $400 |
| W06 | Multimeter | $40 | $70 | $120 |
| W07 | Oscilloscope | $250 | $350 | $500 |
| W08 | Current-limited bench power supply | $60 | $100 | $160 |
| W09 | Soldering, ESD, probes and MCU debugger | $150 | $250 | $400 |
| W10 | Calipers, indicators and basic optical alignment fixtures | $150 | $250 | $400 |
| W11 | Bench safety, chip containment and extraction accessories | $100 | $200 | $350 |
| **Total W01–W11** | **One-time equipment** | **$7,869** | **$8,619** | **$9,729** |

### CNC: Nomad 4

- **Anchor price: $5,400 P.** [Carbide 3D Nomad 4 listing](https://shop.carbide3d.com/products/nomad-4).
- Listed travel is 10 × 8 × 3.5 inches. Verify stock, vise/fixture, tool and clearance fit in the usable setup; travel is not guaranteed full-body machining capacity.
- Start with simple carriers and mirror/shutter fixtures in 6061-T6, generous tool radii, planar datums and accessible fasteners. Avoid elaborate packing and deep inaccessible pockets.
- W04: small set of aluminum-capable carbide flat end mills (roughing/finishing sizes), spot drill/drills, chamfer tool, and spare collets. Choose geometry from actual setup and machine capability.
- W05: vise/fixture plate or modular clamps, soft jaws, sacrificial surfaces, locating pins and fastening. No expensive production pallet system is assumed.
- Prove dimensional repeatability and surface finish on test coupons before cutting optical datums. Do not generate safe-to-run programs from concept dimensions.

### Printing: enclosed Prusa CORE One

- **Anchor price: $1,299 P for an assembled machine.** Current vendor listing is [CORE One+](https://www.prusa3d.com/p/core-one-plus/); use this price for the requested CORE One-class budget, not the cheaper kit.
- Print optical carriers, covers, fit gauges and ergonomic mock-ups; dimensional/thermal stability and light tightness must be measured.
- Chopped-carbon-filled filament is not continuous-fiber reinforcement. Use an appropriate abrasion-resistant nozzle, drying and print surface; W03 is the setup allowance.
- Filament consumed in camera parts belongs to their material rows, not a second workshop stock charge. Do not assume a printed part replaces a precision 6061 datum without evidence.

### Electronics and inspection

W06–W09 provide a DMM, entry bench scope, current-limited supply, solder/ESD equipment, probes and an MCU debugger. These are foundational bring-up tools, not a radio/compliance laboratory. A modest scope is useful for actuator timing/rails but **does not certify MIPI signal integrity**; borrow/rent better instrumentation or use a qualified documented reference layout if needed, and record that cost.

W10 covers basic dimensional and optical alignment tools. Use targets and repeatable reference-plane fixtures, not display sharpness by eye alone. W11 covers missing bench safety/containment accessories; check machine-supplied items first to avoid buying duplicates.

### Fusion license and CAM

- [Autodesk subscription FAQ](https://www.autodesk.com/solutions/autodesk-fusion-subscription-faq) lists **$680/year P** for Fusion; paid commercial eligibility is the default budget. Do not presume a free personal/startup entitlement.
- First-year license appears separately from one-time equipment. Later renewals, replacement cutters and consumables are ongoing workshop expenses.
- Confirm machine-specific postprocessor/controller compatibility, tool definitions, work offsets, fixture clearance and simulation. First machining runs remain supervised.
- Proprietary CAD/cloud uploads require owner authorization. This specification does not connect or execute CNC/CAD software.

### Final workshop cash distinction

Working case: **$8,619 equipment + $400 initial delivery/setup + $680 first-year CAD = $9,699**, before tax. Separately, the **complete camera prototype** is **$2,877 parts/accessories or $4,206 with prototype expendables, reserve and shipping**. Combined **$13,905** assumes a new workshop and owner implementation. The earlier **$1,222 bench** is a different, incomplete scope; do not add it wholesale. Optional paid engineering is separately modeled at **$10,000**.


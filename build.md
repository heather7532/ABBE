# ABBE Build Specification and Cost Plan

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL — PROPRIETARY CONCEPT DOCUMENT**

Revision r09 — October 10, 2026. Active cost target: **complete, battery-powered
ABBE 645 functional prototype**, with staged workshop investment.
B2/B3 remains the preceding risk-reduction bench, not the final budget.

Owner-directed scope expansion: restore enclosure, automatic transport,
rear display, grip battery/charging, wireless and full shutter performance
to the prototype ledger. Keep the simplified single-MCU/single-screen-
sensor architecture. No mass-production tooling, certification campaign,
outsourced yield framework or application-compute platform is reintroduced.

**Owner-directed investment staging — October 10, 2026:** solve electronics,
viewing, exposure-preview and packaging risks with printed fixtures/body
mock-ups and only necessary bench tools first. Defer CNC ownership; obtain
quotes for selected precision parts from a machine shop when measurements
require them. This supersedes any implication that buying the full CNC
workshop is a prerequisite for starting bench development. The complete
camera scope and CNC 6061-T6 structural baseline remain in force. The
existing owner-machining totals below are a reference scenario; outsourced
fabrication is Q until quoted and is not silently absorbed in raw stock.

**Owner-directed mechanisms — October 10, 2026:** develop a custom shutter
under [shutter.md](shutter.md) and primary mirror under [mirror.md](mirror.md).
Owner refinement selects independent direct VCA shutter drive and prefers
VCA primary-mirror drive for vibration control, superseding exposure
springs, release sears and separate cocking/return motors. Retain a complete
2 fps short-exposure cycle and ground-up development instead of donor purchasing.
F15–F17 are now Q: the earlier mirror $60, donor $450 and supplemental
shutter-actuation $60 estimates do not price these new complete assemblies.

Owner refinement October 11, 2026: the 645 shutter endpoint is now
1/4000 s, with 1/125 s normal sync, matching the Contax 645 benchmark.
The former 1/2000 s and 1/30–1/60 sync remain development checkpoints,
not accepted lower product objectives. The revised 6 ms traverse hypothesis
requires fresh actuator/energy sizing; no unchanged package or cost is
assumed, and F16/F17 remain Q. Qualify blade
thickness for opacity/service life and timing rather than minimum depth.
Include measured low-power closing/retention and lens-removal protection
under [shutter.md](shutter.md); 3% battery reserve is provisional. F16/F17
retain Q. Any incremental mount-release interlock (F28), pack gauging
(F35) or power-fail/hold-up hardware (F39) is also Q pending implementation;
the existing row allowances do not establish its cost or qualification.
Any independent legacy-lens release protection in the adapter (F29) also
requires design and incremental Q; a generic passive adapter cannot be
assumed to satisfy the complete removal interlock.

F17 now includes two VCAs, current drivers, feedback and an isolated
closing-energy store/hardware override; F15 includes the preferred mirror
VCA/current/angle-feedback study. No released footprint or price exists.
The shutter is a plausible major custom-engineering expense, but no
installed-cost ranking is established while F15–F17 are Q. EVF prices/
interface compatibility and real-film transport still need qualification.
The viewing path is screen/relay/CMOS/OLED, not a pentaprism.
F17 owns shutter-specific emergency storage/override; F39 owns common
rail/fault supervision. Do not count a shared implementation twice.

Owner-corrected shutter endurance target is 100,000–150,000 cycles under
[shutter.md](shutter.md#endurance-target-and-qualification).
No professional life guarantee or paid endurance campaign is priced here.

## 1. Fully functional 645 prototype — partial costs and open mechanisms

**The currently estimated portion is $2,307 in installed parts/accessories,
or $3,494 in associated build cash before tax, excluding F15–F17.**
Add the custom mirror/shutter assemblies, their replacement reserve and
additional mechanism-development trials at actual itemized/quoted costs.
The complete-camera total is Q, not $2,307 or $3,494. This retains the
complete scope while retiring the superseded $2,877/$4,206 donor-based
reference. It is not a production-qualified camera estimate.

The prototype runs from its removable grip battery, loads/advances/exposes
real 120 film, provides integrated EVF/focus assistance and rear controls/
screen, charges over USB-C, and demonstrates wireless metadata transfer.
All functions must pass the acceptance tests below before it is described
as fully functional.

P = observed public price; E = unverified engineering estimate;
Q = actual quote/design required. Unless marked otherwise, **all camera
figures are E**, in USD for one prototype, not volume-production prices.

### Complete prototype parts table

The **F ledger stands alone**: do not add the B2/B3 bench subtotal.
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
| F15 | Preferred mirror VCA, current driver, angle feedback, optional transmission, braking/clamps, stops and retention; mirror.md | 1 set | **Q** | Q |
| F16 | Custom full-645 shutter frame, guided blade packs/linkages, bearings, terminal stops/catches and seals; shutter.md | 1 | **Q** | Q |
| F17 | Two shutter VCAs, current drivers, timing/position feedback, isolated emergency closing-energy store/override and harness not included in F16 | 1 set | **Q** | Q |
| F18 | Gate, pressure plate, rails and film-contact treatments | 1 set | **$80** | $45–$140 |
| F19 | Baseline isolated flash-sync hardware / shoe or sync connector; optional leaf-mode additions require recost | 1 set | **$20** | $10–$35 |

#### Automatic film transport and finished body

| ID | Part / assembly cost basis | Qty | Best guess E | Planning range E |
| --- | --- | --- | ---: | ---: |
| F20 | Precision wind motor and gearbox; Maxon/Faulhaber class | 1 | **$250** | $160–$400 |
| F21 | Wind driver, current sensing and protection | 1 set | **$20** | $12–$35 |
| F22 | Travel-roller encoder, magnet and support | 1 set | **$25** | $15–$45 |
| F23 | Rollers, standard 120 spool seats, one supplied empty take-up spool, gearing/coupling and tension hardware | 1 set | **$85** | $45–$150 |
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
| **F01–F44 excluding F15–F17** | **Estimated portion; incomplete camera cost** | **One camera** | **$2,307** | **$1,300–$4,035** |
| **F15–F17** | **Custom mirror/shutter installed assemblies** | **One set** | **Q** | **Q** |
| **F01–F44** | **Complete prototype total** | **One camera** | **$2,307 + F15–F17 Q** | **Incomplete** |

### Where the parts money goes

| Assembly group | Best guess E |
| --- | ---: |
| Compute | $80 |
| Viewing | $562 |
| Exposure, excluding custom mechanisms F15–F17 | $160 |
| Transport | $400 |
| Body | $540 |
| Display/controls | $205 |
| Power | $165 |
| Connectivity | $35 |
| Integration | $130 |
| Accessories | $30 |
| **Estimated portion excluding F15–F17** | **$2,307** |
| **Custom mirror/shutter F15–F17** | **Q** |

**Largest remaining estimates:** wind motor/gearbox $250; aluminum stock
$150; sensor $140; Micro-OLED $140. Custom mirror/shutter costs are open,
not zero. Sensor/panel access, optical performance, mechanism fabrication
and high-speed PCB feasibility can move costs substantially; the partial
planning range is not a cap.

### Camera cash versus workshop investment — full owner-machining reference

| Cash category | Lean E | Best guess | Higher E |
| --- | ---: | ---: | ---: |
| Estimated parts/accessories excluding F15–F17 | $1,300 | **$2,307** | $4,035 |
| Replacement reserve on the estimated portion, 25%, rounded | $325 | $577 | $1,009 |
| Extra prototype PCB fabrication orders | $100 | $200 | $400 |
| Extra CNC/print trial material, not installed parts | $75 | $150 | $300 |
| Film, processing and exposure/focus test consumables | $60 | $120 | $250 |
| Component/accessory shipping | $80 | $140 | $250 |
| **Cash base excluding F15–F17 and additional mechanism development** | **$1,940** | **$3,494** | **$6,244** |
| Custom mechanisms, their 25% reserve and additional development trials | Q | Q | Q |
| **Complete prototype cash, owner implementation, before tax** | **Q** | **$3,494 + open costs above** | **Q** |
| One-time workshop equipment | $7,869 | $8,619 | $9,729 |
| Workshop delivery/setup allowance | $250 | $400 | $700 |
| First-year Fusion license, separately recurring | $680 | $680 | $680 |
| **Workshop initialization plus first-year CAD** | **$8,799** | **$9,699** | **$11,109** |
| **Cash base + new workshop, excluding open mechanisms/development** | **$10,739** | **$13,193** | **$17,353** |
| **Complete prototype + new workshop, before tax** | **Q** | **$13,193 + open costs above** | **Q** |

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
The current staged route can purchase precision machining before the CNC
is owned; that route needs a separate actual fabrication quote. Optional
paid engineering is explicitly priced in the next section and does not
include machine-shop fabrication.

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

Owner-machining reference: **$3,494 cash base plus Q for custom mechanisms,
their reserve and additional development**, before tax and excluding workshop.
With the complete optional review package: **$13,494 plus open costs**,
excluding workshop, or **$23,193 plus open costs** including a new
workshop and first-year CAD. Buy only help
actually needed. Full outsourced CAD/firmware/assembly is **Q**, not
silently included in these 80 review hours. Commercial firmware/license
fees, if a supplier requires them, need a separate actual quote.

### Complete assembly specifications and acceptance

Latest owner refinement selects portrait 645, 41.5 mm wide × 56 mm high,
with left-to-right feed, superseding landscape. The 15–16-frame burst
below is the qualification target at 41.5 mm plus spacing per advance;
actual start/path/end allowance and count remain unqualified. The 26 × 69.56 mm roll-cavity,
33 mm grip and 23 mm clearance measurements are owner comparison inputs,
not quoted/qualified parts. End-hardware and protected-pack fit still
require itemized assembly work within the existing ledger rows.

| Assembly / ledger | Prototype specification | Definition of functional |
| --- | --- | --- |
| Enclosure / mount, F25–F31 | CNC 6061-T6 primary structure with integral grip/tripod load path; integrated light-tight film compartment and loading door, hinges/latches, grip skin, RF-transparent panel and wear-resistant interchangeable-lens mount/lock. No detachable film-back module. GA645i is the visual shape reference, not a proved reflex-camera envelope. One passive adapter. | Assembly is handheld and self-contained; lens/mirror/shutter/gate datums remain repeatable; mount and strap/tripod loads tested; light leaks checked on real film. No weatherproof or drop rating claimed yet. |
| Automatic 120 transport, F20–F24 | One geared precision brushed motor, first placement study below the right take-up spool; DRV8876-class driver, travel-roller magnetic encoder and current/load monitoring; standard 120 rotating spool seats, keyed take-up coupling, retractable loading seats/manual latches, one supplied empty spool, passive supply tension, door/roll-end sensing. | Guided load/start, calibrated 645 frame spacing/count, one advance per exposure and final winding onto the take-up spool. After unloading, move the empty left supply spool to the right take-up position and load a fresh roll on the left. Test start/middle/end roll, spool exchange, slip, jam and power interruption. Spool rotation alone is insufficient. |
| Rear display / controls, F32–F34 | Integrated 3.5-inch SPI-controller display for menus, roll/frame/battery status and modest review; two-stage release, physical M/Av/Tv/P selection, two wheels, AE/AF/DOF/assist controls and at least two assignable focus-assist rear buttons. | Readable status and settings while EVF operates; bounded SPI updates do not affect capture timing. Manual-lens assistance is automatic-region/peaking, not joystick placement. Touch is optional; no rear high-rate live-video requirement. |
| Grip battery, F35–F36 | Removable keyed protected 2S Li-ion pack, initially 18650-class with BMS/temperature sensing, retained contacts and nonstructural latch/door. | Camera shoots and winds unplugged; pack fits grip and supports measured actuator peaks; cutoff/temperature/battery removal safely preserve film state. No hot-swap promise or frozen runtime until measured. |
| Charging / power, F37–F39, F44 | TPS25751 + BQ25798 reference pairing or qualified STUSB4500 alternative; protected USB-C input, separate clean viewing/logic rails and actuator power; included PD wall supply/cable. | In-camera charging, safe current/temperature settings, source insertion/removal and operation/charging load sharing verified. A full custom compute PMIC is still excluded; necessary battery charger/protection ICs are not optional. |
| Wireless, F40–F41 | CC3301MOD-class Wi-Fi/BLE radio peripheral over documented MCU host interfaces; appropriate antenna, RF window and bounded RTOS driver/stack. | At least one actual metadata/profile export or transfer and BLE pairing/status function; capture works offline. Radio firmware is not a second camera-control/application processor. Validate memory, pins, antenna placement and coexistence with viewing. |
| Mirror / shutter / flash, F14–F19 | Ground-up custom 645 shutter and primary mirror under [shutter.md](shutter.md) / [mirror.md](mirror.md); independent shutter VCAs, side rotary mirror VCA versus central-floor VCA/linkage, current/position feedback, active braking and covered electronic return. Studies: 30 s–1/4000 s, Bulb, 1/125 normal sync; complete 2 fps. | Full aperture, field timing/uniformity, safe reset/shutdown/removal coverage, isolated-store power-loss closure, optical registration and vibration/settling. Verify real-film 15–16-frame bursts at 500 ms intervals. F15–F17 remain Q; slow B3 and proposed cycle counts establish no product rating. |
| Firmware / persistence, F01–F07 | Single real-time MCU; view/contrast/overlays, calibrated metering and long-exposure brightness preview, camera state, transport, safety, screen UI, charging/status, update/recovery, timestamp and roll/frame records. Small static RAM and SPI persistence only. | Actual developed and tested functions, not just fitted ICs. Verify brightness projection under steady light against calibrated metering/real film and measure combined MCU load. M and stopped-down Av work with the chosen passive lens; Tv/P require a qualified aperture-controlled lens/adapter. Numeric DOF, motor autofocus and lens metadata are shown only when actual lens data/actuation support them. |

**Custom mechanism basis:** owner direction replaces complete-shutter
procurement with our own design. Using the floor space does not eliminate
actuator, transmission, mounting, feedback or closing-energy costs. Film
motor, mirror drive, shutter drivers and emergency store require separate
occupied regions alongside tripod structure and service access. F15–F17 require itemized material,
drive/latch sizing and fabrication costs; retired estimates are not
reused as new assembly prices. Additional mechanism fixtures, coupons,
specialist processes and rejected trial parts are separate development
costs. A professional lifetime or 2 fps/speed/sync claim requires measured
evidence; the optional review package does not fund an entire custom
mechanism program by implication.

The [Pentax 645NII factory specification](https://www.ricoh-imaging.co.jp/english/products/filmcamera/medium/645n2/spec.html)
is a historical reference for the earlier 645-format 1/1000 s and 1/60 s
targets. The [Contax 645 instruction manual](https://phsc.ca/repair/Contax/contax_camera_645.pdf),
p. 93, supplies the same-frame 1/4000 s and 1/125 s benchmark now requested
for 645. Neither establishes an ABBE procurement route or qualification.

Owner clarification: 645 focal-plane sync has a 1/125 s target; qualify
1/30 and 1/60 s as development checkpoints first. Add optional native leaf-shutter interoperability
to the body/mount design for higher qualified sync under
[shutter.md](shutter.md#optional-leaf-shutter-lens-mode). Physical lens
shutter development remains separate; cost implemented body controls,
additional contacts/drivers and timing tests explicitly rather than
assuming the F19 allowance covers them. Leaf-mode cycle timing needs its
own qualification.

### Candidate routes for the added assemblies

| Class | First investigation | Alternative | Cost / integration caution |
| --- | --- | --- | --- |
| Wind motor | Maxon DCX 16 S with gearbox | FAULHABER 1524 SR with gearbox | F20 is the complete geared-drive allowance; winding/ratio/torque must follow real-roll tests. A bare motor price is not the geared-drive price. |
| Film-motion sensor | AS5047P-class sensor on travel roller | TMAG5170 plus calibrated angle computation | Sensor resolution does not fix roller slip or frame-position accuracy. |
| Rear display | Newhaven NHD-3.5-320240FT-CSXP-T, SPI FT812 module | Qualified bare SPI/8080 LCD with standard controller; higher-resolution DSI only after lane/multiplexing proof | F32 budgets $110 E for controller/display integration selection; observed module listing is $65.10 P. No Arduino shield is included. The SPI approach preserves the DSI port for the EVF. |
| Grip pack | Vendor-built protected 2S 18650-class pack | Protected 2S 18500-class pack if grip clearance requires shorter cells | F35 includes cells, protection/BMS and pack enclosure; do not add a second BMS row. No loose-cell user compartment or unqualified homemade pack. |
| Charger | TPS25751 + BQ25798 | STUSB4500 + BQ25798 after separate integration proof | Count charger support once; protect cells regardless of USB-C power state. |
| Wireless | TI CC3301MOD | Murata Type 1YN only after suitable RTOS/MCU driver proof | No Linux application-processor assumption; firmware download, stack RAM and bus contention require measurement. |
| Shutter | Two VCA-driven guided blade packs, four blades per curtain as first study | Separately qualified rolled flexible curtain geometry with VCA drive | Follow shutter.md; F16/F17 are Q. Feedback, active braking, covered return and isolated closing energy are required. |
| Mirror | Side rotary VCA at a fixed primary-mirror pivot | Central-floor VCA/linkage comparison; optional damping | Follow mirror.md; F15 is Q. Map clearance/inertia and tripod/driver/service keep-outs, then qualify registration and the complete 2 fps cycle. |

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

The bench ledger is retained for staged risk reduction. VCA refinement
retires B14–B16's $40/$90/$25 mechanism allowances and the earlier
$1,010 parts / $1,222 cash total as current VCA-bench pricing.
The remaining estimated portion is $855 parts / $1,043 cash plus
Q for B14–B16, their reserve and added trials. Do **not** present this
partial bench base as a complete prototype or add it wholesale to F.
If purchased bench parts are reusable, credit their actual reuse; spent
or incompatible boards/fixtures belong in trial expenditure.

### Bench budget at a glance — full-workshop reference scenario

All amounts are USD. **P** = observed public price; **E** = unverified planning allowance; **Q** = quote/design required. Bases exclude B14–B16 and their reserve/development; they are not complete budgets.

| Cash category | Lean allowance | Best guess | Higher allowance |
| --- | ---: | ---: | ---: |
| B2/B3 materials excluding B14–B16 | $463 | **$855** | $1,540 |
| Reserve on estimated portion, 15%, rounded | $69 | $128 | $231 |
| Component-order shipping allowance, E | $30 | $60 | $120 |
| **Partial bench cash base, before tax** | **$562** | **$1,043** | **$1,891** |
| VCA mirror/shutter bench B14–B16, reserve and trials | Q | Q | Q |
| One-time workshop equipment, W01–W11 | $7,869 | **$8,619** | $9,729 |
| Initial workshop delivery/setup allowance, E | $250 | $400 | $700 |
| Autodesk Fusion, first year, P; recurring, not equipment | $680 | $680 | $680 |
| **Workshop initialization plus first-year CAD, before tax** | **$8,799** | **$9,699** | **$11,109** |
| **Partial base with full workshop; add open B14–B16 costs** | **$9,361 + Q** | **$10,742 + Q** | **$13,000 + Q** |

The specified Nomad 4 and assembled Prusa together account for **$6,699** of workshop equipment. If usable tools are already owned, their incremental cash cost is zero: subtract them individually, not from the camera BOM.

This combined scenario equips the full workshop. It is **not the required
entry purchase** for B2: use the [staged equipment policy](#staged-equipment-policy)
below and quote any outsourced precision work separately. B3 may require
metal mechanism/reference parts even while CNC ownership is deferred.

These are incomplete funding bases, **not a validated range or spending cap**. Sensor/panel access, compatible bridges and the VCA mechanisms remain unresolved. Replace allowances with actual prices; no bench figure is the cost of a finished ABBE 645.

### Prototype parts costs — best guess

**Estimated portion: $855 in parts excluding B14–B16.** The associated
cash base is **$1,043 before tax**, plus Q for the VCA mirror/shutter bench,
their 15% reserve and extra development. Workshop tools/Fusion are separate.

This table makes the existing working estimates explicit; it does not
introduce fresh supplier quotes. VCA mechanism rows are **Q**; other prices
remain **E, unverified best guesses**, in USD at prototype quantities.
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
| B14 | Preferred mirror VCA/driver, angle feedback, primary-mirror stops and retention | 1 set | **Q** | Q |
| B15 | Workshop-built 645 guided blade-pack shutter mechanism materials | 1 set | **Q** | Q |
| B16 | Two shutter VCAs/current drivers, position/timing feedback, isolated closing store and safety override | 1 set | **Q** | Q |
| B17 | Film-plane/gate reference and light traps | 1 set | **$40** | $20–$80 |
| B18 | Raw 6061-T6 aluminum for bench supports/carriers | 1 stock batch | **$45** | $25–$80 |
| B19 | Common bearings, shafts, springs and fasteners | 1 set | **$45** | $25–$75 |
| B20 | Bare 2–4-layer prototype PCBs | 1 small order | **$40** | $20–$80 |
| B21 | Buttons, connectors and harnesses; at least two focus-assist buttons | 1 set | **$35** | $20–$60 |
| B22 | Low-voltage input protection | 1 set | **$20** | $10–$35 |
| B23 | Temporary manual-lens focus-sweep actuator/fixture | 1 | **$35** | $20–$60 |
| **B01–B23 excluding B14–B16** | **Estimated portion; incomplete bench** | **One bench** | **$855** | **$463–$1,540** |
| **B14–B16** | **VCA mirror/shutter bench mechanisms/control** | **One set** | **Q** | **Q** |

| First-build cash calculation | Best guess E |
| --- | ---: |
| Estimated parts excluding B14–B16 | $855 |
| Reserve on estimated portion — 15%, rounded | $128 |
| Component shipping | $60 |
| **Partial bench cash base, before tax** | **$1,043** |
| B14–B16, their reserve and extra trials | Q |

**What could move this estimate:** the $140 sensor, $140 Micro-OLED,
$50 fixed relay and $50 eyepiece/diopter/capsule allowances have no supplier
quotes or validated assembly designs. VCA mechanism/control costs are Q.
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
- Owner clarification, October 10, 2026: long-exposure preview means estimated **brightness under steady illumination**, using short metering samples, selected duration and calibrated exposure/profile mapping. Reuse the viewing pipeline with bounded scaling/lookup and optional metering-statistic smoothing; no motion simulation, full-color temporal accumulator or exposure-length sequence storage. Include firmware/calibration work and measure the incremental combined load; this feature alone does not justify a separate processor, DDR or an invented hardware-cost uplift. See [shared preview requirements](ABBE_Shared_Architecture.md#long-exposure-brightness-preview). Existing BOM allowances remain provisional, not proof of fit or zero implementation effort.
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
| B2d — exposure-brightness preview study | Calibrated short-sample projection to selected film exposure duration, including the 3 s example; investigate integration duration, sample cadence and bounded metering smoothing. | Follow the [architecture equations and sampling study](ABBE_Shared_Architecture.md#first-order-projection-equations): exposure error, low-light/flicker behavior, measurement age, response/jitter, valid/unavailable indications and combined MCU/viewing load. Select a policy only against defined acceptance bounds; no nominal sample rate is qualified yet. Retain real-film comparison when exposure hardware is available. |
| B3a — mirror/shutter sequence | Mirror clears exposure path; shutter opens/closes at defined conservative times; view returns safely. | Position and timing traces, clear aperture, collision-free motion, repeatable mirror/screen alignment, light-leak tests. |
| B3b — integrated bench | Viewing tasks cannot corrupt shutter timing or safety; film-plane target or manually loaded film demonstrates exposure. | Worst-case DMA/interrupt loading, jam/current-limit/reset tests, timing variation, protected film state, and restart behavior. |

These conservative B3 stages feed the custom [shutter](shutter.md) and
[mirror](mirror.md) programs. Their S0–S5/M0–M5 gates then qualify
VCA drive, feedback/active braking, emergency closing energy, full shutter targets and the complete
2 fps camera. The B15/B16/B14 allowances do not price that entire program.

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

Requirements/test → simple CAD fixture → print/assemble → measure → revise.
When printed fixtures cannot meet the required accuracy, stability or load,
release a controlled precision-part design → obtain shop quote/manufacturing
review → validate shop-specific CAM/setup → machine → inspect → integrate.
Owner-operated CNC can replace the shop step after the investment gate.

Keep released drawing/model revisions, datum/tolerance notes, fixture setups, measurements, and firmware/PCB revisions together. Preserve safety and calibration; skip production bureaucracy that provides no bench evidence. Archive failing tests rather than hiding them.

## 7. Workshop initialization and prototype tooling

Equipment is reusable capital, not camera material. Do not amortize these purchases into either the B or F prototype BOM. Buy only missing tools.

### Staged equipment policy

The owner intends eventual in-house CNC capability but prioritizes solving
technical risks before that capital commitment. Purchase equipment against
the next test's needs, rather than buying the complete ledger at startup.

| Stage | Work / spending basis | Evidence before expanding investment |
| --- | --- | --- |
| Electronics and algorithm bench | Existing computer, selected MCU/sensor/display hardware, protected supply and necessary debug/test tools. A printer makes holders and simple fixtures as needed. Development-board purchases remain separate actual costs; B/F bare-part estimates do not include them. | Documented sensor-to-MCU-to-display path, measured acquisition/memory/latency and functioning metering/preview code. |
| Printed optical fixtures and body mock-up | Printed holders, adjustable carriers, covers and interchangeable packaging panels; purchased rigid base/rails, inserts, screws, shims and independent load support as required. | Fit, control reach, battery/service access and cable routing; measured screen/film-plane reference stability, grain rejection and preview accuracy. A printed mock-up establishes no professional structural or light-sealing qualification. |
| Selected outsourced precision parts | Purchase only parts whose required datums, stability or mechanism loads exceed the demonstrated printed fixture. CAM/setup, machining, material, inspection, finishing and shipping are Q until quoted. | Controlled model/drawing revision and measured acceptance of the returned parts; revise unresolved optics/mechanisms before ordering a complete chassis. |
| Eventual owner CNC | W01 and the needed CNC tooling/workholding/extraction; select timing after technical results and actual shop quotations establish the value of frequent in-house revisions. | A viable camera path, defined parts/processes, machine capacity and inspected machining coupons; ownership is not required to finish every preceding test. |

Using the existing ledger's working allowances, **W02 plus W06–W10 totals
$2,319 for the printer and selected electronics/alignment tools**, versus
$8,619 for the fully equipped workshop. This is an equipment subset, not
a complete bench or camera cost or a guaranteed startup budget. Add missing
printer/material accessories, necessary W11 supplies, delivery/setup, CAD
license, test/dev boards, fixture materials and quoted outside work as
applicable; subtract tools already owned. W03's carbon-filled-filament
accessories are conditional on the chosen material, not a mandatory first
purchase. Camera parts, bench consumables and reusable equipment remain
separate; no new all-in staged total is established without those costs.

For outsourced assemblies, replace overlapping ledger allowances with the
quote's actual inclusions. If the shop supplies stock, do not add that stock
again under B18/F25 or other included material rows. Itemize external
CAM/setup/inspection labor separately from owner effort and optional
engineering assistance. A quotation must also state the revision, quantity,
material/temper, tolerances, finish and acceptance/inspection deliverables.

### Machine-shop handoff

A printed mock-up tests a CAD design; its measured dimensions are not an
automatic precision-part specification. Rework/release the underlying
machining model with functional datums, tolerance stack, material/temper,
tool access and an inspection plan before requesting production of a part.
Provide a controlled STEP/native model and dimensioned drawing with the
same revision. Obtain design-for-machining feedback before release.

The default is for the shop to generate/approve CAM for its own machine.
Owner-generated CAM/NC code is an option only if the shop explicitly agrees
and supplies/approves the exact machine/controller, postprocessor, tools,
stock, workholding and work offsets. Supply editable CAM, setup sheets,
simulation and inspection requirements as agreed; the shop validates the
program and first run. Generic mock-up-derived G-code is not a portable
manufacturing deliverable or a guaranteed saving in setup/programming cost.
Manufacturer context: [Autodesk NC-program setup and postprocessing](https://help.autodesk.com/view/fusion360/ENU/?contextId=MFG-REF-NC-PROGRAM).

This policy authorizes local preparation only. Sharing proprietary models,
drawings or programs with a shop/cloud service still requires the owner's
express authorization for that handoff; no files are sent by this plan.

### Equipment ledger

Full eventual-workshop reference, not an immediate shopping list. P rows
retain the manufacturer listings recorded October 10, 2026; E rows are
budget allowances, not quotes for a particular model. Refresh prices when
an actual purchase is planned.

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

- Deferred ownership candidate under the staged policy; targeted outsourced machining is permitted before purchase. Its shop costs remain Q until quoted.
- **Anchor price: $5,400 P.** [Carbide 3D Nomad 4 listing](https://shop.carbide3d.com/products/nomad-4).
- Listed travel is 10 × 8 × 3.5 inches. Verify stock, vise/fixture, tool and clearance fit in the usable setup; travel is not guaranteed full-body machining capacity.
- Start with simple carriers and mirror/shutter fixtures in 6061-T6, generous tool radii, planar datums and accessible fasteners. Avoid elaborate packing and deep inaccessible pockets.
- W04: small set of aluminum-capable carbide flat end mills (roughing/finishing sizes), spot drill/drills, chamfer tool, and spare collets. Choose geometry from actual setup and machine capability.
- W05: vise/fixture plate or modular clamps, soft jaws, sacrificial surfaces, locating pins and fastening. No expensive production pallet system is assumed.
- Prove dimensional repeatability and surface finish on test coupons before cutting optical datums. Do not generate safe-to-run programs from concept dimensions.

### Printing: enclosed Prusa CORE One

- **Anchor price: $1,299 P for an assembled machine.** Current vendor listing is [CORE One+](https://www.prusa3d.com/p/core-one-plus/); use this price for the requested CORE One-class budget, not the cheaper kit.
- Print optical carriers, covers, fit gauges and ergonomic mock-ups; dimensional/thermal stability and light tightness must be measured.
- A modular body mock-up may carry electronics for packaging/viewing tests, with optics and mechanisms independently supported as required. Use it to investigate component fit, controls, harness routing and service access; it is not the CNC primary chassis or a qualified light-tight film body.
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

Full owner-machining reference: **$8,619 equipment + $400 initial delivery/
setup + $680 first-year CAD = $9,699**, before tax. The current camera
estimate has **$2,307 in parts excluding F15–F17**, or a **$3,494 cash base**,
plus Q for the custom VCA mirror/shutter, their reserve and development.
The reference base with a full workshop is **$13,193 plus open costs**,
not a complete budget. The staged route defers CNC and adds quoted outside
machining as needed.

The bench is a separate **$855 parts / $1,043 cash base excluding
B14–B16**, plus their Q mechanisms, reserve and trials. Its old $1,222
complete-bench allowance is superseded; never add the entire bench to F.
Optional review/support remains **$10,000**, not a complete custom-
development quotation. Incremental mount/power safety hardware also needs
the implementation/recost review identified at the start of this plan.


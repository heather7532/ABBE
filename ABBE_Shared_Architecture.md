# ABBE Shared Architecture

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

ABBE is a professional modern camera platform whose image sensor is film.
CMOS and computation provide viewing, autofocus, metering, exposure
assistance, controls, diagnostics, and optional digital contact sheets.
The final photograph is exposed directly onto 120 film.

## Document map

| Section | What it defines |
| --- | --- |
| [1. Platform rules](#1-platform-rules) | Professional quality, reuse, and interface ownership. |
| [2. Shooting and exposure modes](#2-shooting-and-exposure-modes) | M / Av / Tv / P, adapted lenses, EI, and command wheels. |
| [3. Optical system](#3-optical-system) | Mirror, shutter, gate, relay sensor, and calibration. |
| [4. Viewing and focus](#4-viewing-and-focus) | EVF, diopter, Active Focus Point, rear screen, and software. |
| [5. Exposure assistance](#5-exposure-assistance) | Film-aware preview, DOF, reciprocity, and mirror settling. |
| [6. Film transport](#6-film-transport) | Spools, wind motor, sensing, sequencing, and fault recovery. |
| [7. Electronics and power](#7-electronics-and-power) | Single-MCU ownership, compute budgets, battery, and charging. |
| [8. Structure and manufacture](#8-structure-and-manufacture) | Chassis, structural grip, panels, CNC, thermal, and RF rules. |
| [9. Lens platform](#9-lens-platform) | Mount, protocol, calibration, adapters, and design rights. |
| [10. Film data and connectivity](#10-film-data-and-connectivity) | Profiles, rolls, frames, contact sheets, metadata, and external systems. |
| [11. Verification and decisions](#11-verification-and-decisions) | Qualification evidence and remaining decisions. |
| [Component shortlist](ABBE_Component_Candidates.md) | Two or three researched parts or engineering approaches per open assembly choice. |
| [Build and cost plan](build.md) | Identified inventory, prototype costs and stages, and workshop tooling. |

**Reading convention:** requirements describe the current architecture;
candidate parts and engineering studies describe possibilities. A candidate
has not passed ABBE qualification merely because it appears in a table.
Product-specific dimensions remain in the 645 and 67 specifications.

## 1. Platform rules

### Active target: complete prototype, staged through B2/B3

Owner scope expansion — October 10, 2026. Cost a complete battery-powered
ABBE 645 prototype in an independent workshop. B2/B3 proves the view/
focus/mirror/shutter chain first; it is not the complete-camera estimate.
[build.md](build.md) holds separate nonadditive B (bench) and F (complete
prototype) ledgers, optional paid assistance and reusable workshop costs.

- One primary mirror → matte focusing screen → fixed reduction relay →
  one viewing CMOS. No secondary AF sensor or sub-mirror.
- One real-time MCU, bare metal/light RTOS, for view, contrast/peaking,
  overlays, UI, actuation and state. No application processor, separate
  camera-control MCU, compute module, DDR or FPGA/custom translation.
- Integrated rigid high-density Micro-OLED/manual-diopter capsule plus
  rear display. Standard display controllers and radio peripherals are
  permitted; they do not become another camera application processor.
- Complete CNC enclosure/integral grip, automatic 120 transport, full
  controls, protected removable battery, USB-C charging and wireless are
  **now costed prototype assemblies**, not omitted backlog.
- Raw 6061-T6, simple hardware, owner-operated CNC/printing and feasible
  2–4-layer boards remain the material basis. No mass-production tooling,
  certification campaign or outsourced yield framework is included.
- Shutter full-aperture/speed/sync targets require actual installed tests.
  A serviced donor may prove a prototype; it is not a qualified new
  commercial supply or a transferred professional lifetime rating.

Native lenses, powered adapters, gaze/subject recognition and commercial
lifetime/environmental qualifications remain separate. M and stopped-down
Av are available on a passive lens; Tv/P require qualified aperture
control. Other functions must fit the one-MCU budget or return for owner
review—older compute assumptions are not grandfathered in.

This scope expansion retains the single-MCU/screen-reading reset and
supersedes bench-only costing. It establishes no validated hardware or
firmware performance.

### Product and quality baseline

- Professional body targeted above USD $2,000 before lenses; designed for
  years of service.
- ABBE 645 launches first. Selected legacy-lens adapters enable body
  testing and early customer use before native lenses are ready.
- ABBE 67 follows with its own mechanical and optical geometry. Future
  6x6 and 6x9 bodies follow the same reuse principles.
- Low-volume success can mean hundreds of cameras per year. The initial
  manufacturing study uses fewer than roughly 300 bodies in year one.
- Select the lowest-complexity qualified solution that meets verified
  optical, performance, reliability, environmental, service, supply,
  lifecycle, and total-cost requirements with margin.
- Development boards, Arduino-class modules, hobby motor drivers,
  unqualified battery boards, and breadboard wiring belong in isolated
  experiments. Production and reliability prototypes need controlled
  schematics/PCBs, component specifications, protection, thermal analysis,
  manufacturing tests, traceability, firmware control, and service plans.
- Avoid unjustified aerospace/automotive-grade requirements. A
  commercially established industrial or camera component is acceptable
  when its actual qualification matches ABBE's needs.

### Reuse map

“Common” means a stable function, interface, and qualification basis.
Carriers, mounting locations, housings, fasteners, and cable lengths may
differ without changing the module's contract.

| Assembly | Intended reuse | Format-specific allowance |
| --- | --- | --- |
| Electronics core | One real-time MCU, bounded memory/storage, base power interfaces and MCU-hosted communications. | Carrier board, connectors, cooling path, and harness. |
| Viewing system | One screen-reading CMOS, matte-screen/relay principles, processing, and calibration methods. | Relay prescription, alignment carrier, image mapping, and mirror geometry. |
| Displays and controls | EVF/rear-display modules where practical; common software and logical controls. | Eyepiece housing, display location, control placement, and flex routing. |
| Transport | Sensing technology, control electronics, spool/roller parts where qualified. | Film path, frame distance, tension calibration, gearing, and motor torque. |
| Lens interface | Electrical protocol and compatible contact system. | Final mechanical geometry remains subject to format coverage and clearance studies. |
| Power | Charging, PD, protection, power-path and fault-handling principles. | Pack capacity, current budget, compartment envelope, and thermal path. |
| Service | Diagnostics, updates, calibration methods, and test interfaces. | Format-specific fixtures, gauges, acceptance limits, and calibration values. |
| Primary structure | Load-path and datum principles; reference CNC process. | Dedicated chassis, gate/pressure plate, mirror size/travel, and shutter envelope. |

A shared part must not compromise film plane, mirror clearance, load path,
control reach, thermal behavior, or service access. A universal center
casting or expandable three-piece chassis is not the baseline.

### Interface-control documents (ICDs)

Every reusable assembly needs a controlled interface definition:

| Interface area | Required contents |
| --- | --- |
| Mechanical | Envelope, datums, mounting, retention, keep-outs, and service access. |
| Electrical | Connector/pinout, power budget, protection, and signaling limits. |
| Software | Protocol, revision compatibility, diagnostic and update access. |
| Calibration | Data format, ownership, traceability, and replacement procedure. |
| Qualification | Environmental limits, acceptance test, and reuse evidence. |

CAD alone does not define an interface.

## 2. Shooting and exposure modes

All bodies support the same four primary modes with direct physical
selection and visible EVF indication.

| Mode | Photographer sets | Camera sets / provides |
| --- | --- | --- |
| **M — Manual** | Aperture and shutter duration. | TTL meter indication and exposure assistance; preserves selected settings. |
| **Av — Aperture Priority** | Working aperture and exposure compensation. | Shutter duration from TTL metering and selected film EI. |
| **Tv — Shutter Priority** | Shutter duration and exposure compensation. | Working aperture through a compatible body-controlled lens/adapter. |
| **P — Program** | Exposure compensation; program shift within lens/shutter limits. | Aperture and shutter duration through a compatible body-controlled lens/adapter. |

Shared exposure services include AE lock, TTL metering, and conventional
external-meter workflows. F-number, shutter time, ISO/EI, EV, stops, and
flash semantics retain their usual photographic meaning.

### Adapted lenses and mode availability

| Lens/adapter capability | Available behavior | Required handling |
| --- | --- | --- |
| Manual focus with qualified body aperture control | M, Av, Tv, P. | Focus control and aperture control are separate capabilities. |
| Passive adapter with aperture set on the lens | M and stopped-down Av. | Meter the actual working-aperture view; preserve that aperture during exposure. |
| Qualified mechanical stop-down linkage | Modes supported by the actual mechanism. | Characterize aperture operation and account for it in metering. |
| No body aperture control | Tv / P unavailable. | Indicate unavailability; never silently substitute a mode. |
| Unknown aperture or lens identity | Metering as physically supported. | Mark metadata unknown unless supplied by the photographer or qualified interface. |

Exposure mode is independent of AF/manual focus, Active Focus Point,
Low-Light Assist, and DOF preview. Each feature follows actual lens and
viewing-system capability.

### Film ISO and Exposure Index

- Box ISO identifies the loaded film's rated speed.
- EI is the photographer's chosen rating for a roll or deliberately a
  portion of the roll.
- Automatic exposure uses the selected EI; it does not change EI to
  solve an exposure.
- EI adjustment requires a deliberate operation, such as hold EI/ISO +
  turn a command wheel. A wheel bump must not change it.
- Show box ISO and EI distinctly when they differ; record frame-level
  changes. Viewing-sensor gain is separate from film exposure rating.

### Common control vocabulary and wheel defaults

| Mode | Front wheel default | Rear wheel default |
| --- | --- | --- |
| M | Aperture. | Shutter duration. |
| Av | Aperture. | Exposure compensation. |
| Tv | Exposure compensation. | Shutter duration. |
| P | Program shift and/or compensation. | Complementary program/compensation control; exact default remains open. |

Assignments may be customized. For passive lenses, aperture remains at
the lens; body controls must reflect that capability.

**Required direct access:** shutter release, AF-ON/back-button focus, DOF
preview, mode selection, AE lock, exposure compensation, Low-Light Assist,
ISO/EI, and front/rear command wheels. Routine shooting must be operable
through physical controls.

**Controls assembly:** shutter stages, mode/exposure controls, wheels,
directional/multi-controller, assignable buttons, playback/menu/display,
switches/locks, indicators, and optional vertical-grip controls.

For each control define:

- Input type, identifier, firmware event, debounce, and fault behavior.
- Tactile force, detent/travel, sealing, electrical interface, and life.
- Reach with the camera at the eye, one-handed use, gloves, tripod use,
  accidental-actuation resistance, and service access.

Placement may vary by format. Functions, mode semantics, AF conventions,
confirmation behavior, menus, custom assignments, and terminology remain
common. A familiar control must not acquire an unrelated function because
its location changed.

**Candidates:** [controls and sensing](ABBE_Component_Candidates.md#controls-and-inputs).

## 3. Optical system

### Light path and capture sequence

| State | Optical path | System behavior |
| --- | --- | --- |
| Viewing — mirror down | Taking lens → full opaque primary mirror → matte focusing screen → fixed reduction relay → one CMOS above the screen. | Live view, AF/manual-focus assistance, metering, exposure analysis, DOF viewing, and optional reference images. |
| Exposure — mirror up | Taking lens → body focal-plane shutter → film. | Mirror fully clears the path; film receives exposure with no permanent beam-splitter loss. |
| Post-exposure | Shutter protects film; mechanism returns to its defined state. | MCU coordinates transport and reports readiness to the UI. |

The CMOS images the matte screen, and the OLED EVF displays that image.
The focusing screen is now required; a pentaprism is not. There is no
separate autofocus sensor, sub-mirror, linkage or second-mirror stop set.
Primary-mirror up/down stops and position sensing remain essential.

### Precision assemblies

| Assembly | Included components | Critical requirements |
| --- | --- | --- |
| Opaque reflex mirror | Substrate/mount, pivots/bearings, actuator, position sensing, stops, damping, light control. | Repeatable down-position viewing geometry; full up-position clearance; service/calibration provisions. |
| Focal-plane shutter | Mechanism, actuation, timing feedback where required, seals, electrical interface. | Controlled references to film plane/mount; verified timing; defined replacement procedure. Technology and performance envelope remain open. |
| Film gate / pressure system | Aperture mask, film-plane datum, pressure/flattening system, rails, stray-light control. | Format-specific dimensions and geometry; actual film/backing-paper validation; cleaning access; anti-scratch/anti-static treatments where justified. |
| Matte focusing screen | Screen, holder/shims, image-plane datum, stray-light control. | Taking-lens image plane equivalent to film plane; full-field flatness; measured texture/light-loss effects. |
| Relay / CMOS | Simple fixed reduction lens, one sensor above screen, carrier, references and light control. | Image the complete screen, not a separate AF path; centering/tilt, calibrated mapping and sufficient scene detail above screen texture. |

These assemblies use controlled chassis interfaces. Exterior covers do
not establish their precision relationships.

### Calibration and tolerance stack

| Path | Relationship to verify |
| --- | --- |
| Viewing / AF | Lens mount → primary mirror → focusing-screen image plane → fixed relay → CMOS. |
| Film exposure | Lens mount → shutter → physical film plane. |
| Cross-path | An in-focus sensor indication must correspond to focus on film. |

- Analyze both paths together; a change in either requires review of the
  other's calibration and verification.
- Mechanical precision establishes the relationship. Factory calibration
  characterizes residual body/lens variation.
- Common chassis datums minimize accumulated error. Replaceable precision
  inserts are allowed where wear, service, or process control justify them.
- Plan reference gauges, fixtures, calibration software, and acceptance
  limits alongside the optical assembly.
- Compare a taking-lens image at the film datum with the screen-derived
  indication across the field. Then vary taking-lens focus while the relay
  stays fixed: the metric must track scene detail, not constant screen grain.
- Measure screen light loss/diffusion, relay vignetting and aperture behavior.
  A simple inexpensive relay is a hypothesis, not an approved prescription.

**Candidates:** [relay, mirror, shutter, and gate approaches](ABBE_Component_Candidates.md#optical-and-exposure-assemblies).

## 4. Viewing and focus

### CMOS sensor selection

One low-cost CMOS above the screen supplies both live view and
contrast-detect/peaking data to the MCU. Sony IMX283/IMX299-class devices
are investigation candidates, not frozen parts or proven inexpensive
low-quantity purchases. An APS-C sensor is no longer the default.

| Selection requirement | Evidence needed |
| --- | --- |
| Scene detail | Usable scene edges despite screen texture, relay loss, low light and stopped-down apertures. |
| Live view | Documented reduced-resolution readout, usable rate/latency, exposure control and power. |
| Focus processing | MCU-readable image/luma data for contrast metrics and peaking; no proprietary phase-data prerequisite. |
| Optical fit | Full negative-area screen coverage, reduction ratio, centering/tilt, calibration and grain rejection. |
| Interface | Exact camera modes, lane/rate, bridge-to-parallel mapping, raw/color conversion and DMA/buffer budget. |
| Procurement | Actual part/module price, low-quantity supply, documentation access and known support components. |

**Gate:** demonstrate calibrated film-plane agreement using this screen
path. Advertised AF is not required and does not substitute for the test.
Single-frame peaking/contrast is not signed defocus or guaranteed focus
confirmation. No second focus sensor may be introduced to make it work.

**Candidates:** [viewing sensors](ABBE_Component_Candidates.md#viewing-sensors).

### EVF hardware and optical quality

The eye-level OLED EVF is a rigid integrated, serviceable capsule.
High-density panel, eyepiece and manual diopter remain central.

**Interface gate:** the example Sony ECX339A is LVDS, not MIPI DSI.
Investigate a standard DSI-to-LVDS bridge or a documented native-DSI
Micro-OLED module; generic LVDS is not proof of Sony compatibility. H563
does not provide native DSI; a graphics-capable single MCU such as U5A9
is a more credible starting investigation. No FPGA or custom high-speed
Sub-LVDS translation is budgeted. Exact mappings, clocks, panel rails and
power sequence must be qualified before ordering. See the
[MCU and bridge shortlist](ABBE_Component_Candidates.md#real-time-mcus).

| Element | Design requirements |
| --- | --- |
| OLED / drive electronics | Qualified display, controller/interface, power rails, brightness, black level, color/contrast, refresh, and latency. |
| Eyepiece / eyecup | Large immersive apparent image, edge-to-edge clarity, usable eyepoint, eyeglass accommodation, and light sealing. |
| Housing / harness | Alignment, mounting, flex routing, heat path, seals, and replacement procedure. |
| Optional sensors | Eye-presence and ambient-light behavior; neither implies gaze tracking. |
| Framing | Exact film-image area and aspect ratio; unambiguous frame boundary; distinguish any area outside the negative. |
| Environment | Outdoor and low-temperature usability, dim-scene readability, and calibration stability. |

Apparent viewing size comes from panel and eyepiece together. A large
pixel count alone does not establish a suitable medium-format view.

**Candidates:** [EVF displays](ABBE_Component_Candidates.md#evf-displays).

### Diopter adjustment

- Provide user-adjustable correction of the photographer-to-EVF path.
- Preferred first-product mechanism: direct manual wheel or slider,
  immediately accessible at the eye.
- Specify range, markings/indication, retention against accidental
  movement, sealing, durability, and service.
- Correct display focus independently of lens/mirror/relay/film-plane
  calibration.
- Menu-driven optics remain a later option with a demonstrated
  usability/packaging benefit. They require an actuator or qualified
  variable optical element and cannot be provided by a display preference.

**Candidates:** [eyepiece and diopter approaches](ABBE_Component_Candidates.md#eyepiece-and-diopter).

### EVF overlays

Show photographic information without obscuring composition:

| Group | Available information |
| --- | --- |
| Exposure | Mode, shutter duration, aperture, compensation, metering/exposure indication, flash state. |
| Film | Stock, box ISO, EI, roll/frame state, frame count and remaining frames. |
| Focus | Active region, mode, confidence/confirmation, direction when supported, optional peaking/magnification. |
| Assistance / warnings | Low-Light Assist, long-exposure/reciprocity information, faults, uncertainty, and capture availability. |

Validate hierarchy, position, colors, contrast, dimming, and user
customization in bright, dark, and mixed lighting. Essential capture
information remains available with the rear display off or unavailable.

### EVF Active Focus Point

**Purpose:** automatic manual-focus feedback for native or adapted manual
lenses; the photographer turns the lens.

| Behavior | Requirement / status |
| --- | --- |
| Region selection | Automatic from scene contrast/edge data and calibrated confidence; configurable behavior. Normal use must not require joystick focus-box placement. |
| Feedback | Show scene-edge peaking/relative sharpness; calibrated best-focus confirmation may follow a controlled sweep. No focus-direction promise from a single contrast frame. |
| Peaking | Optional sharp-edge context, explicitly distinguishable from verified focus confidence. |
| Activation | Persistent user setting or immediate button invocation, momentary/hold-to-assist by default. At least two independently assignable rear physical controls must be capable of invoking it at the eye. |
| Common UX | Consistent function and feedback across formats; body placement may differ. No menu navigation during invocation. |
| Failure states | Explicit low confidence/unavailable for low contrast, inadequate light, aperture/lens conditions, unsupported profiles, or uncertain calibration. |
| Gaze guidance | Optional separate study with dedicated eye tracking, calibration, performance/privacy review, and automatic fallback. Eye presence only wakes/switches the EVF. |

The feature remains a study pending screen-grain rejection, calibrated
film-plane correspondence and measured MCU performance. Contrast/peaking
replaces the earlier mandatory dense PDAF/dual-pixel data gate. Clear UX
must distinguish an edge highlight from verified best focus.

### Autofocus and DOF guidance

- AF accuracy takes priority over extreme tracking speed; missed focus is
  expensive on a limited roll with shallow medium-format DOF.
- Bench autofocus means a contrast loop plus a controllable lens or
  temporary focus-sweep actuator. Passive adapters still provide manual
  focus assistance, not automatic mechanical lens movement.
- Subject-aware/subject-eye AF remain later research, not a B2/B3 promise.
  They must fit the single-MCU budget or return for owner review.
- Viewing-sensor gain supports low-light sensing independently of film ISO.
- Numerical DOF guidance needs focal length, working aperture, focus
  distance or a validated equivalent, and an explicit format-appropriate
  circle-of-confusion assumption.
- Passive lenses may provide focus confirmation without reliable numeric
  DOF. Show available assistance or an actual stopped-down view; do not
  invent precise near/far limits.

### Integrated rear display

**Complete prototype assembly; excluded only from B2/B3 materials.**
The rear screen is built into the camera back and serviced as an assembly.
First investigation uses a standard SPI display controller so the MCU's
DSI remains available to the EVF; a dedicated display controller is not
a second camera application processor. Lower-resolution menus/status are
a prototype study, not a frozen final panel. Prove readable UI and update
latency; do not assume two simultaneous DSI displays on one host port.

| Hardware | Required treatment |
| --- | --- |
| Display / controller | Qualified LCD/backlight or emissive panel, brightness/ambient behavior, and power budget. |
| Cover lens / mount | Protection, sealing, mechanical retention, flex routing, heat path, and replacement. |
| Touch layer | Optional selection; physical core capture controls remain available. |

Its primary uses are roll setup, film selection, settings, metadata and
contact-sheet review, connectivity status, diagnostics, updates, and
service guidance. The EVF and physical controls are the primary normal
shooting interfaces.

Both displays are integrated serviceable assemblies, not removable
accessories. Rear-screen shooting status remains available at arm's length.

**Candidates:** [rear display](ABBE_Component_Candidates.md#rear-display).

### Common viewing software

One MCU owns the authoritative camera state. Firmware functions are
separated by priority, not by separate application/control chips.

| Function | Responsibility / phase |
| --- | --- |
| Safety and timing | Highest-priority timer/interlock paths for mirror/shutter, watchdog and actuator shutdown; complete-prototype transport uses the same authority. |
| Image acquisition | DMA and bounded buffers; sensor/bridge configuration, luma or documented color conversion. B2 first. |
| Focus / display | Contrast metrics, grain-aware peaking, automatic region selection and minimal overlays; CPU/memory budget measured together. |
| EVF presentation | Correct format boundary, confidence/availability and capture status. Stale/frozen frames explicitly marked. |
| Rear presentation | Complete-prototype configuration/status/review through bounded controller updates using the same state, not another processor. |
| Calibration / persistence | Versioned screen/relay/sensor/display calibration, known-state records and traceable replacement. |

Define startup, wake, view, mirror-up/capture, fault and shutdown. Video
must never starve time-critical sequencing or override an unsafe state.
Control interrupt/DMA contention and verify worst-case load, not average
frame rate.

**Open targets:** sensor mode, display resolution/refresh/latency, color,
buffer size, RAM/CPU margin and power. Full-native high-refresh EVF output
is not assumed possible on every MCU; the build plan records its memory
and link-budget gates. Full prototype menus/state are included; richer contact-sheet processing still requires a measured implementation budget.

## 5. Exposure assistance

| Feature | Behavior | Required distinction |
| --- | --- | --- |
| Normal film-aware EVF | Communicate expected exposure for loaded film, selected EI, aperture, time, and applicable profile. | Avoid brightness normalization that hides expected underexposure. |
| Low-Light Assist | Raise CMOS gain for composition and focus. | Explicit EVF indication; apparent brightness is not predicted film brightness. |
| Optical DOF preview | Physically stop a body-controlled lens to working aperture; compensate viewing brightness if useful. | Actual optics rather than simulated digital blur; manual lens limitations remain visible. |
| Long-exposure guidance | Show metered time, profile reciprocity-adjusted recommendation, and photographer-selected time separately. | Selection remains with photographer; identify profile/confidence assumptions and uncertainty from chemistry or scene change. |
| Critical-exposure sequence | Raise mirror and allow settling before shutter opens. | Controlled acceleration/deceleration and vibration-sensor timing are studies; they do not replace structural stiffness, tripod technique, or measured mirror/shutter behavior. |

Native-lens calibration can refine internal exposure values while keeping
normal photographic semantics. M / Av / Tv / P remain defined in
[section 2](#2-shooting-and-exposure-modes).

## 6. Film transport

### Path and roll behavior

Supply spool → entry guides/light control → film gate → exit guides →
take-up spool.

- Automatic forward-only 120 transport; no rewind.
- Guided loading and initial-frame positioning.
- Electronic frame count, accurate format spacing, end-of-roll detection,
  and defined final winding/completion state.
- Measure actual film/backing-paper movement rather than assume distance
  from take-up motor revolutions; changing roll radius matters.

### Transport assembly breakdown

| Subassembly | Included elements / requirements |
| --- | --- |
| Spool supports | Supply/take-up seats, retention/latches, 120 spool/backing-paper envelope, loading ergonomics, and light sealing. |
| Film path | Guides, rollers, traction/capstan if used, gate interface, tension path, and light traps; prevent scratches, skew, curl instability, and stray light. |
| Wind motor | Motor, reduction/transmission, coupling/clutch/compliance if justified, mounting datum, current interface, thermal path, and service replacement. |
| Motion sensing | Prefer guide-roller measurement of real linear travel; encoder and relevant tension/current/door/latch/spool/end-of-roll sensing. |
| Calibration | Frame distance/spacing, acceleration/deceleration, tension, slip limits, stall detection, position uncertainty, and recovery. |

Qualified spool/roller components, sensing, and motor-control interfaces
should be common. Motor torque, gearing, geometry, and calibration may
differ by format. Magnetic encoding remains a candidate technology.

### Ownership and faults

| Single-MCU function | Responsibility |
| --- | --- |
| Deterministic transport control | Command/measure travel; monitor current/load and door state; disable unsafe actuation; preserve exposure/frame state and uncertainty. |
| UI / diagnostics | Read the same authoritative state; show progress, warnings and recovery instructions. Never authorize motion independently of safety logic. |

Before another exposure, resolve or report stall, overcurrent, unexpected
load, implausible travel, open door or position uncertainty. B2/B3 has no
automatic transport; the complete prototype must include and validate it.

**Qualification:** representative films and backing papers, beginning/
middle/end roll radii, temperature, humidity, battery states, slips/
stalls, interrupted movement, and repeated loading/unloading.

**Candidates:** [wind motors](ABBE_Component_Candidates.md#wind-motors),
[motor drivers](ABBE_Component_Candidates.md#motor-drivers), and
[film-motion sensing](ABBE_Component_Candidates.md#film-motion-sensing).

## 7. Electronics and power

### Single-MCU ownership and module design

One real-time MCU runs all camera firmware, bare metal or lightweight RTOS.
There is no application processor, separate control MCU, compute module,
complex compute power-management IC or DDR subsystem.

- First investigation: STM32U5A9 graphics-capable variant, subject to exact
  SKU/package and measured performance. H563 remains a lower-memory
  alternative only with a demonstrated viable display/acquisition path.
- Camera CSI-2 and display DSI are distinct. The candidates do not include
  a native CSI-2 camera receiver; investigate standard camera-to-parallel
  bridging. DSI capability is SKU-specific.
- Small static SRAM/PSRAM may be needed for framebuffers; bounded capacity
  is sized explicitly, never a gigabyte memory array.
- Use common PCB/interface definitions; format-specific carriers remain
  acceptable. Prototype boards are 2–4 layers only after package escape
  and high-speed return-path/layout feasibility are checked.
- Hardware timers/interlocks/current limits/watchdog are mandatory. Image
  pipeline contention cannot compromise shutter timing or safe shutdown.

**Candidates:** [single MCUs](ABBE_Component_Candidates.md#real-time-mcus)
and [standard bridges](ABBE_Component_Candidates.md#standard-interface-bridges).

### Compute and thermal sizing

| Budget | B2/B3 rule |
| --- | --- |
| Acquisition | Documented reduced-resolution viewing mode; no full-resolution recording assumption. |
| Processing | Contrast, peaking, minimal overlays and any required Bayer/color conversion must fit the measured MCU budget. |
| Memory | Internal SRAM first; optional small static framebuffer memory. A native UXGA buffer may exceed on-chip SRAM. |
| Display | Calculate actual pixel/blanking bandwidth, supported panel timings, refresh and scaling implementation. Bridges are not automatically scalers/ISPs. |
| Timing | Instrument interrupt/DMA contention during mirror/shutter motion and fault injection. |
| Heat / power | Measure continuous sensor/EVF load and actuator transients; lower compute is not zero heat. |

Complete-prototype rear UI, metadata and connectivity are current compute
loads and require a fresh combined RAM/CPU/DMA/pin budget. Contact-sheet
extensions and advanced recognition need measured headroom or an explicit
architecture decision. Simple rails and protection are retained even though the expensive
compute-power subsystem is removed.

**Candidates:** [memory and persistence](ABBE_Component_Candidates.md#persistent-storage).

### Power domains

| Domain | Loads | Required behavior |
| --- | --- | --- |
| Logic / imaging | One CMOS, one MCU, standard bridges, EVF and bounded memory, rear display and radio interfaces. | Clean regulated rails; stable during mechanical transients. |
| Mechanical / actuator | Advance motor, mirror, shutter actuation, lens focus/aperture. | Handle peaks and stalls without collapsing logic rails. |
| Battery / external | Removable pack, BMS, USB-C PD, charging, source selection, power path, electrical/thermal monitoring. | Protection retained under battery and external operation. |

A film-motor stall/overcurrent must leave the MCU alive to disable the
load, preserve state, assess film-position uncertainty, and report a fault.

### USB-C and charging

**Complete-prototype requirement.** B2/B3 uses protected bench power, but the complete camera must operate from the grip battery and provide charging.

- Support in-camera USB-C PD charging and operation from suitable external
  power with safe source selection and protected power-path management.
- Retain battery protection under all supported operating sources.
- Provide charging of a removed pack where practical.
- Charging current and PD budget follow actual pack, thermal, and camera
  load requirements; they are not inferred from the IC's maximum rating.

**Candidates:** [charging and USB-C PD](ABBE_Component_Candidates.md#charging-and-usb-c-pd).

### Grip battery and compartment

| Part | Requirements |
| --- | --- |
| Pack | Interchangeable rechargeable professional Li-ion assembly with robust state/temperature/identity reporting appropriate to the selected BMS. |
| Compartment | Keying, contact alignment, partial-insertion resistance, contact-wear allowance, safe retention/ejection, swelling allowance, and service access. |
| Door / grip skin | Non-load-bearing closure, ergonomics, and sealing. |
| Contacts / BMS | Defined electrical limits, protection interaction, monitoring, and assembly test. |
| Power removal | Explicit state-preservation and hold-up/hot-swap behavior if provided; removability alone promises none of these. |

A 2S pack around 7.2–7.4 V nominal is the study starting point. Cell
count, chemistry, capacity, connector, peak-current capacity, charge
rate, and runtime remain open until measurements establish them.
645 and 67 may use different capacities/actuator budgets while sharing
the power principles.

**Candidates:** [battery construction](ABBE_Component_Candidates.md#battery-construction)
and [pack monitoring](ABBE_Component_Candidates.md#pack-monitoring-and-protection).

## 8. Structure and manufacture

### Chassis and load paths

**Baseline:** format-specific precision CNC-machined 6061-T6 aluminum
primary chassis with an integral structural right-hand grip.

| Integrated reference / structure | Purpose |
| --- | --- |
| Lens-mount bulkhead | Carry native/adapted lens loads into primary chassis. |
| Mirror / shutter references | Maintain alignment and mechanism clearances. |
| Film gate / plane datums | Establish photographic plane and transport relationship. |
| Relay / CMOS references | Maintain calibrated viewing relationship. |
| Tripod support | Carry camera/lens loads through the primary structure. |
| Grip backbone | Carry full camera/heavy-lens weight in the photographer's hand. |
| Module interfaces | Locate and retain electronics and calibrated assemblies. |

Lens mount → chassis → handgrip and lens mount → chassis → tripod are
deliberate continuous load paths. Cosmetic panels, battery doors, and
grip skins do not carry primary lens loads or establish optical alignment.

- Use 7075 or another material only when analysis/testing justifies it.
- Local steel or wear-resistant inserts are acceptable where appropriate.
- Released drawings/inspection plans define lens, film plane, shutter,
  mirror pivots/stops, relay/CMOS, transport, tripod, grip, and module
  datums. Cosmetic-panel datums cannot establish precision relationships.

### Integral grip manufacture

- Backbone is continuous with chassis; removable battery is inside it.
- Use practical CNC access to the battery cavity.
- Open-sided structural pockets may be closed with nonstructural covers.
- Replaceable skins provide feel, sealing, and service without changing
  the primary load path.

### CNC and volume economics

The user-reported low-volume study establishes CNC aluminum as the
current economic baseline for fewer than roughly 300 initial bodies.
Machining integrates structural support and tripod features while
avoiding initial magnesium mold/tooling investment.

| Route | Current status | Decision evidence |
| --- | --- | --- |
| Billet CNC aluminum | Prototype / early production baseline. | Machining setups, inspection, finishing, scrap, revision, and assembly cost. |
| Near-net aluminum or magnesium + CNC datums | Later higher-volume option. | Actual demand, supplier quotations, tooling, qualification, finishing, scrap, and revision economics. |
| Investment / other low-tooling casting or hybrid structures | Later study. | Demonstrated total-program benefit against CNC baseline. |

Do not assume high-pressure die-casting tooling is necessary to build a
professional body. Preserve a path to later manufacture without making
casting a launch prerequisite.

### Design for machining, assembly, and service

- Favor practical cutter reach, accessible setups, inspectable datums,
  sensible wall transitions, serviceable fasteners, and harness space.
- Avoid complex undercuts, thin inaccessible pockets, and extreme packing
  just to save the last cubic millimeter.
- Optical correctness, stiffness, film flatness, ergonomics, sealing,
  service, and manufacture take priority over arbitrary miniaturization.
- Keep the camera's known lower processing burden in packaging studies;
  validate actual temperature and load before eliminating thermal paths.

### Exterior panels and RF

| Element | Allowed materials / requirements |
| --- | --- |
| Replaceable cosmetic panels | Aluminum, magnesium, reinforced polymer, or suitable alternatives; decoupled from optical alignment. |
| Closures | Gaskets, seals, fasteners, port doors, grip skins, display protection, markings, and any later speaker/microphone openings. |
| Service access | Preserve access to critical fasteners, calibration points, and inspection surfaces. |
| Wireless enclosure | Co-design antenna, ground reference, harness, and enclosure; consider an RF-transparent nonstructural upper/viewfinder panel or window. |

Aluminum attenuates radio signals. Do not rely on accidental leakage from
a closed metal body. RF provisions must retain durability, light sealing,
weather resistance, serviceability, and cosmetic quality.

**Open targets:** ingress, drop, vibration, corrosion, UV, cosmetic wear,
and operating environment.

**Candidates:** [panels and RF window](ABBE_Component_Candidates.md#panels-and-rf-window).

## 9. Lens platform

### Mount assembly

| Mechanical elements | Electrical / control elements |
| --- | --- |
| Bayonet/locking geometry, flange/register datum, anti-rotation/load features, release mechanism, wear inserts where justified, and environmental/light seal. | Contacts, lens-present/lock sensing where required, identification, AF, aperture control, metadata, and version negotiation. |

- Carry native and approved adapted-lens loads through the chassis.
- Define mount relationship to mirror, shutter, and film plane.
- Validate contact current/ESD protection, mating life, contamination
  tolerance, protocol compatibility, and failure behavior.
- Final throat/register geometry remains open until native optics,
  mirror sweep/rear-element clearance, and shutter packaging are proven.
- Adapters have their own load, aperture/electrical, metadata, and
  qualification definitions. Legacy compatibility cannot compromise
  native optics or mount structure.
- Body focal-plane shutter is the launch baseline; possible future leaf
  shutters are an interoperability study.

**Candidates:** [mount and adapter approaches](ABBE_Component_Candidates.md#mount-and-adapter-approaches).

### Native-lens identity and calibration

| Data group | Versioned nonvolatile lens information |
| --- | --- |
| Identity | Model, serial, firmware, protocol version, and supported capabilities. |
| Optical | Nominal/calibrated focal length, maximum aperture, transmission where measured. |
| Aperture | Iris/aperture calibration curve and limits. |
| Focus | Focus-position/distance mapping and lens-specific AF correction. |
| Future exposure features | Shutter capability where implemented. |

Photographers work in conventional f-number/exposure terms while internal
algorithms use calibrated values. No permanent splitter exists that
requires a change in aperture semantics.

### Ecosystem stewardship

- Retain control of initial lens designs and mount definition sufficient
  to avoid dependency on a single contract manufacturer.
- Where practical, own or hold unrestricted rights to optical
  prescriptions, mechanical designs, firmware, calibration methods,
  tooling, and manufacturing documentation.
- Qualified optical manufacture may be outsourced; system definition and
  service knowledge stay with ABBE/Alpenlogic.
- Third-party mount access is a later ecosystem decision, preserving
  protocol compatibility, electrical safety, calibration integrity, and
  accurate identification of supported behavior.

## 10. Film data and connectivity

### Shared firmware scope

Transport, shutter, mirror, power, diagnostics, recovery, film profiles,
exposure prediction, display behavior, and metadata are common firmware
services. Product identity and calibration supply format parameters.

### Persistent data objects

| Object | Required content / behavior |
| --- | --- |
| Film Profile | Manufacturer, stock, box ISO, process, negative/positive, color/monochrome, reciprocity data where validated, exposure notes, profile ID, user notes. Data-driven installed library and user creation/editing; no firmware release needed for new profiles. |
| Roll Record | Persistent ID, profile link, box ISO, selected EI, load/unload time, expected/recorded frame count, development intent, and notes. Created when loading film. |
| Frame Record | Created for each exposure; retain the capture fields listed below and camera/lens firmware or calibration identities needed to interpret them. |
| Optional external input | Paired-device GPS and external-meter information with provenance. |
| Development intent | Normal/push/pull/custom workflow note; does not redefine stock. |

Unavailable passive-lens values remain unknown rather than fabricated.

**Frame Record capture fields:**

- Roll/frame IDs, capture time, film/profile identity, box ISO, and EI.
- Lens identity, focal length, working aperture, shutter duration,
  exposure compensation, and metering mode.
- Focus/AF information when available, flash state, and applicable
  long-exposure/reciprocity information.
- Camera/lens firmware and calibration identities as needed to interpret
  the record; optional external inputs retain their provenance.

### Digital Contact Sheet

A modest viewing-CMOS reference connects frame identity, composition, and
settings to the future developed film.

| User mode | Output behavior |
| --- | --- |
| Off | Disable the optional contact-sheet feature; preserve essential transport/roll state. |
| Metadata Only | Retain the photographic metadata without preview imagery. |
| Preview + Metadata | Associate a small reference image with the frame record. |

This workflow does not require photographic RAW, high-resolution digital
stills, or elaborate playback editing.

**Timing detail to validate:** capture the reference while the viewing
path is available and associate its timestamp with the film exposure.
If it precedes mirror-up exposure, label that relationship rather than
promise identical subject motion, flash, or chemical rendering.

### Open metadata and FieldLight handoff

- Export documented roll manifests and frame records/previews.
- Basic metadata must be readable without proprietary software.
- Use standard EXIF/XMP fields where available and documented extensions/
  sidecars for stock, box ISO, EI, roll/frame ID, development intent,
  and reciprocity.
- FieldLight is a downstream integration candidate: associate scans with
  Roll/Frame IDs and restore camera metadata to scan or sidecar.
- Keep the interchange format open; camera operation cannot depend on
  FieldLight or a companion application.

### Film-edge identification study

Investigate a compact human- and/or machine-readable Roll/Frame ID
outside the image area. A safe optical/LED or equivalent writer requires
real-film evaluation for fogging, processing, archival behavior, scanning,
and reliability. It is not a launch requirement.

### Connectivity and external systems

| Candidate service | Architectural boundary |
| --- | --- |
| Metadata / companion synchronization | Documented interchange; practical standalone operation. |
| Firmware / film-profile updates | Defined update and compatibility path. |
| Phone-assisted GPS | Optional provenance-bearing input. |
| External incident/spot meters | Conventional exposure terms; no proprietary conversion. |
| Compatible flash systems | Lighting control separate from exposure-measurement service. |

**Candidates:** [wireless modules](ABBE_Component_Candidates.md#wireless-modules).

## 11. Verification and decisions

### Staged prototype evidence

B2/B3 requires interface qualification, screen-derived focus agreement,
EVF usability, mirror clearance/repeatability, shutter timing/light sealing
and single-MCU fault safety. Retain test traces and revisions. The
complete prototype additionally proves actual automatic film loading/
spacing, light-tight handheld enclosure, unplugged battery operation,
charging, rear controls/UI, wireless transfer and installed shutter
performance. No evidence is implied by populated parts or cash allowances.

### Deferred product and service evidence

The following matrix preserves later camera acceptance needs; it is not a
certification/production budget for the bench.

| Assembly | Acceptance / calibration focus |
| --- | --- |
| Chassis / mount | Register, load paths, precision datums, structural and tripod/grip behavior. |
| Mirror / shutter / gate | Swept clearance, repeatability, timing, film plane/flatness, light sealing, and replacement. |
| Relay / CMOS | Film-plane focus correspondence, image mapping, lens/aperture behavior, temperature drift. |
| EVF / rear display | Apparent view, diopter, latency, overlays, outdoors/low light, power, and service. |
| Controls | Function, tactile targets, life, sealing, and fault behavior. |
| Transport | Travel/tension, real film/backing paper, slip/stall and interruption recovery. |
| Power | Peaks, stalls, rail isolation, charging, thermal/protection behavior, state preservation. |
| Lens / communications | Identity, aperture/focus calibration, protocol and electrical compatibility. |

Fixtures, targets, gauges, software, diagnostics, and end-of-line tests
are part of the product architecture. Design them with the assembly they
verify. A design that cannot be measured, calibrated, or serviced at
intended volume is not production-ready.

### Open decisions

| Area | Still to establish |
| --- | --- |
| Sensor / pipeline | Low-quantity access, screen-grain rejection, sensor/bridge/MCU/display mode compatibility, fixed relay and measured latency. |
| EVF / rear UI | Panel, eyepiece, diopter range, overlays, touch, refresh/color, power, and accessibility targets. |
| Mechanisms | Motor, transmission, sensing, gate/pressure plate, mirror actuation, shutter speed/sync/life, and recovery limits. |
| Battery / charging | Pack geometry, cell/capacity/current, connector, runtime, charge rate, thermal limits, removed-pack charging, hold-up behavior. |
| Mount / lenses | Register/throat, protocol details, contacts, native optics, and adapter compatibility. |
| Manufacturing | In-house CNC/print feasibility, controlled drawings/datums, tolerance checks, actual material orders and reusable fixtures; later finish/service planning. |
| Reliability / environment | Measurable life, operating range, sealing, vibration/drop/corrosion/UV requirements. |
| Data / updates | Schemas, storage budgets/endurance, time synchronization, update/recovery strategy, and external-service contracts. |

The [component shortlist](ABBE_Component_Candidates.md) records preferred
investigation order and evidence gaps. Selection follows the requirements
and measured system behavior; the list is not a released BOM.

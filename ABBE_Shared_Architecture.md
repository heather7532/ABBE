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
| [Shutter design](shutter.md) | Custom VCA 645 shutter, timing, vibration, shutdown energy, 2 fps and format derivatives. |
| [Mirror design](mirror.md) | Preferred primary-mirror VCA study, damping, optical registration and cycle verification. |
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
- Raw 6061-T6, simple hardware, owner-led fabrication and feasible
  2–4-layer boards remain the reference material basis. Printed bench
  fixtures/body mock-ups precede CNC ownership; selected outsourced
  precision machining is allowed and requires separate actual quotations.
  No mass-production tooling,
  certification campaign or outsourced yield framework is included.
- Shutter full-aperture/speed/sync targets require actual installed tests.
  Owner direction, October 10, 2026: design our own shutter from the
  ground up under [shutter.md](shutter.md), superseding donor-first and
  complete-module procurement. Owner refinement selects direct VCA shutter
  drive and prefers VCA mirror actuation for vibration control, superseding
  exposure springs, release sears and separate cocking/return drives.
  [mirror.md](mirror.md)
  defines the mirror mechanism. Target 2 fps for the complete short-exposure
  cycle, including real film advance, reset and returning live view.
  Owner refinement, October 11, 2026 sets the 645 study endpoint at
  1/4000 s and normal flash sync at 1/125 s, matching the historical
  Contax 645 benchmark. These supersede 1/2000 s and the 1/60 sync goal/
  1/30 fallback; slower settings remain development checkpoints, not
  accepted lower product objectives. Qualify each larger-format derivative
  independently. Favor measured durability/opacity over minimum blade
  thickness; neither material nor thickness is selected.

Native lenses, powered adapters, gaze/subject recognition and commercial
lifetime/environmental qualifications remain separate. M and stopped-down
Av are available on a passive lens; Tv/P require qualified aperture
control. Other functions must fit the one-MCU budget or return for owner
review—older compute assumptions are not grandfathered in.

This scope expansion retains the single-MCU/screen-reading reset and
supersedes bench-only costing. It establishes no validated hardware or
firmware performance.

**Owner investment staging — October 10, 2026:** resolve interface, optical,
software and packaging risks with printed fixtures/mock-ups and necessary
bench tools first. Buy selected precision parts from a shop when measured
requirements demand them; defer eventual in-house CNC ownership. This
supersedes a full-workshop-upfront assumption, not the complete-camera
target or CNC 6061-T6 structural baseline. Shop handoff uses controlled
models/drawings; NC code requires the shop's approved machine/postprocessor,
tooling, workholding and inspection setup. See [staged workshop and handoff](build.md#staged-equipment-policy).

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
| Opaque reflex mirror | Substrate/mount, pivots/bearings, VCA/current driver, angle feedback, endpoint retention, stops, damping and light control; compare side rotary drive with floor-mounted VCA/linkage for 645. | Repeatable down-position viewing geometry; full up-position clearance; measured vibration/settling and service/calibration under [mirror.md](mirror.md). Fixed pivot first; actual inertia, actuator and fit remain open. |
| Focal-plane shutter | Custom two-curtain VCA study, two independent current drivers, guided packs, position feedback, retention, isolated emergency-energy store/safety override and seals. | Controlled references to film plane/mount; verified timing/coverage, power-loss closure, 2 fps cycle and replacement procedure under [shutter.md](shutter.md). Curtain construction and achieved performance remain open. |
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
| Long-exposure brightness preview / guidance | Project measured scene illumination over the selected exposure time and render estimated exposure brightness in the EVF. Show metered time, profile reciprocity-adjusted recommendation, and photographer-selected time separately. | Assume steady illumination; selection remains with photographer. Identify profile/confidence assumptions and uncertainty from chemistry or scene change. |
| Critical-exposure sequence | Raise mirror and allow settling before shutter opens. | Controlled acceleration/deceleration and vibration-sensor timing are studies; they do not replace structural stiffness, tripod technique, or measured mirror/shutter behavior. |

Native-lens calibration can refine internal exposure values while keeping
normal photographic semantics. M / Av / Tv / P remain defined in
[section 2](#2-shooting-and-exposure-modes).

### Long-exposure brightness preview

**Owner clarification — October 10, 2026:** provide a preview of estimated
exposure brightness so the photographer can judge whether the selected
duration will render the scene as intended. This defines the visual scope
of long-exposure prediction; it does not require motion accumulation,
blur/light-trail prediction, or storing an exposure-length image sequence.

**Required behavior:** while the mirror is down, reuse the viewing CMOS
and its metering data. Estimate scene illumination from short sensor
integrations with known duration and gain, then project it over the
photographer-selected film exposure, assuming illumination remains steady.
For example, a corrected linear 100 ms signal multiplied by 30, or a
200 ms signal multiplied by 15, estimates the corresponding three-second
integrated signal. These are examples, not fixed sensor modes or rates;
the camera need not wait three seconds to present the estimate.

Convert that projection through the calibrated viewing-to-film exposure
relationship, selected EI and applicable film/profile response into EVF
image brightness. Changing selected duration must change the preview;
automatic viewing-sensor gain must not normalize away underexposure.
Include reciprocity effects where supported by validated profile data;
otherwise identify the estimate as uncorrected/uncertain. Preserve the
separate metered, recommended and selected times and explicit Low-Light
Assist behavior.

**Implementation hypothesis:** use the current image with exposure scaling
and a bounded response lookup table, optionally smoothing recent metering
statistics. No full-color temporal accumulator or sequence buffer is
required. Work from linearized, black-level-corrected measurements with
known sensor gain and integration time, before display gamma/tone mapping.
Calibrate screen/relay transmission, field shading and any difference
between viewing and exposure aperture. Sensor charge is a measurement
proxy, not film density or a guarantee of the developed/scanned appearance.
Manufacturer context: [gain changes output brightness](https://docs.baslerweb.com/gain)
and [gamma changes pixel-value mapping](https://docs.baslerweb.com/gamma).

#### First-order projection equations

These equations define the steady-light estimation model, not a validated
sensor calibration or film-rendering prescription. Use a pixel or metering
region `p` and sample `k`, with the following quantities:

| Symbol | Meaning / units |
| --- | --- |
| `D[p,k]` | Linearized sensor output, digital counts, before display gamma/tone mapping. |
| `B[p,k]` | Calibrated black/dark offset in the same output-count domain, for the actual gain, integration and temperature. |
| `g[k]` | Calibrated total multiplicative sensor/output gain relative to the reference; dimensionless linear factor, not a dB value. |
| `tau[k]` | Actual sensor integration duration, seconds. |
| `K[p]` | Viewing-to-film photometric calibration, including screen/relay transmission and field shading; lux per gain-normalized count/second. Spectral/film-response limitations must be characterized. |
| `a[k]` | Calibrated exposure-aperture versus viewing-aperture illumination ratio; dimensionless. Use 1 when the aperture is unchanged. |
| `T` | Photographer-selected film exposure duration, seconds. |
| `E_hat[p,k]` | Estimated illumination at the film plane during exposure, lux. |
| `H_hat[p]` | Projected film exposure, lux-seconds. |

$$
\begin{aligned}
q_{p,k} &= \frac{D_{p,k} - B_{p,k}}{g_k} \\
\widehat{E}_{p,k} &= \frac{K_p\,a_k\,q_{p,k}}{\tau_k} \\
\widehat{H}_p &= \widehat{E}_{p,k}\,T
              = K_p\,a_k\,q_{p,k}\,\frac{T}{\tau_k} \\
\mathrm{EVF}_p &= \operatorname{DisplayMap}\!\left(
  \operatorname{FilmResponse}\!\left(
    \widehat{H}_p, T, \mathrm{EI}, \mathrm{film\_profile}
  \right)
\right)
\end{aligned}
$$

```text
q[p,k]     = (D[p,k] - B[p,k]) / g[k]
E_hat[p,k] = K[p] * a[k] * q[p,k] / tau[k]
H_hat[p]   = E_hat[p,k] * T
           = K[p] * a[k] * q[p,k] * (T / tau[k])

EVF[p] = DisplayMap(FilmResponse(H_hat[p], T, EI, film_profile))
```

The grey box above is the plain-text version of the LaTeX equations.

`FilmResponse` is a calibrated/qualified profile mapping or explicitly
identified generic exposure rendition; it incorporates reciprocity where
supported. `DisplayMap` provides the fixed rendering/tone/gamma convention
for the preview, without automatically normalizing every exposure to the
same brightness. Neither function is established by the linear sensor
equation, and no universal reciprocity curve is assumed. Film ISO/EI does
not change physical `H_hat`; EI affects metering and the response/rendering
reference. Unknown profile/process behavior limits the appearance claim.

For `T = 3 s`, `T / tau = 30` at `tau = 0.100 s`, or 15 at
`tau = 0.200 s`. Doubling `T` doubles projected physical exposure under
steady light (one stop); displayed brightness need not double after film
response, reciprocity and display mapping. Where aperture changes, the
first-order f-number estimate is `a = (N_view / N_exposure)^2`; actual
transmission/aperture behavior must be calibrated. An unknown aperture
change cannot be treated as a known ratio on a passive lens.

If recent metering statistics are smoothed, normalize each sample for its
own gain, duration and aperture before averaging valid measurements:

$$
\begin{aligned}
\widehat{E}_{\mathrm{smoothed},\mathrm{region}}
  &= \frac{\sum_k w_k\,\widehat{E}_{\mathrm{region},k}}
           {\sum_k w_k} \\
\widehat{H}_{\mathrm{region}}
  &= \widehat{E}_{\mathrm{smoothed},\mathrm{region}}\,T
\end{aligned}
$$

```text
E_smoothed[region] = sum(w[k] * E_hat[region,k]) / sum(w[k])
H_hat[region]      = E_smoothed[region] * T
```

The grey box above is the plain-text version of the LaTeX equations.

Weights are nonnegative and their valid-sample sum must be positive.
This optional bounded regional estimator does not require storing or
averaging full image sequences. Render the current spatial image with its
own calibrated normalization; regional statistics alone cannot reconstruct
per-pixel scene detail. Reject/flag clipped, noise-dominated, stale or
uncalibrated samples; multiplying them cannot recover missing information.

#### Required integration-duration and sampling-frequency study

**Open engineering study:** determine a measured acquisition and preview
policy before freezing sensor modes or promising preview responsiveness.
Integration duration, sample cadence, metering smoothing and EVF refresh
are separate quantities:

$$
\begin{aligned}
\Delta_{\mathrm{sample},k}
  &= \mathrm{start\_time}_{k+1} - \mathrm{start\_time}_k \\
f_{\mathrm{sample},k} &= \frac{1}{\Delta_{\mathrm{sample},k}}
\end{aligned}
$$

```text
delta_sample[k] = start_time[k+1] - start_time[k]
f_sample[k]     = 1 / delta_sample[k]
```

The grey box above is the plain-text version of the LaTeX equations.

A 100 ms integration is not automatically a 10 Hz sample stream; readout,
dead time and the sensor's documented overlap/rolling-shutter behavior
also constrain cadence. EVF panel refresh may repeat the latest image;
it does not create fresh measurements. Track measurement age and actual
integration/readout/display timestamps. Source context:
[effective exposure duration](https://docs.baslerweb.com/exposure-time).

| Study variable | Investigation / evidence |
| --- | --- |
| Integration and sample cadence | Begin with supported combinations spanning illustrative 10, 20, 50, 100 and 200 ms integrations and 2, 5, 10, 20 and 30 Hz acquisition. These are test candidates, not required modes; discard incompatible combinations and extend the range if low-light evidence requires it. |
| Signal quality and calibration | Bright through dim steady scenes, multiple gains/apertures, field positions, temperature and selected film durations including 3 s. Measure exposure-estimate bias/error in stops, repeatability, clipping and minimum usable signal. Verify against an independent calibrated meter/film-plane reference, then representative real-film results. |
| Temporal behavior | Apply measured illumination steps/ramps and change selected exposure time. Record first useful estimate, sample age, settling time, preview jitter and stale/unavailable behavior. A duration-only setting change should reuse the current valid measurement, rather than wait a full selected film exposure. |
| Lighting variation / aliasing | Test stable sources, mains-related flicker under 50/60 Hz supply, PWM LED sources and mixed lighting at different sampling phases. Measure bias and visible oscillation; faster sampling alone is not an anti-flicker guarantee. See [manufacturer anti-flicker context](https://docs.baslerweb.com/auto-function-profile). |
| Smoothing policy | Compare unsmoothed measurements with bounded regional windows/weights. Measure stability versus response delay, reject invalid inputs and clear obsolete statistics on incompatible scene/settings changes. Do not introduce full-color temporal accumulation. |
| Viewing and camera load | Measure usable live-view/focus cadence, acquisition-to-EVF latency, CPU/RAM/DMA bandwidth and power with preview, peaking, UI and safety paths together. Test timer/interlock margin and fault shutdown under worst-case load. |

Before choosing a default or adaptive policy, set acceptance bounds for
exposure error, confidence floor, visible jitter, response/settling time,
measurement age, minimum useful viewing cadence and compute/power margin.
Those numerical bounds remain open requirements, not measured results.
Select the lowest-cost policy that meets them, including low-light/flicker
fallbacks and explicit low-confidence behavior. Retain exact sensor modes,
timestamps, gain/offset calibration, raw statistics and load traces in a
revisioned study report, for example
`ABBE_645_Exposure_Preview_Sampling_Study_r01.md`. No sample frequency or
integration duration is selected or qualified by this specification.

**Validation still required:** demonstrate the preview against calibrated
metering and real-film exposures across selected durations, EI, supported
apertures and profiles. Check clipping, low-signal noise, illumination
changes and gain transitions; show low confidence/unavailability when the
input cannot support the estimate. Measure sample/update latency and the
incremental MCU/RAM/DMA load alongside focus, UI and safe shutter timing.
Once the mirror rises, the sensor loses the scene: this remains a
pre-exposure projection, not ongoing monitoring of the film exposure.

## 6. Film transport

### Path and roll behavior

**Latest 645 owner refinement, October 11, 2026:** use portrait framing,
41.5 mm horizontal × 56 mm vertical, superseding the earlier landscape
instruction. Select left supply → gate → right take-up. Each frame
advances 41.5 mm plus qualified spacing; retain the 15–16-frame target
subject to real-film start/path/end and spacing tests. The left/right
sequence below is now the 645 baseline. The 67 study is unaffected.

Supply spool → entry guides/light control → film gate → exit guides →
take-up spool.

- Automatic spool-to-spool 120 transport using industry-standard 120 spools.
- Guided loading and initial-frame positioning.
- Electronic frame count, accurate format spacing, end-of-roll detection,
  and defined final winding/completion state.
- Measure actual film/backing-paper movement rather than assume distance
  from take-up motor revolutions; changing roll radius matters.

The camera is supplied with one empty standard 120 take-up spool. With the
back open and viewed from the rear, the supply spool is on the left and
the take-up spool is on the right. The normal loading cycle is:

1. Load a fresh 120 roll on the left and thread its backing-paper leader
   onto the empty take-up spool on the right. The included spool receives
   the first roll.
2. Advance each frame automatically. After the final exposure, complete
   winding the remaining film/backing paper onto the right-hand spool.
3. Remove and secure the completed roll. Move the now-empty left-hand
   supply spool to the right-hand take-up position, then load a fresh roll
   on the left and repeat.

### Transport assembly breakdown

| Subassembly | Included elements / requirements |
| --- | --- |
| Spool supports | Industry-standard 120 supply/take-up spool seats, retention/latches, spool/backing-paper envelope, loading ergonomics, and light sealing; include one empty take-up spool with the camera. |
| Film path | Guides, rollers, traction/capstan if used, gate interface, tension path, and light traps; prevent scratches, skew, curl instability, and stray light. |
| Wind motor | Motor, reduction/transmission, coupling/clutch/compliance if justified, mounting datum, current interface, thermal path, and service replacement. |
| Motion sensing | Prefer guide-roller measurement of real linear travel; encoder and relevant tension/current/door/latch/spool/end-of-roll sensing. |
| Calibration | Frame distance/spacing, acceleration/deceleration, tension, slip limits, stall detection, position uncertainty, and recovery. |

Qualified spool/roller components, sensing, and motor-control interfaces
should be common. Motor torque, gearing, geometry, and calibration may
differ by format. Magnetic encoding remains a candidate technology.

For 645, compare mechanical rotating seats/bearings, a keyed take-up
insert, retractable spring-loaded loading seats and positive manual
cam/lever latches. Retention holds the spool axially without stopping
rotation. Supply tension may be passive; take-up receives the wind motor.
Guide rollers rotate on captive bearings. Loading springs do not restore
spring-driven shutter/mirror exposure. Owner-measured Pentax cavities are
26 mm diameter × 69.56 mm axial; qualify films/spools and model seats,
plunger/lock travel and coupling separately from this comparison cavity.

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
stalls, interrupted movement, representative standard 120 spools, and
repeated loading/unloading with supply-to-take-up spool transfer.

The compact 645 body study should shorten unnecessary film routing and
reduce avoidable guide contacts/bends. Spool spacing does not determine
the advance per frame: portrait 645 moves 41.5 mm plus spacing with
left/right feed. Reduced power/wear is a hypothesis requiring measured tension,
guide/bearing friction, energy per advance and scratch/endurance results.
The r05 portrait/lateral comparison supersedes r04 landscape; earlier
r03 geometry is historical rather than restored wholesale.
[The 645 product study](ABBE_645_Product_Spec.md#body-shape-and-preliminary-dimensions)
records the selected route and unqualified count/spacing. Do not release
film-path CAD from the concept diagram or treat nominal pitch as measured.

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
| Processing | Contrast, peaking, minimal overlays, exposure-brightness scaling/profile lookup and any required Bayer/color conversion must fit the measured MCU budget. No exposure-length image accumulation is required. |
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

### Film-safe low-power shutdown

Owner direction, October 10, 2026: close the body shutter before usable
power runs out and retain gate coverage without continuous power. Start
with 3% indicated battery charge reserved for shutdown as an unvalidated
policy, increasing it when measured closure/persistence energy, voltage
sag, temperature, aging or gauge uncertainty requires. Admit an exposure
only with adequate completion plus safe-stop energy and peak-current
margin; supervise long exposures/Bulb continuously. Inhibit further
capture/advance/reset at the shutdown threshold, close/verify, record
state and shed loads. An interrupted exposure remains explicitly uncertain.

Independent undervoltage/watchdog closure and mechanical retention must
protect against abrupt battery removal or protection cutoff as defined in
[shutter.md](shutter.md#battery-reserve-and-film-safe-shutdown). An
isolated electrical closing-energy store and hardwired/analog driver
override must support VCA closure plus sensing/state persistence after
pack removal. Size and monitor that store; inhibit opening if it is not
ready. Simply removing coil current does not close a VCA shutter.
Reserved pack charge cannot supply energy after disconnection. A physical jam can prevent
closure and must remain a reported fault. These provisions use the same
camera MCU and required power protection; they do not add a compute tier.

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

Owner refinement, October 10–11, 2026: the 645 must preserve useful finger
space between the central forward projection and integrated right grip,
including large-hand/glove use and actual lens-collar envelopes. Its
30/35/40 mm channel comparisons and latest **sub-178 mm width objective**
are format-specific. The r05 portrait/lateral outer study is 175 × 140 × 90 mm with a
40 mm rear body, excluding mount ring/lens/eyecup; compare 85/90/95 mm
depths. It supersedes the 220/205 mm body blocks as packaging direction,
not demonstrated fit. The 33 mm right-grip / 23 mm clearance comparison and 26 mm roll cavities
require actual mirror/shutter/pack/film-path and hand-fit work. The left
support is now an integral 12 mm-wide × 5 mm-forward bump with texture
or rubber coating, within the body width; it supersedes the optional
15 mm outboard support. These are mock-up studies in
[the 645 product spec](ABBE_645_Product_Spec.md#professional-grip-and-battery),
not a common-body dimension, proved pack/film-path fit, validated hand-fit
limit or drop rating.

For the 645, owner directs using the floor space: first place the geared
rotary film motor below the take-up spool and compare central-floor mirror
VCA/linkage against side rotary actuation. Shutter drivers and isolated
closing-energy hardware need separate rear-floor regions. Preserve tripod
load paths, film/gate keep-outs, wiring, thermal and service clearances;
no actuator dimensions or shared-volume fit are established. Relocation
alone does not reduce the rear spool span. A narrower, taller shutter
comparison is documented in the product and mechanism specifications;
it has not replaced the current 175 mm outer-width study.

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
- Body focal-plane shutter remains the baseline. Owner direction,
  October 10, 2026: design optional interoperability with native
  leaf-shutter lenses now for higher qualified flash-sync speeds.
  This supersedes deferring the interface; a physical leaf-shutter lens
  remains a separately costed optional lens program.

**Candidates:** [mount and adapter approaches](ABBE_Component_Candidates.md#mount-and-adapter-approaches).

### Film-safe lens removal

Sense lens/adapter release before unlocking, inhibit exposure and confirm
body-shutter coverage before allowing removal. Keep the shutter covered
with an empty/unlocked mount, including an unpowered body. A positive
mechanical unlock constraint or equivalent interlock is required for
passive adapters as well as native lenses; actual geometry remains open.
Unknown closure keeps the mount locked pending fault/service recovery.
Approved adapters must also protect any independent lens-side release;
the body mount interlock alone cannot guard removal at a legacy bayonet.
Removal during exposure aborts and records that frame as interrupted/
uncertain. Lens absence detected after removal, a leaf shutter or the
mirror alone cannot provide this protection. See
[shutter.md](shutter.md#lens-removal-interlock) for sequencing and tests.

### Native-lens identity and calibration

| Data group | Versioned nonvolatile lens information |
| --- | --- |
| Identity | Model, serial, firmware, protocol version, and supported capabilities. |
| Optical | Nominal/calibrated focal length, maximum aperture, transmission where measured. |
| Aperture | Iris/aperture calibration curve and limits. |
| Focus | Focus-position/distance mapping and lens-specific AF correction. |
| Shutter capability | Focal-plane/leaf mode support, shutter state, duration limits, calibrated leaf-sync window versus aperture, trigger timing and versioned fault/abort behavior where implemented. |

Photographers work in conventional f-number/exposure terms while internal
algorithms use calibrated values. No permanent splitter exists that
requires a change in aperture semantics.

### Optional leaf-shutter interoperability

Reserve a body fully-open state and deterministic native-lens shutter/
flash interface under [shutter.md](shutter.md#optional-leaf-shutter-lens-mode).
Close/confirm the leaf before opening the body shutter; use the leaf to
time exposure; confirm body closure before reopening the leaf for viewing.
Body closing protection and the single-MCU authority remain active.

645 focal-plane sync has a 1/125 s design target; qualify 1/30 and 1/60 s
as development checkpoints first. Curtain traversal and the measured
flash window determine the achieved limit; missed targets remain explicit.
Other formats retain separate performance studies and qualification.
Leaf mode offers higher sync only within the qualified lens/flash range.
Detect actual capability, expose supported mode/limits in the EVF and
record the selected shutter mode in frame metadata. No silent mode/speed
substitution follows a fault or missing capability. Validate its cycle
overhead independently; leaf-mode 2 fps is not inherited from the body
focal-plane timing budget.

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

Owner-corrected shutter endurance target is 100,000–150,000 cycles.
This is a professional product design objective, not an achieved life
claim. Define test conditions, sample/failure basis and service intervals
under [shutter.md](shutter.md#endurance-target-and-qualification)
before adopting or publishing a final rating. Commercial qualification
remains separate from prototype material cash.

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
| Mechanisms | Custom VCA shutter and preferred VCA primary mirror under shutter.md/mirror.md: bounded current/feedback, active braking, covered return, isolated shutdown energy, measured timing/registration and complete 2 fps; actuator sizing, geometry/materials, lifetime and recovery limits remain open. |
| Battery / charging | Pack geometry, cell/capacity/current, connector, runtime, charge rate, thermal limits, removed-pack charging, hold-up behavior. |
| Mount / lenses | Register/throat, protocol details, contacts, native optics, and adapter compatibility. |
| Manufacturing | In-house CNC/print feasibility, controlled drawings/datums, tolerance checks, actual material orders and reusable fixtures; later finish/service planning. |
| Reliability / environment | Measurable life, operating range, sealing, vibration/drop/corrosion/UV requirements. |
| Data / updates | Schemas, storage budgets/endurance, time synchronization, update/recovery strategy, and external-service contracts. |

The [component shortlist](ABBE_Component_Candidates.md) records preferred
investigation order and evidence gaps. Selection follows the requirements
and measured system behavior; the list is not a released BOM.

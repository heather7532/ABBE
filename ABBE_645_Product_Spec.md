# ABBE 645 Product Specification

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

Revision r07 — portrait frame, lateral film route and floor-layout study, GA645i shape reference and retained performance targets, October 11, 2026.
Status: proposed product requirements and packaging studies. No complete
camera, released CAD, qualified BOM or measured product ratings exist yet.

## Product definition

ABBE 645 is a newly designed professional 120-film camera with a reflex
viewing path, electronic viewfinder, automatic transport and modern
photographic assistance. **Film captures the final photograph.** CMOS,
computation and displays help the photographer compose, focus, meter,
choose exposure and retain a record of each frame.

Latest owner direction, October 11, 2026: the negative is **portrait:
approximately 41.5 mm horizontal × 56 mm vertical** with the camera held
normally. This supersedes the earlier landscape instruction. Use
**left supply → film gate → right take-up**, advancing 41.5 mm plus
qualified spacing, with a target of **15–16 exposures per 120 roll**.
Exact spacing/count still requires real-film validation. The camera is intended
for deliberate professional photography with dependable operation,
direct controls and a comfortable grip, rather than extreme frame rate.
Professional body positioning is **above USD $2,000 before lenses**, with
an owner-proposed target of **approximately USD $3,000 for the body**
(October 11, 2026). This is a price-positioning hypothesis, not a quoted
selling price, established manufacturing margin or validated sales forecast.
Compare the total usable system price, including lens/adapter, when assessing
alternatives. Prototype material allowances do not establish production
costs, assembly/calibration effort, warranty/service costs or channel margin.

645 is first because its smaller mirror, gate and shutter reduce the
mechanical risk while proving reusable electronics, firmware, interfaces
and film workflow. ABBE 67 follows with its own chassis and optics.
Selected legacy-lens adaptation remains a valuable route to body testing
and early use before native lenses are ready, subject to the unresolved
mount/register geometry described below. Native optics retain priority.

This document describes the product experience and 645-specific targets.
[Shared architecture](ABBE_Shared_Architecture.md) controls shared interfaces;
[shutter.md](shutter.md) and [mirror.md](mirror.md) own mechanism studies;
[component candidates](ABBE_Component_Candidates.md) records unqualified
parts; [build.md](build.md) owns prototype inventory and costs.

## Design philosophy

1. **Keep film central.** Exposure decisions use the loaded stock and the
   photographer's selected EI. Viewing-sensor gain never changes film EI.
2. **Make normal shooting physical.** Exposure, focus assistance and
   capture controls work at the eye. Menus configure the camera and manage
   rolls, records and connections.
3. **Make assistance understandable.** A brighter low-light view, an
   exposure estimate, peaking and verified focus confidence are distinct
   indications. Unknown lens values and uncertain film position remain visible.
4. **Prioritize accuracy and comfort.** Film flatness, focus agreement,
   controlled vibration, secure large-lens handling and finger room take
   priority over shaving a few millimeters.
5. **Keep the body self-contained.** Integrate the film compartment, EVF,
   rear display and structural right-hand battery grip. Use a film-loading
   door, with interchangeable lenses and no detachable film-back module.
   Shooting works offline without a phone.
6. **Use the simplest qualified architecture.** One real-time MCU, one
   viewing CMOS and standard peripherals. Production needs protected,
   serviceable assemblies with supply and lifecycle evidence.
7. **Build for low-volume service.** A CNC 6061-T6 chassis, replaceable
   wear parts, accessible adjustment and documented calibration suit
   hundreds of cameras per year. Reuse modules across formats, not a
   compromised universal chassis.

### Preferred body-shape reference: Fujifilm GA645i

Latest owner direction, October 11, 2026: use the **Fujifilm GA645i** as
the preferred compact, integrated-body visual reference, adapted for
**interchangeable lenses**. This supersedes the earlier selection of
Contax 645 as the closest body/layout reference: the owner rejects its
thick block form and detachable film back for ABBE.

Study the GA645i's shallow main body, grip contour, rounded shoulders
and integrated film-loading door. ABBE's film compartment is part of
the body, not a detachable magazine. Preserve a substantial structural
right-hand grip with removable rechargeable battery, finger clearance,
central mirror/mount projection and integrated upper EVF/viewing assembly.
The desired result is a compact camera silhouette with SLR-style handling.

The [original Fujifilm GA645i manual](https://www.cameramanuals.org/fuji_pdf/fujifilm_ga645i.pdf)
(specifications, pp. 16–17; holding, p. 27) lists **166 × 110 × 66 mm**
with its lens barrel retracted. It uses a fixed 60 mm f/4 lens, a separate
bright-frame finder and a lens shutter; its default image orientation is
portrait when the body is held normally. Those choices save space but
are not ABBE's architecture. ABBE now adopts normal portrait framing,
41.5 mm wide × 56 mm high, with lateral film travel. Retain its opaque
reflex mirror, screen/relay/viewing CMOS, interchangeable mount and body
focal-plane shutter. The Fuji dimensions
are a shape benchmark, not a proven ABBE fit or a new dimensional target.
The portrait/lateral route is owner-selected; exact spacing/count and
complete optical/mechanical fit remain unqualified.

### Retained Contax engineering and market benchmarks

Contax remains a reference for the 1/4000 s and 1/125 s performance
objectives, not the desired body form. Its packaging information below
remains available for comparison without selecting its detachable back.

The [original Contax instruction manual](https://phsc.ca/repair/Contax/contax_camera_645.pdf)
(loading, pp. 27–33; specifications, p. 94) gives **141 × 99 × 73 mm**
for the bare body and **141 × 138.5 × 145.5 mm** with AE prism, film-back
holder and 120/220 insert. Its insert carries supply film above the gate
and take-up below, yielding **16 frames on 120**. The 141 mm width is a
useful benchmark; the 73 mm bare-body depth excludes the film back and
finder. These are reference specifications, not ABBE dimensions or fit evidence.
This is a landscape/top-bottom engineering comparison, not ABBE's selected
portrait/lateral route. ABBE's final integrated-body envelope remains open.

Used-kit asking prices do not establish demand for a new body. For example,
[Camera West's listing](https://camerawest.com/products/contax-645-80mm-prism-16-32-grip-7333)
advertises USD $3,795 including an 80 mm f/2 lens, prism, film back and
battery grip (checked October 11, 2026). This is one advertised kit price,
not a completed sale, market average or body-only comparison. Validate the
$3,000 proposal with prospective buyers and credible production costs.

## Key photographic benefits

| Benefit | Intended result | Condition / limit |
| --- | --- | --- |
| Medium-format film with assisted viewing | Compose and evaluate focus/exposure while retaining the final capture on 120 film. | Viewing assistance must agree with the film plane. |
| Film-aware EVF | See framing, exposure settings, stock, EI and remaining frames at the eye. | Preview is an estimate, not the developed negative or scan. |
| Assistance for manual lenses | Automatic focus-region selection, peaking and magnification can help with native or adapted manual optics. | Grain rejection and confidence require calibration; the photographer still turns a passive lens. |
| Useful long-exposure preview | Judge whether a selected duration is likely to provide enough exposure without waiting that duration. | Assumes steady light; motion/light trails are not predicted. |
| Optical DOF preview with viewing gain | Inspect the actual stopped-down scene with a brighter display where useful. | Requires supported stop-down control or manual aperture operation; low-light confidence remains explicit. |
| Controlled mirror/shutter motion | Shape VCA acceleration and braking to reduce launch/impact excitation. | Reaction forces remain; settling and sharpness must be measured. |
| Automatic roll handling | Guided loading, measured advance and electronic frame state reduce routine transport work. | Slips, jams and interrupted advance need an honest recovery path. |
| Modern handhold | Integrated battery grip, finger clearance and integral textured/rubber-coated left support aid stable handling. | Validate with large hands, gloves and representative heavy lenses. |
| Film-to-scan continuity | Roll/frame records and optional contact-sheet references reconnect scans with capture settings. | Open export remains usable without FieldLight or a companion app. |
| Serviceable construction | Replace displays, grip skins and mechanism assemblies while preserving controlled chassis datums. | Replacement and calibration procedures remain to be developed. |

## Proposed operational specifications

These are requirements or engineering targets, **not achieved ratings**.
"Open" means no defensible numeric specification has been established.
New control/ergonomic proposals are identified in their sections rather
than silently added to the costed prototype.

| Item | Proposed ABBE 645 specification | Status / qualification |
| --- | --- | --- |
| Capture medium | 120 roll film; portrait frame, 41.5 mm horizontal × 56 mm vertical. | Latest owner direction supersedes landscape; actual mask/spacing requires real-film tests. |
| Frames per roll | 15–16 target with left-to-right film travel. | 41.5 mm advance plus spacing; actual leader/path/end allowance and count require real-film qualification. |
| Film transport | Automatic supply-to-take-up transfer; actual linear film/backing-paper measurement. | Full-prototype requirement; roller/encoder, tension and fault recovery unqualified. |
| Exposure modes | M, Av, Tv and P with direct physical selection. | Tv/P require qualified aperture control; passive lenses provide M and stopped-down Av. |
| Metering | TTL from screen-derived viewing CMOS; AE lock, compensation and conventional external-meter workflow. | Calibrated field response/range open; metering-pattern algorithms and numeric EV range not selected. |
| Film rating | Distinct box ISO and selected EI; frame-level EI changes recorded deliberately. | No automatic film-EI adjustment. Range and UI increments open. |
| Body shutter | Ground-up two-curtain focal-plane mechanism, independently VCA-driven. | Four blades per curtain/eight total is the initial geometry study. |
| Exposure durations | 30 s–1/4000 s plus Bulb. | Owner-raised 645 target, October 11; 1/1000 and 1/2000 are development checkpoints. Long-hold power/thermal limits must be proved. |
| Focal-plane flash sync | 1/125 s normal sync target. | Owner-raised target, October 11; 1/30 and 1/60 are development checkpoints. Actual full-aperture window, trigger and flash duration set the limit. |
| Leaf-shutter lenses | Optional native-lens/body interoperability for higher qualified sync. | Body protocol study included; physical lens program separate. No numerical leaf-sync rating yet. |
| Consecutive capture | Up to 2 fps under qualifying conditions; 500 ms complete cycles. | Includes mirror, shutter return, real advance and fresh viewing. Initial qualification uses exposures of 1/30 s or shorter. |
| Full-roll burst | Sixteen-cycle benchmark: approximately 8 s; fifteen cycles: 7.5 s. | Illustrative at 2 fps, conditional on qualified spacing/count; sixteen starts span 7.5 s, and final winding is additional. |
| Mirror | One full opaque primary mirror; compare side rotary VCA with floor-mounted VCA/linkage. | No AF sub-mirror; actual up angle, inertia, torque and clearance open. |
| Vibration handling | Shaped motion, active braking, endpoint retention and measured settling; optional longer mirror-up delay. | Initial mirror allocations: 35 ms rise, 20 ms settle, 60 ms return/down settle. No zero-vibration claim. |
| Shutter endurance | 100,000–150,000 complete cycles. | Owner-corrected product-life target; claimed rating/sample/service basis not established. |
| Eye-level viewing | Integrated high-density Micro-OLED capsule, eyepiece and manual optical diopter. | Exact panel, apparent view, eyepoint, diopter range, resolution, refresh and latency open. |
| EVF framing | Explicit 645 negative-area boundary and correct aspect ratio. | Full-field mapping and displayed coverage require measurement. |
| Focus assistance | Contrast/peaking, optional magnification and automatic Active Focus Point selection. | Screen-grain rejection and film-plane agreement are gates. |
| Autofocus | Contrast-driven focus with a controllable lens. | Native/powered lens capability; passive adapters receive assistance, not motor AF. Speed/range open. |
| DOF information | Actual optical stop-down preview; numerical guidance only with qualified lens/distance data. | No invented near/far limits for unknown manual lenses. |
| Rear display | Integrated fixed display for setup, status, records and diagnostics; modest reference review where implemented. | 3.5-inch SPI-controller assembly is the prototype investigation, not a selected production panel. Touch optional. |
| Long-exposure assistance | Steady-light brightness projection plus distinct metered, reciprocity-recommended and selected durations. | Sampling/integration study and film/profile calibration required. |
| Records | Persistent roll/frame identity, stock/ISO/EI, capture settings, timestamp and available lens/focus/flash data. | Unavailable values remain unknown; physical film state takes priority over review data. |
| Digital Contact Sheet | Off, Metadata Only, or Preview + Metadata. | Optional workflow; small reference-image processing/storage needs a measured budget. |
| Connectivity | Wi-Fi/BLE peripheral for pairing and documented metadata/profile transfer. | Capture works offline; full-prototype minimum is a real transfer and pairing/status path. |
| External input | Optional paired-device GPS and external-meter data, retaining provenance. | Later integration unless explicitly implemented; no built-in GPS receiver is selected. |
| Firmware/profile maintenance | Versioned calibration, update/recovery and editable data-driven profiles. | Final transport/security/schema and compatibility rules open. |
| Power | Removable protected rechargeable Li-ion pack inside the integrated right grip. | 2S, about 7.2–7.4 V nominal, is a starting study; capacity, peaks and runtime open. |
| Charging | In-camera USB-C PD charging and suitable external-power operation. | Pack protection, source transitions, charging/load sharing and thermal limits require tests. Removed-pack charging investigated separately. |
| Low-power film protection | Close/verify before depletion, retain coverage without coil power; initial 3% indicated-charge reserve. | Increase reserve as measurements require. Abrupt removal needs isolated emergency energy and hardware closure priority. |
| Lens removal | Positive pre-unlock shutter-coverage interlock, including passive adapters/unpowered state. | Adapter lens-side release must also be addressed; after-removal detection is insufficient. |
| Primary structure | Format-specific CNC 6061-T6 chassis with continuous mount/grip/tripod load paths. | Controlled drawings, tolerance stack and inspection required before fabrication release. |
| Body size objective | Less than 178 mm wide; 175 W × 140 H × 90 D mm outer study, with a 40 mm rear body. | Owner target; not a demonstrated fit. Excludes mount ring, lens and eyecup. Retain integrated grip/left support; resolve mirror, shutter, roll, pack and hand clearances. |
| Body mass / balance | Open; reduce unnecessary mass while retaining stiffness, service and comfortable lens balance. | Requires actual CAD/material/installed-part mass model; no sub-1 kg product rating assumed. |
| Operating environment | Temperature, humidity, ingress, drop and corrosion targets open. | Rubberized surfaces do not establish a drop or weather rating. |

## Optical and exposure system

Viewing: taking lens → one opaque primary mirror → matte focusing screen
→ simple fixed reduction relay → one CMOS above the screen → EVF.
Capture: the mirror clears the path → body focal-plane shutter → film.
The focusing screen remains the viewing image plane; the relay images
that screen onto CMOS. A pentaprism or separate AF sensor is not required.

One real-time MCU owns viewing, metering/focus metrics, overlays, controls,
transport and deterministic mirror/shutter safety. Bounded video/UI/radio
work cannot starve timing, corrupt frame state or prevent shutdown.
Standard display/radio/driver peripherals do not create another camera
application processor. Sensor, panel, bridges and memory are candidates
until an exact compatible chain is demonstrated.

Calibrate the screen against the film plane, mirror down-position
repeatability and relay mapping across lenses, field positions, apertures,
light levels and temperature. A sharp image of matte grain does not
establish scene focus. The eyepiece diopter corrects the photographer's
view of the display and cannot correct a misaligned film/screen plane.

The active build is a complete battery-powered functional 645 prototype:
full enclosure, automatic 120 transport, grip battery/charging, EVF, rear
display/controls, wireless and full-aperture shutter. B2/B3 is the preceding
risk-reduction bench, not the complete camera or its installed cost.

## Shutter

Owner refinements of October 10, 2026 require our own full-645 shutter
and independent direct VCA drive, superseding donor-first procurement
and the earlier spring/release-electromagnet/separate-cocking mechanism.
Owner refinement, October 11, 2026: engineer for **30 s–1/4000 s plus
Bulb and 1/125 s normal flash sync**, matching the historical Contax 645
benchmark. These replace the earlier 1/2000 endpoint and 1/60 sync goal/
1/30 fallback; slower settings remain development checkpoints, not an
accepted lower product objective. Actual performance requires qualification.
Four guided overlapping blades per curtain
is the initial study; neither material nor thickness is selected.
Favor modestly thicker blades where measured opacity, stiffness and
service life justify the moving mass and stack depth.

[shutter.md](shutter.md) owns exposure/sync equations, trajectory control,
covered return, force/current sizing, safety and the 500 ms camera budget.
The 100,000–150,000-cycle endurance objective needs timing, uniformity,
wear, fogging, failure and service evidence before becoming a published
rating. 10,000/15,000 remain early inspection checkpoints, not product life.

Qualify focal-plane flash at 1/30 s, then 1/60 s and the 1/125 s objective.
The earlier 8 ms traverse leaves no ideal window at 1/125 s; shutter.md
now studies 6 ms with measured pulse/trigger guards and revised actuator
loads. Packaging and VCA performance remain unproved. Design the
optional native leaf-shutter protocol for lens closure before opening
the body shutter, qualified flash timing and safe body closure after
exposure. Actual leaf-shutter lenses remain separately costed; their
higher-sync and cycle ratings cannot be inferred from the body.

Normal viewing, return, shutdown and lens removal must preserve film
coverage. Two VCAs, current/position feedback, mechanical retention and
an isolated emergency closing-energy store require itemized design and
fit. Shutter opening is inhibited if the reserve/safety path is not ready.
An electrical abort cannot guarantee closure through a physical jam;
report that fault and preserve exposure uncertainty.

## Exposure modes and photographic functions

| Mode | Photographer controls | Camera behavior | Wheel defaults |
| --- | --- | --- | --- |
| M | Aperture and time; selected film EI. | TTL indication and assistance without silently changing settings. | Front aperture; rear time. |
| Av | Aperture and compensation. | Meter actual working view and set time at the selected EI. | Front aperture; rear compensation. |
| Tv | Time and compensation. | Set aperture only through qualified lens/adapter control. | Front compensation; rear time. |
| P | Compensation and program shift. | Set aperture/time within qualified lens/shutter limits. | Program/compensation pairing configurable; exact default open. |

With passive adapted lenses, aperture stays on the lens. M and
stopped-down Av are available; Tv/P are unavailable without body aperture
control. Manual focusing alone does not prevent Tv/P when aperture
control exists. The mode selector and EVF must report capability limits
without silently substituting a mode.

| Function | User operation / result | Scope |
| --- | --- | --- |
| TTL metering / AE lock | Meter through the viewing path; hold a supported automatic exposure with AE-L. | Core requirement; usable EV range and metering patterns open. |
| Exposure compensation | Direct control in automatic exposure; visible EV value and recorded setting. | Core requirement; range/increments to specify. M retains manually selected settings. |
| External-meter exposure | Enter ordinary f-number/time/EI values in M; optional imported reading retains source. | Manual workflow core; electronic meter integration optional. |
| Film-aware exposure view | Show estimated exposure with loaded profile, working aperture, selected time and EI. | Core assistance; display calibration/chemistry limits explicit. |
| Low-Light Assist | Momentary or configured bright viewing for composition/focus; visible assist indicator. | Core direct-access function; not predicted film brightness. |
| Long-exposure brightness preview | Scale corrected short samples for selected time under steady light; use current image and bounded response mapping. | Complete-prototype function; no temporal motion prediction. |
| Reciprocity guidance | Show metered time, profile-supported recommendation and selected time separately. | Profile-dependent; unsupported stock guidance marked uncertain. |
| Optical DOF preview | Stop a controllable lens to working aperture; use viewing gain where helpful. Manual lenses can be stopped down directly. | Lens-dependent; actual optics, not synthetic blur. |
| Bulb / elapsed time | Maintain qualified exposure until completion/termination; show elapsed state and supervise energy/temperature. | Core duration target; hold versus toggle interface to test. |
| Mirror-up / longer settling | Allow an explicit longer delay for vibration-sensitive work, showing the changed interval. | Existing mechanism requirement; timing choices open. |
| Drive selection | Single frame or continuous qualifying 2 fps; release stops requesting further frames. | Proposed product UI; exposure/transport interlocks remain authoritative. |
| Self-timer | Study 2 s/10 s choices with visible countdown and cancellation before commitment. | New firmware/UX proposal; not an existing qualified or separately priced function. |
| Flash operation | Show qualified sync availability and flash state; conventional trigger path; optional leaf mode when supported. | Body interface core; connector/shoe implementation and dedicated flash protocols open. |

A three-second steady-light preview might use a corrected 100 ms sample
scaled by 30 or a 200 ms sample scaled by 15. Those are examples, not
selected modes/rates. Study integration duration, sampling frequency,
smoothing, confidence and EVF update latency separately under concurrent
focus/UI/safety load. The sensor does not measure film density, and the
camera cannot predict subject movement during a future long exposure.

## Viewing, focus and information functions

| Function | Required experience | Scope / limit |
| --- | --- | --- |
| Eye-level EVF | Immersive 645 view, unambiguous negative boundary and readable concise overlays. | Core; actual optics/panel performance unqualified. |
| Optical diopter | Manual wheel/slider accessible at the eye, retained against accidental movement. | Core; range and eyeglass accommodation to measure. |
| Automatic Active Focus Point | Select useful regions automatically; no joystick focus-box positioning in normal use. | Core assistance study; configurable confidence/fallback. |
| Manual focus peaking | Highlight scene edges/relative sharpness while the photographer focuses. | Distinguish peaking from verified best-focus confirmation. |
| Focus magnification | Optional closer inspection of a calibrated scene region, with obvious return to full framing. | Product assistance; processing/UI budget to prove. |
| Best-focus confirmation | Calibrated confidence after supported analysis/focus sweep. | Only where measured; single-frame contrast does not supply signed defocus. |
| Motor autofocus / AF-ON | Command contrast-based lens movement when actual lens/adapter capability supports it. | Lens-dependent; passive manual lenses gain no motor control. |
| Numeric DOF guidance | Show near/far information only with qualified focal length/aperture/distance and an explicit format CoC assumption. | Lens/data-dependent; otherwise show available optical assistance. |
| Rear status / setup | Film selection, EI, roll/frame/battery state, settings, connectivity, diagnostics and service guidance. | Complete-prototype requirement; eye-level shooting does not need the screen. |
| Reference playback | Review optional contact-sheet references and associated settings. | Optional richer processing/storage; not review of developed film. |
| Display customization | Select overlays, peaking presentation and useful button assignments while retaining safety/status visibility. | Core configuration; measured contrast/readability. |
| Capture blackout / restart | Clearly freeze/blank while mirror is up; resume after down registration and fresh sensor data. | No live scene during film exposure through this optical path. |
| Eye presence / ambient behavior | Investigate wake/display switching and brightness behavior. | Optional sensing; eye presence does not mean eye-gaze tracking. |
| Subject/eye recognition or gaze-guided regions | Separate later research with actual sensing, calibration and MCU/resource evidence. | Deferred; no hidden second processor or optical AF path. |

EVF information includes mode, aperture/time, compensation, meter and
flash state; film stock, box ISO, EI, roll/frame and remaining count;
active focus region and confidence; assistance, reserve warnings,
transport/exposure uncertainty and capture availability. Unknown aperture
or focus distance stays unknown. Show stock ISO and EI distinctly when
they differ. User-selected reduced overlays must not hide capture faults.

## Functions and physical controls

**Orientation:** right/left mean the photographer's right/left when
holding the camera and looking forward through it. A front-view drawing
therefore shows the right-hand grip on the viewer's left.

The following is the proposed complete control inventory. Required direct
functions come from the shared architecture; exact placement, size,
actuation force, labels, combination gestures and environmental sealing
require physical mock-up validation. The new drive/timer behavior remains
a proposal. Do not assume a separate button for every menu function.

| Control | Proposed position / input | Function and capability handling |
| --- | --- | --- |
| Power switch | Guarded grip/top position, reachable deliberately. | Wake/idle/shutdown; safe closing and persistence precede electrical off. |
| Two-stage shutter release | Angled right-grip crown under index finger. | Half press wakes/meters; configurable lens-supported focus; full press requests authorized capture. Clear detent distinction and no repeat from contact bounce. |
| M / Av / Tv / P selector | Top shoulder with positive detents/accidental-movement protection. | Direct mode selection; visibly reject unsupported lens/mode combinations. |
| Front command wheel | Right grip, index-finger reach. | Mode-dependent aperture/compensation/program control; passive lens aperture remains on lens. |
| Rear command wheel | Upper rear under right thumb. | Time/compensation/program control; configurable assignments. |
| AF-ON | Upper rear thumb reach. | Back-button lens AF where supported; manual-lens behavior must be labeled/configured, not imply motor focus. |
| AE-L | Rear reach without releasing secure grip. | Exposure lock with visible locked state; exact hold/toggle behavior configurable. |
| Exposure-compensation access | Dedicated EC button plus wheel, reachable at the eye. | Deliberate compensation adjustment even when wheel defaults differ. |
| EI / ISO access | Guarded button plus command wheel. | Deliberate EI adjustment; roll box ISO/stock editing stays explicit, distinct and recorded. |
| DOF preview | Front chassis/mount-side position outside the finger channel. | Physical stop-down on capable lens; show unavailable or use manually stopped-down view otherwise. |
| Low-Light Assist | Direct button or dedicated guarded input reachable at the eye. | Momentary/hold assistance by default, with clear EVF state. |
| Rear Fn1 | Independently assignable physical button at thumb reach. | Must be capable of instant momentary Active Focus Point invocation. |
| Rear Fn2 | Second independently assignable rear physical button. | Also capable of Active Focus Point invocation; alternatives include magnification/preview/settling. |
| Drive / timer access | Proposed top/rear button plus wheel or clearly assigned control. | Single/continuous drive and proposed timer choices; never bypass known frame state. |
| Four-way / OK controller | Rear, glove-operable. | Menus, roll setup, records and confirmations; not required for ordinary focus-box placement. |
| Menu / Back | Rear physical controls; combined layout to test. | Configuration and cancellation, preserving deliberate commit boundaries. |
| Playback / reference review | Rear physical access. | Roll/frame records and optional contact sheets; safe message when previews are disabled. |
| Display / information | Rear physical access. | Overlay/status pages and display behavior; essential faults remain visible. |
| Manual diopter wheel / slider | EVF eyepiece. | Optical eyesight adjustment independent of taking-lens calibration. |
| Lens / adapter release | Mount-side guarded mechanical control with coverage interlock. | Request closure before unlocking; qualified adapter must cover independent lens-side release. |
| Film-loading door latch | Deliberate mechanical closure on the integrated body, accessible during loading. | Door sensing/inhibit; investigate two-action opening protection. A display warning alone cannot protect an opened loaded back. No detachable film-back module. |
| Battery latch / door | Grip underside or accessible side, with positive keyed retention. | Remove protected pack without weakening structural grip or colliding with typical tripod plates. No hot-swap promise. |
| Port cover | Side away from hand channel and roll-loading path. | Protect USB-C and selected external interfaces; connected cables must not prevent a secure hold. |

Native lenses retain their focus/aperture controls as designed. No
vertical battery-grip attachment or duplicated rotated-camera control set is
required for the first body. Normal holding produces portrait photographs;
landscape photographs require rotating the camera 90 degrees. Validate both
holds and control access with the built-in grip. Touch, eye sensing and
richer remote controls remain optional.

For every physical input, specify tactile force/travel, detents, gloves,
accidental activation, debounce, electrical events, fault behavior,
seal stack, life and replacement. Test the full shooting sequence at the
eye with the rear display off and a heavy lens fitted.

## Film transport

Automatic transport moves industry-standard 120 film from the supply
spool through the gate onto the take-up spool. The camera includes one
empty standard take-up spool. **Left-to-right feed is selected for the
portrait frame.** The loading sequence below is the current baseline;
rollers, tension, spacing, start sensing and recovery remain unqualified.

1. Select stock/profile and box ISO, confirm EI and development intent,
   and create a persistent Roll Record.
2. Insert fresh roll left; thread backing-paper leader onto the empty
   right spool; follow the qualified start alignment and close the back.
3. Guide initial positioning to the first known frame. Do not infer that
   any arbitrary leader placement yields a correct start.
4. After an exposure, advance once using measured linear travel,
   calibrated 645 spacing/tension and confirmed ready state.
5. Complete final winding after the qualified last frame. Remove/secure
   the finished right roll, move the empty left spool to the right and
   load the next fresh roll on the left.

For the portrait gate, left/right feed advances approximately 41.5 mm
plus spacing and supports the 15–16-frame study. Validate the usable
film length, installed path, leader/end allowances and real frame spacing.
Take-up radius varies;
motor/spool revolutions alone do not establish distance. Actual roller
traction, representative films/backing papers, beginning/middle/end radii,
temperature and humidity require tests.

Compact transport should minimize unnecessary guide contacts, sharp bends
and unsupported film span. A shorter installed route may reduce friction,
threading length and the amount of stock occupying the path, but each
frame still advances the gate dimension along the selected route plus
spacing. Do not claim lower motor
energy or wear merely from shorter spool spacing: measure tension,
guide/bearing friction, take-up radius, motor current/energy per advance,
scratch performance and repeated-cycle wear against the roomy reference.

**Mechanical spool-support study:** use rotating seats/bushings or
bearings, a keyed take-up drive insert, a retractable spring-loaded
opposite seat for loading, and a positive manual cam/lever latch for each
spool. The supply spool turns freely against qualified passive tension;
the take-up spool receives the wind motor. Retention must not lock the
spool against rotation. Guide rollers also rotate on captive bearings.
Springs used for loading/retention are distinct from the superseded
spring-driven shutter/mirror exposure mechanisms.

Owner measurement of the Pentax 6x7 cavity is **26 mm diameter × 69.56 mm
axial height**. Use this as a reference cavity, not an exact ABBE drawing
or bare spool size. Measure representative full rolls and end hardware.
As a first separate allowance, compare 3 mm beyond each axial end,
approximately 76 mm total; check whether the measured cavity already
includes seat space before adding it. Bearings, keys, plunger travel,
latches, driven coupling and loading access require their own model.

Stall, slip, overcurrent, door opening, unexpected load and interrupted
advance must preserve the exposed/unexposed state, mark uncertainty and
inhibit unsafe motion or re-exposure. UI reads the same MCU-owned state.
It cannot declare an ambiguous advance successful. Recovery must describe
what is known, what may have happened and the available safe next action.

## Film profiles, records and connectivity

| Function / object | Product behavior | Scope |
| --- | --- | --- |
| Film profile library | Manufacturer/stock, box ISO, process, negative/positive, color/monochrome, validated reciprocity/exposure data and notes; installed library plus user creation/editing. | Core data model; favorites/recent-stock presentation proposed. Profiles are data, not a firmware release per stock. |
| Roll Record | Persistent ID, profile, box ISO, EI, load/unload time, expected/actual count, development intent and notes. | Core; remains even when contact sheets are off. |
| Frame Record | Roll/frame IDs, capture time, stock/EI, known lens/focal length/aperture, time/compensation/metering, available focus/flash/reciprocity data and firmware/calibration identities. | Core; aborted captures and uncertain frames explicitly distinguished. |
| Digital Contact Sheet | Off, Metadata Only, Preview + Metadata; a small viewing-CMOS reference linked to the frame. | Optional workflow; image/codec/storage budget not automatically qualified by the MCU choice. |
| Open interchange | Documented manifests/sidecars; standard EXIF/XMP where applicable and documented film-specific fields. | Product requirement; exact format/storage/export mechanism open. |
| Wi-Fi/BLE | Pairing/status and actual metadata/profile transfer; bounded camera-state synchronization. | Complete-prototype minimum; richer app features separate. |
| Firmware / profile update | Defined compatibility and recoverable update path; film profile editing independent of firmware. | Core maintenance architecture; security and update transport require specification. |
| Phone GPS / external meters | Optional inputs retaining source/time/provenance. | Later integration; ordinary external-meter shooting already works through M. |
| FieldLight handoff | Associate scans with Roll/Frame IDs and restore available capture metadata to scan or sidecar. | Downstream integration candidate; camera operation and basic export do not depend on it. |
| Film-edge ID writer | Investigate readable/machine-readable identity outside the image. | Deferred study requiring fogging, processing, archival and scanning tests; not a launch requirement. |

A contact-sheet reference may be sampled before mirror-up. Preserve its
timestamp and relationship to exposure; it cannot establish identical
subject motion, flash appearance or chemistry. No photographic RAW,
high-resolution digital-still output or elaborate playback editing is
required. Essential film/exposure journals take priority over optional
references and wireless transfer. Capture must work with wireless off.

## Legacy lens adaptation and native register

A sufficiently short native flange register may permit Mamiya 645,
Contax 645, Pentax 645 and potentially Pentax 67 adapters. Historical
reference registers are approximately 63.3, 64, 70.87 and 84.95 mm
respectively; they do not qualify ABBE compatibility.

The earlier **55–58 mm native-register study remains open**. The roomy
mirror box and serial shutter/film stack in [mirror.md](mirror.md)
reach a 96 mm front-to-film reference in that comparison. That conflicts
with treating 55–58 mm as an established fit and does not support the
listed passive-adapter opportunities. Resolve actual lens/pupil ray
bundles, mirror size/sweep/pivot, shutter placement and mount geometry
before selecting a register. The outer body depth is a different quantity.

Preserve the adaptation opportunity as a design goal; do not represent
it as a working adapter product or compromise native optics to force it.
Begin adapters passive; identification, aperture mechanics, powered AF
and electrical control require separately qualified assemblies. Manual
focus alone does not prevent automatic exposure with actual aperture control.

## Native lens strategy

Initial normal-lens class: approximately **75–80 mm f/2.8**, with native
electronic focus/aperture control and calibrated metadata as those lenses
are developed. The first body prototype may use a qualified passive
lens route; native optics and powered adapters remain separate programs.

The common native mount requires load capacity, locking/light seals,
contacts/protocol, lens identity, aperture/focus capability and calibration.
Optional leaf-shutter capability adds explicit presence/state/timing,
power and abort behavior. Final throat diameter, flange/register,
contacts and first-lens prescription remain open.

## Body shape and preliminary dimensions

**Owner direction, October 11, 2026: body width must target less than
178 mm. Begin with a 175 mm-wide outer mock-up.** The earlier 220/205 mm
blocks were assembled from unproved, generous allowances; they are not
minimum viable camera dimensions. The compact study supersedes them as
the product packaging direction, while preserving their mechanism inputs
as comparisons until actual geometry replaces them.

Use the owner's cameras as physical comparison objects: reported Canon
R5 width **127 mm**, Pentax 6x7 width **178 mm**, Pentax primary body depth
**40 mm**, depth including mirror box **85 mm** excluding its mount ring,
and mount-ring thickness **4.5 mm**. New comparisons are Pentax roll
cavities **26 mm diameter × 69.56 mm axial height**, and Canon R5 grip
clearance **23 mm** with maximum grip width **33 mm**. These are owner-reported measurements,
not asserted manufacturer specifications or ABBE mount dimensions.

The shape retains a central forward nose, upper viewing/EVF housing,
rear film body, **integrated right battery grip**, and integral left
textured/rubber-coated support. Use the GA645i as the visual body reference
while accommodating ABBE's reflex and interchangeable-lens mechanics;
the rear film compartment is integrated, with a loading door. Compare **85 / 90 / 95 mm** total outer
depths, beginning at **90 mm**, and a **40 mm rear-body depth**. Keep
140 mm height as a trial ceiling pending spool-end hardware,
mirror/viewing and controls. The right-grip study now uses 33 mm. Width,
depth and height are goals; none is derived from a fitted assembly.

![ABBE 645 portrait lateral-feed study: 175 mm outer target using 26 mm roll cavities, 33 mm grip and a 23 mm trial gap; complete fit remains unproved](diagrams/ABBE_645_Body_Grip_Study_r05.svg)

*Figure r05 — portrait frame and left-to-right route selected. The
measured cavity references replace
unmeasured 35 mm roll bounds. Full optical, end-hardware, actuator and
battery fit remain unproved. Actual spacing/count requires real-film tests.
Top view has the photographer behind; front view reverses
left/right. Views use different scales.*

[Editable draw.io portrait study](diagrams/ABBE_645_Body_Grip_Study_r05.drawio).
The [previous landscape study](diagrams/ABBE_645_Body_Grip_Study_r04.svg)
is superseded in gate orientation. The [earlier portrait comparison](diagrams/ABBE_645_Body_Grip_Study_r03.svg)
used a different shutter envelope; it is historical, not restored wholesale.
The [205 mm study](diagrams/ABBE_645_Body_Grip_Study_r02.svg),
[mirror bench isometric](diagrams/ABBE_645_Mirror_Box_Isometric_r01.svg)
and [shutter comparison](diagrams/ABBE_645_Shutter_Packaging_r03.svg)
remain reference allowances, not selected camera envelopes.

| Packaging input | Compact objective / retained comparison | Qualification / unresolved fit |
| --- | --- | --- |
| Overall width | Less than 178 mm; first outer target 175 mm. | Includes structural grip and left support. Do not reclaim space by deleting photographic functions or silently constraining native lenses. |
| Main rear body / total depth | 40 mm rear body; 90 mm overall starting point, compare 85/95 mm. | Excludes mount ring, lens and eyecup; includes grip. Film back, display, seals, roll bearings and service access require real CAD. |
| Height | 140 mm trial ceiling. | Gate orientation, mirror park, relay/EVF and controls may require revision. No achieved compact height claimed. |
| Central nose | 74 mm transverse comparison; 50 mm forward projection from the rear-body front. | Outer shape only. The old 90 × 75 × 75 mm mirror shell has not been fitted or validated; smaller ray-envelope/sweep geometry is needed. |
| Right grip | 33 mm wide; inner face 60 mm right of optical axis in this trial. | Protected pack, contacts, skin, structural backbone and latch remain unproved. |
| Finger clearance | 23 mm trial at a 74 mm comparison collar; 15 mm at a 90 mm collar. | Neither collar is selected. Compare 23/26/30 mm and actual wrap depth; the measured R5 is a comparison, not an ABBE comfort qualification. |
| Integral left support | 12 mm transverse width × 5 mm forward projection from the recessed shoulder. | Texture/rubber finish included; no additional overall width, vertical contour open. |
| Roll cavities, selected lateral route | 26 mm diameter × 69.56 mm axial reference; centers 66 mm left/right of axis. | Owner-measured Pentax cavities. Verify full rolls, seats, locks and loading access; these are not ABBE manufacturing tolerances. |
| Portrait shutter comparison | Approximately 100 W × 100 H × 16 D mm core, excluding remote electronics. | Rotates the earlier bands for horizontal 41.5 mm travel across the portrait gate; actual packs/actuators still require full-stroke fit. |
| Driver / emergency-closing hardware | Compare rear central-floor placement and distributed boards outside the optical and film paths. | Eliminate the assumption of a mandatory 30 mm side bay. Actual closing energy, drivers, wiring, heat and service clearances remain required. |
| Mirror actuator | Compare central-floor VCA/linkage with the earlier +18 mm side pocket. | The dashed side pocket in r05 is a reference. Floor symbols locate separate drives; their dimensions do not establish actuator fit. |
| Battery reference | 27 mm transverse × 44.5 mm depth top-view allocation inside the 33 mm grip. | Not a selected pack cavity; evaluate protected assembly, insertion, current/thermal margin and runtime. |

**Selected lateral-route width arithmetic:** a 100 mm core, two 26 mm cavities,
two 3 mm core-to-cavity gaps and two 3 mm outer walls span **164 mm**.
The rear bounds are 82 mm each side of axis. With a 74 mm comparison
collar, its right edge is 37 mm; a 23 mm trial gap starts the grip at
60 mm, and a 33 mm grip ends at 93 mm. That extends 11 mm beyond the
rear body's right edge and makes **175 mm overall**. A 90 mm collar
leaves 15 mm; restoring 23 mm by moving the grip out would make 183 mm
and fail the width objective. Compare contour/depth staggering with real
hands and actual lenses rather than restrict native optics to this collar.

The roll pockets occupy 60–86 mm in depth in this reference layout;
the pack is ahead of them, ending at 52.5 mm. The take-up pocket overlaps
the grip in width but is behind its pack. These are allocation checks,
not a released partition, insertion or structural design. The 3 mm side
gaps remove the earlier rectangular roll/core overlap, but the full
mechanism, bearings and film-guide path still need modeling.

**Portrait frame and lateral feed are selected.** Supply is left and
take-up right; each frame advances 41.5 mm plus qualified spacing.
The r05 drawing retains the width budget while adopting that route.
Negative mask, mirror coverage, matte screen, relay mapping and EVF frame
must all agree on orientation; rotating only the displayed image is
insufficient. The shutter study now uses horizontal short-side travel,
retaining the 100 mm-square reference core; a vertical 56 mm-travel
alternative needs different force/storage sizing. The old mirror dummy
was compared against the shorter landscape height and needs a fresh
full-field coverage and swept-volume study for the 56 mm portrait height.

**Depth/register gate:** the old dummy mirror/shutter stack reaches 96 mm
to film alone and fails the new 90 mm outer goal. Recalculate mirror area
from actual full-field rays, carrier parking/sweep, pivot, shutter stack
and optical datums together. Do not shorten the 62 mm dummy carrier's
housing arbitrarily or equate outer body depth with flange register.
The mount ring and native register remain open; the Pentax ring measurement
is a comparison, not a new ABBE ring specification.

### Use of the floor space

**Owner direction: use the available lower-body space before adding side
width.** The geared rotary film motor's first placement study is below
the right take-up spool, behind the forward battery grip. Compare a mirror
VCA and linkage on the front central floor with the earlier side-mounted
rotary VCA. Put shutter drivers and isolated emergency closing-energy
hardware toward the rear central floor. These are adjacent packages,
not a shared volume counted repeatedly; actual envelopes remain open.

Preserve the tripod insert and continuous chassis load paths, film/gate
keep-outs, drive couplings, battery access, wiring, heat paths and service
removal. Verify mirror registration, linkage compliance/backlash,
vibration, power-loss closure and the complete 500 ms cycle before choosing
the floor arrangement. See [mirror-drive comparison](mirror.md#floor-mounted-mirror-drive-comparison).

Moving the side mirror VCA alone does not subtract 18 mm from overall
width: its reference pocket already lies inside the 164 mm rear-body span.
The [narrower shutter comparison](shutter.md#narrow-core-and-floor-actuator-comparison)
instead studies approximately **86 W × 120 H mm** with vertical 56 mm
travel, giving a conditional **150 mm rear span / 168 mm overall width**
with the current grip placement. That increases curtain speed/force and
uses more height; floor clearance could increase body height or depth.
Keep 175 × 140 × 90 mm as the current outer study until the alternative
has a complete optical, actuator, structural and service fit.

Prove width with printed outer shells and actual hand/lens models, and
prove internal fit with film, spool, shutter and mirror models on common
datums. Retain necessary structure, service access and calibrated optical
alignment. A successful silhouette alone is not a compact functional camera.

## Professional grip and battery

Owner direction, October 10, 2026: the substantial **right-hand grip is
built into the body**, with a continuous aluminum structural backbone.
It houses the **removable protected battery pack** and carries the body
and heavy lens through the chassis. It is not a bolt-on motor-drive grip.
Battery doors, skins and cosmetic panels remain non-load-bearing.

The grip needs a rounded forward palm/finger form, rear thumb support,
secure texture and deliberate index-finger shutter/wheel access. Provide
room for the middle/ring/little fingers between grip and mirror/mount
projection, including the largest intended lenses. Avoid a hard ledge
or pinch point at the base of the recess. Plate/cable/lug positions must
not occupy that space. Small increases, including approximately 3 mm
where useful, are acceptable to improve comfort and practical manufacture.

Use modular printed grip/neck spacers to compare 23/26/30 mm channels,
curvature and shutter angle without remaking the central optical mock-up.
Test smaller and larger hands, bare hands and realistic photographic
gloves, portrait rotation, one-handed controls, two-handed support,
tripod mounting and a representative heavy-lens dummy. Record actual
hand measurements and task results; do not label a gap "large-hand safe"
from one designer's hand. General human-fit methodology is supported by
[NASA's Human Integration Design Handbook](https://www.nasa.gov/human-integration-design-handbook/);
its population data do not establish an ABBE camera clearance.

**Integral left support, owner refinement October 11, 2026:** form a
**12 mm-wide × 5 mm-deep bump** in the left body shoulder, with a
textured surface or rubber coating. Width is transverse; depth is forward
projection from the recessed shoulder, including the finish. The bump
is part of the body shape, replacing the optional outboard carrier.
It stays inside the body width and does not extend ahead of the central
mirror/mount nose. Its vertical extent and contour remain hand-fit studies.
Rounded edges may improve a second-hand hold and minor contact cushioning.
The rubber finish remains nonstructural. Compare material hardness,
compression, grip when wet, aging, adhesion/retention and cleaning; keep
it clear of the film-loading door opening, strap anchors, tripod controls and RF/ports.
It does not establish a drop rating or isolate the precision chassis.
Validate its contour and finish on the narrower mock-up; it is a proposed
body feature, not a qualified material or priced production selection.

The grip pack needs keying, robust contacts, retention, swelling/thermal
allowance and accessible replacement. Body charging, external power,
BMS/protection and clean logic/viewing rails remain required. Capacity,
peak current, charge rate, runtime and thermal limits follow measured
camera loads; a cell format's nominal size alone does not establish fit.

## Structural chassis and manufacturing baseline

Use a dedicated precision CNC-machined **6061-T6 aluminum chassis** with
controlled lens-mount, mirror/pivot, screen/relay, shutter and film-plane
references; tripod interface, integral grip backbone and major-subassembly
mounts form continuous load paths. Heavy lenses load that structure,
not cosmetic covers or battery closures.

Use local steel/wear-resistant inserts where justified. Consider 7075,
casting or other structural materials only with analysis/test and actual
manufacturing evidence. Preserve access for bearings, wear surfaces,
light seals, mechanism replacement, controlled shims and optical calibration.

At fewer than roughly **300 bodies in the first-year manufacturing
study**, CNC aluminum remains the lower-cost established planning route
relative to magnesium mold/casting setup. Near-net aluminum/magnesium
casting plus CNC finishing is a later demonstrated-volume option requiring
supplier/tooling/yield/revision evidence. High-pressure die-casting is
not assumed. The 645 chassis is not widened to share a casting with 67.

Start with printed holders and body/grip mock-ups, then outside precision
parts where measurement requires them. CNC ownership is a later workshop
investment. Release no production toolpath from these concept dimensions:
controlled CAD/drawings, material/temper, datums, tolerances, workholding,
postprocessor, simulation and inspection are required first.

## Exterior construction

Replaceable panels/grip surfaces may use appropriate aluminum, magnesium
or reinforced polymer, with deliberate texture, seals and accessible
fasteners. Skins and the candidate left support are nonstructural;
precision references remain in the chassis. Provide an intentional
RF-transparent region if required by the radio, rather than relying on
an aluminum shell to pass RF. Back/display/ports/battery doors need
qualification without claiming weatherproofing from their presence.

## Low-volume production objective

Hundreds of cameras per year can be commercially meaningful. Select the
lowest-complexity qualified parts/processes that meet requirements with
margin and a credible service/supply plan. Production hardware must be
robust and traceable; development modules/breadboards can prove a lab
experiment but do not become professional assemblies by default.

Prototype camera material costs, optional paid engineering, workshop
investment and later commercial qualification remain separate in
[build.md](build.md). Custom mirror/shutter F15–F17 are Q until itemized;
public prices/planning allowances are not quotations or retail margin.
The new grip/support shape needs actual material and machining estimates,
not an assumed cost saving from printed bounding blocks.

## Product verification and open decisions

| Gate | Product evidence required |
| --- | --- |
| Optical / mount | Resolve short-register versus roomy-box conflict; full-field native/adapted-lens ray clearance, screen-to-film focus, grain rejection and replacement calibration. |
| Viewing / single MCU | Compatible actual sensor/bridge/panel chain, bounded RAM/CPU/DMA, readable overlays, eyepoint/diopter and measured latency under full camera load. |
| Shutter / mirror | Full aperture, local exposure accuracy/uniformity, sync, covered return, safe abort, vibration/settling and repeated real-roll 2 fps operation. |
| Transport / records | Start alignment, spacing/count, final winding, real paper/film variability and honest recovery from slip/stall/power loss. |
| Grip / body fit | Measured bare/gloved large-hand finger clearance with actual lens envelopes, control reach, structural load and pack/spool/service clearance. |
| Power / film safety | Cold/aged-pack peaks, safe charging/transitions, reserve sizing, abrupt pack removal, independent closure and pre-unlock lens protection. |
| Metadata / maintenance | Persistent known/uncertain frame state, actual offline export/pairing, profile editing and recoverable updates without a mandatory companion. |
| Professional release | Endurance sample/failure/service basis, mass/balance, supported operating range, ingress/drop/corrosion, supply lifecycle and production test/calibration. |

Still open: mount/throat/register and native lens prescription; actual
mirror size/pivot and relay optics; actuator force/torque and emergency
energy; EVF/rear panel/interface/memory; metering range/patterns; exact
controls/drive/timer semantics; pack/charging/runtime; final outer dimensions,
mass, materials and tolerances; external connectors/flash protocols;
storage/export/security/update schema; environmental and service ratings.

The detailed functions above preserve the platform's product intent.
Native-lens actuation, powered adapters, advanced gaze/recognition,
film-edge writing and commercial qualification do not become complete-
prototype cash merely because they are described here.

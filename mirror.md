# ABBE Primary Mirror Design

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL — PROPRIETARY ENGINEERING DESIGN STUDY**

Revision r08 — October 11, 2026. First implementation: ABBE 645.
Status: preliminary mechanism and verification specification; no released
CAD, chosen actuator SKU, demonstrated settling time or measured focus error.

## 1. Scope and requirements

Design one full opaque reflex mirror with controlled rise/return, active
deceleration and repeatable optical registration. Owner refinement favors
**VCA mirror drive** alongside the required VCA shutter, superseding the
earlier spring-rise/electromagnetic-release/geared-return study. A rotary
voice coil or limited-angle torquer at a fixed pivot is the preferred
first investigation; compare floor-mounted VCA/linkage under the owner's
latest packaging direction. Actuator selection and feasibility remain open.
Retain the **2 frames/second complete-camera target**.

Mirror down: taking lens → mirror → matte focusing screen → fixed reduction
relay → one CMOS. Mirror up: taking lens → [custom shutter](shutter.md) →
film. The screen remains the viewing-path image plane. There is no second
mirror, sub-mirror or separate autofocus sensor.

[Shared architecture](ABBE_Shared_Architecture.md) controls the optical
interfaces. This document owns the primary mirror mechanism beneath them.
The mirror is not the sole film-protection shutter.

| Classification | Current basis |
| --- | --- |
| Confirmed requirements | One opaque mirror; clear exposure path; repeatable screen/film focus agreement; vibration mitigation; same MCU; 2 fps integrated cycle. Owner prefers VCA actuation. |
| Engineering hypotheses | Fixed pivot; side rotary VCA versus floor-mounted VCA/linkage, bidirectional current drive and angle feedback, shaped rise/return and active braking, mechanical retention; 35 ms rise, 20 ms settle and 60 ms return. |
| Validated measurements | None. Settling and registration must be measured with the actual optical/mechanical assembly. |

## 2. Mechanical arrangement

Use a lightweight rigid mirror carrier on two supported pivot bearings,
with a rotary VCA/limited-angle torquer beside or around the pivot axle.
Characterize torque versus angle, electrical headroom and magnet/coil
envelope before claiming a slim fit. The drive must not become the sole
precision bearing or optical datum by assumption.

The same VCA controls rise, deceleration and return with measured angle/
velocity feedback; no spring recharge or separate return motor is assumed.
Retain endpoints mechanically to avoid continuous holding current.
Compare a floor-mounted linear VCA with a short linkage alongside the
side rotary arrangement to use lower-body space. Define its changing
lever arm, compliance, lost motion and reflected inertia explicitly.

| Assembly | Design responsibility |
| --- | --- |
| Mirror/substrate | Front-surface reflective optical element, opaque backing and stiff carrier; validate flatness, mass, coating and mounting distortion. |
| Pivots/bearings | Controlled coaxial datums, adequate load margin, low play and service replacement. |
| VCA / transmission | Rotary direct drive first; actual torque-angle range, magnet/coil mass, guides and optional linear-linkage comparison. |
| Driver / feedback | Bidirectional regulated current; calibrated feedforward plus angle/velocity feedback, current limits and bounded control latency. |
| Return / retention | Same VCA for controlled return; mechanical endpoint retention without continuous coil power; no separate cocking drive. |
| Up brake/catch | Active deceleration before terminal stop; backup bumper/catch, retained clearance and measured rebound. |
| Down brake/registration | Brake before contact, then establish repeatable position on controlled hard datum. |
| Sensors/light control | Actual up/down sensing, baffled wiring and viewing-compartment light seals. |

Investigate VCA magnet/coil, feedback and retention packaging beside the pivot on
the mirror-box wall. Do not occupy the battery cavity or obstruct the
screen/relay above the mirror. Left/right placement depends on spool,
shutter, lens-clearance and service-access CAD.

The nominal down angle is approximately 45 degrees, but the controlled
optical datum and ray trace set the exact position. Calculate the up angle
from the full swept envelope and taking-lens rays. A raised mirror need
not touch or seal flat against the ceiling. Provide an independently
designed light-control interface where the viewing cavity needs closure.

Develop the envelope with mirror corners, carrier, wiring, actuator/catches,
lens rear elements, shutter cartridge, screen and film bow represented.
No mirror dimension is released simply from nominal negative size.

Owner packaging direction: accept a small body increase, such as 3 mm
where useful, instead of extreme packing or unnecessary pocket tolerances.
Provide actuator/feedback, wiring, stop adjustment and fastener access around
the controlled mirror envelope. This does not relax pivot/stop optical
registration or permit mirror sweep to consume the shutter reservation.
All formal equations below use LaTeX with their plain text equivalents.

### Proposed 645 mirror-box envelope and isometric drawing

**Compact-body status, October 11, 2026:** the following is the earlier
bench/dummy reservation, not a minimum camera box. Owner direction now
targets body width below 178 mm, a 40 mm rear body and an initial 90 mm
total depth excluding the mount ring. The [compact body diagram](diagrams/ABBE_645_Body_Grip_Study_r05.svg)
uses a 74 mm-wide outer nose comparison, not a demonstrated mirror-shell fit.
The old 96 mm serial front-to-film stack cannot meet that total depth.
Recompute full-field mirror coverage, actual parked/swept geometry,
screen path and shutter stack before assigning smaller shell dimensions.
The 18 mm mirror-actuator pocket remains a comparison, not a selected
actuator; its hardware is separate from relocated shutter electronics.
Latest owner direction is portrait: 41.5 mm horizontal × 56 mm vertical,
with left-to-right film feed. The earlier landscape instruction is
superseded. The old coupon and carrier below were compared against the
shorter landscape height and do not establish portrait-field coverage.
Rework the full-field ray/sweep model before changing body or mirror dimensions.

For an orthographic 45-degree projection comparison only:

$$
h_{\mathrm{coupon,comparison}}=
\frac{56\,\mathrm{mm}}{\sin(45^\circ)}\approx79.2\,\mathrm{mm}
$$

~~~text
coupon_length_for_56_mm_orthographic_projection = 56 / sin(45 degrees) ~= 79.2 mm
~~~

The grey box is the plain text version of the equation above.

This is not a released mirror size or a bound replacing full lens/field/
pupil ray tracing. It shows why the old 60 mm coupon and 62 mm carrier
cannot simply be relabeled as a fitted portrait mechanism. The isometric
below is retained as an earlier bench reference; coverage and parking
need a new controlled model.

### Floor-mounted mirror-drive comparison

Owner directs using available floor space: place the geared rotary film
motor below the take-up spool and compare the mirror VCA below the
central mirror/shutter area. These remain separate drives and occupied
regions. Compare a linear VCA with a positive linkage to the mirror pivot
against the earlier side-mounted rotary VCA. A rotary actuator below the
pivot also needs a transmission; moving the side actuator unchanged is
not a complete mechanism. Do not commit a motor/coil size before inertia,
force/stroke, linkage ratio, back EMF and swept-volume measurements.

Prefer the front central floor under the mirror for the actuator/linkage
study and the rear floor for shutter drivers/isolated closing-energy
hardware. Account for tripod insert, chassis webs, film/gate keep-outs,
motor coupling, battery interfaces, wiring, heat and service removal.
An actual common floor can contain adjacent packages; it cannot count the
same space twice. The side-VCA comparison remains until the floor variant
passes clearance, optical registration, backlash/compliance, vibration,
power-loss recovery and 500 ms cycle checks.

Relocation may slim the central projection, but the side mirror VCA is
already inside the 164 mm rear span of the current 175 mm body study.
It therefore does not directly subtract 18 mm from overall width. The
narrow vertical-travel shutter alternative in shutter.md studies a
conditional 168 mm body width, trading core height and actuator load;
its floor fit and mirror optical depth remain open.

For the earlier landscape bench/dummy comparison, retain a **90 mm wide ×
75 mm high × 75 mm deep mirror-box shell**. Reserve an additional
**18 mm beside it** for the preferred rotary VCA/feedback/retention
study and **35 mm above it** for the screen holder, fixed reduction
relay and viewing CMOS. The combined mirror/viewing block is approximately
**108 × 110 × 75 mm (width × height × depth)**. These are deliberately
roomy packaging hypotheses, not released body dimensions or an optical
prescription. No chosen actuator or relay has been shown to fit.

![Earlier landscape-height mirror bench reference, not a fitted portrait assembly: isometric cutaway with side VCA and viewing allowances](diagrams/ABBE_645_Mirror_Box_Isometric_r01.svg)

*Figure r01 — earlier landscape bench/dummy mirror-box comparison,
not a fitted portrait assembly. Front/roof
surfaces are removed for visibility. Grey shows the down carrier; blue
shows its parked outline and swept front edge. The upper viewing block,
green VCA pocket and rear shutter are space studies. The central light
path is illustrative; this drawing is not a full-field ray trace.*

[Editable draw.io source](diagrams/ABBE_645_Mirror_Box_Isometric_r01.drawio).
The SVG embeds the same editable vector diagram; open either locally
in draw.io. Faces, edges, dimensions and labels are separate editable
objects; the mirror is not a flattened bitmap.

| Region / parameter | Proposed mock-up value | Basis and qualification gap |
| --- | --- | --- |
| Mirror-box shell | 90 × 75 × 75 mm | Excludes mount flange, rear shutter/film assembly, side VCA and upper viewing module. |
| Shell wall allowance | 3 mm nominal | Leaves an idealized 84 × 69 × 69 mm cavity; ribs, bearings, fasteners and machined datums still need their own fit/stiffness model. Not a machining tolerance. |
| Carrier dummy | 60 mm wide × 62 mm along swing × 2 mm thick | Geometry/inertia placeholder; not a selected mirror, substrate thickness or optical coverage guarantee. |
| Reflective-area coupon | 58 × 60 mm earlier landscape comparison | At 45°, its simple vertical projection is about 42.4 mm; this does not establish coverage of the 56 mm portrait height. Full lens/field/pupil ray tracing determines the actual area; frame projection alone is insufficient. |
| Pivot / endpoints | Rear upper supported axis; nominal 45° down, near-horizontal parked comparison | Fixed pivot first. Final up angle, bearing/catch volumes and exposure-ray clearance remain open. |
| Side actuation allowance | +18 mm width; drawn local pocket approximately 18 × 38 × 37 mm | Rotary VCA, angle feedback, bearings/catches and harness access; actual torque-angle requirement and assembly envelope must fit or enlarge/rearrange it. Driver placement remains open. |
| Upper viewing allowance | 90 × 35 × 75 mm | Screen holder/shims, relay, CMOS board, baffles, wiring and access. Reserve block does not select focal lengths, working distance or sensor board dimensions. |
| Combined mirror / viewing reservation | 108 × 110 × 75 mm | Bounding block for this arrangement only; excludes EVF eyepiece/display, film spools, grip/battery and rear enclosure. |
| Rear interface gap | 3 mm trial allocation | Separate mirror/shutter keep-outs, mounting/light control; prove swept clearance rather than relying on the number alone. |
| Shutter / film-side allowance | 16 mm shutter core plus 2 mm to film reference | Uses the compact shutter study, not a measured installed stack. The film-side gap must be derived from blade clearance, gate/film bow and optical rays. |

For shell dimensions $W_b$, $H_b$, $D_b$, side allowance $A$ and upper
viewing allowance $U$:

$$
\begin{aligned}
W_{\mathrm{module}}&=W_b+A=108\,\mathrm{mm} \\
H_{\mathrm{module}}&=H_b+U=110\,\mathrm{mm} \\
D_{\mathrm{module}}&=D_b=75\,\mathrm{mm}
\end{aligned}
$$

~~~text
module_width  = shell_width + side_allowance = 90 + 18 = 108 mm
module_height = shell_height + upper_allowance = 75 + 35 = 110 mm
module_depth  = shell_depth = 75 mm
~~~

The grey box is the plain text version of the equations above.

**Swept-dummy check:** in the drawing's local coordinates, depth $d$
increases rearward from the shell front and height $z$ upward from its
floor. Place the neutral carrier hinge at $d_p=69\,\mathrm{mm}$,
$z_p=52\,\mathrm{mm}$. With carrier length $\ell=62\,\mathrm{mm}$ and
angle $\phi$ below horizontal, its leading edge follows:

$$
\begin{aligned}
d_{\mathrm{edge}}(\phi)&=d_p-\ell\cos\phi \\
z_{\mathrm{edge}}(\phi)&=z_p-\ell\sin\phi,
\qquad 0\leq\phi\leq\frac{\pi}{4}
\end{aligned}
$$

~~~text
leading_edge_depth(phi)  = pivot_depth - carrier_length * cos(phi)
leading_edge_height(phi) = pivot_height - carrier_length * sin(phi)
phi ranges from 0 radians (parked comparison) to pi/4 radians (down)
~~~

The grey box is the plain text version of the equations above.

The neutral leading edge spans approximately 7–25.2 mm in depth and
8.2–52 mm in height. This supports the 75 mm shell-depth starting block;
65 mm would not contain this dummy horizontally with the proposed walls
and practical clearance. The drawing checks idealized carrier geometry,
not real bearings, lens intrusion, deflection, hinge offsets, tolerances
or exposure-ray clearance. Extend the model through the actual up angle
and thickness before accepting the envelope. Screen height must satisfy
the folded-path equation below, not an arbitrary ceiling position.

**Mount/register gate:** a simple serial arrangement with the flange at
the shell front would put the film reference at:

$$
D_{\mathrm{serial}}=D_b+g_{\mathrm{interface}}+D_{\mathrm{shutter}}
+g_{\mathrm{film}}=(75+3+16+2)\,\mathrm{mm}=96\,\mathrm{mm}
$$

~~~text
serial_front_to_film = shell_depth + interface_gap + shutter_depth + film_gap
                    = 75 + 3 + 16 + 2 = 96 mm
~~~

The grey box is the plain text version of the equation above.

This is a **packaging conflict to resolve**, not a proposed 96 mm native
flange register. That serial study cannot fit the earlier 55–58 mm
register range or establish the listed legacy-adapter opportunities.
Do not freeze the mount, abandon adaptation or claim that this mock-up
is a feasible complete optical design. Compare actual ray-envelope mirror
sizes, pivot position/parking angle, shutter depth/placement and, only
if needed, retracting geometry. A smaller mirror may be sufficient for
the real converging ray bundle; simply clipping a full-frame rectangle
to fit is not acceptable. Retain the native-optics-first rule.

**Body-shape implications:** this block drives the front cavity and upper
viewing housing, while the shutter's 100 mm core height and 130 mm combined
width can govern the lower/rear body. They do not add directly to mirror
width or height. Overlay both assemblies on one optical axis and film
datum, then place spool chambers, structural grip/battery, EVF eyepiece,
controls and back. The 108 × 110 × 75 mm mirror block is not the complete
camera envelope. A taller relay prescription or larger VCA can enlarge
it; a measured smaller ray-envelope mirror may reduce it.

### Clearance and inertia work sequence

No released mirror dimensions, carrier mass model or torque requirement
exist yet. First map the mount/film/screen datums, lens rear-element and
ray envelopes, shutter keep-outs and mirror swept corners. Test a fixed
pivot before adding sliding/retracting hinges; move the axis only after
assessing viewing calibration, mount register and chassis load paths.
If it cannot clear qualified lenses, compare a retracting mechanism with
its added joints, tolerances, inertia and calibration burden explicitly.

Then model the mirror/substrate, carrier, attachments and moving actuator
parts; calculate inertia about the proposed axis, set a bounded motion
profile and size torque/current/voltage/braking. Iterate geometry and
inertia together. Leave clearance below the focusing screen for deflection,
air movement, tolerances and catches; parking against the screen or ceiling
is not an optical datum. Verify with an inertial dummy before moving optics.

### Why no AF sub-mirror is required

The supplied dual-mirror proposal assumes a semitransparent main mirror,
a floor-mounted phase-detection AF sensor and optical-prism metering.
That conflicts with the established opaque-mirror/screen/relay/one-CMOS
architecture. Metering and contrast/peaking use the screen-derived CMOS
image; reliable feedback still requires grain rejection and film-plane
agreement. Numeric signed defocus or phase AF is not established.

Keep the single opaque primary mirror. No 60/40 splitter, AF sub-mirror,
floor AF array or pentaprism is added. Restoring a dedicated phase-AF path
would require a separate owner-directed optical/electronics redesign.
[Canon's DSLR description](https://global.canon/en/technology/canon-tech/tech/dslr/)
documents main/sub-mirror coordination in that different architecture;
it does not establish that ABBE needs it. A nonoptical counter-moving
mass is a separate vibration study, not a second AF mirror.

## 3. Vibration reduction by design

The goal is to reduce excitation during launch and impact, then establish
how long the camera actually needs to settle.

1. **Size torque from inertia and geometry.** Include carrier, moving
   actuator parts, gravity/orientation and friction; avoid maximum-current launch.
2. **Shape current/torque and jerk.** Use a bounded trajectory and actual
   angle feedback; accelerate smoothly and actively decelerate before stops.
3. **Control braking energy.** Size driver/clamp paths and thermal limits;
   verify current/voltage headroom and optional passive damping as needed.
4. **Separate damping from registration.** A replaceable resilient bumper
   can absorb energy, but a controlled hard datum establishes the down
   optical angle. Elastomer compression/creep is not a calibration reference.
5. **Capture rebound.** Up retention must prevent the mirror dipping into
   the exposure path after the up sensor first changes state.
6. **Keep the optical structure rigid.** Soft-mounting the mirror box can
   move the viewing plane relative to film. Isolate cosmetic panels,
   cables and incidental rattle while preserving the datum chain.

Investigate damping temperature dependence, aging, drag, lubricant/
particle migration and magnetic interference with other sensors.
Do not import a bulky industrial damper as a camera part without size,
life, supply and response evidence.

A counterweight/counter-rotating element is a later measured option only
if lightweight motion and braking cannot meet blur/settling requirements.
It adds mass, space and another tolerance/phase relationship; no second
optical mirror is introduced.

Acceleration and braking transfer reaction torque to the chassis. Active
deceleration can reduce impact/bounce, but cannot establish zero vibration
or instant focus recovery. Retain a measured settling policy and an
optional longer mirror-up delay. The quoted 12 ms rise/2 ms braking/15 ms
exposure start is not an ABBE target or measurement; 35/20/60 ms remains
the conservative study allocation until instrumented results revise it.

Nikon documents mirror-up and exposure-delay features as vibration
suppression techniques. They support allowing settling time; they do not
establish that ABBE will settle in 20 ms. [Nikon reference](https://imaging.nikon.com/imaging/support/digitutor/d850/techniques/201703_20_09_sl.html).

## 4. First-order sizing and calibration equations

For a rotating carrier, use measured mass distribution:

$$
\begin{aligned}
J&=\int r^2\,dm \\
J\ddot{\theta}&=\tau_{\mathrm{VCA}}(\theta,i)
-\tau_{\mathrm{friction}}-\tau_{\mathrm{gravity}}(\theta) \\
\tau_{\mathrm{VCA}}&\approx K_\tau(\theta)i
\end{aligned}
$$

~~~text
J = integral(r^2 * dm)
J * angular_acceleration =
    VCA_torque - friction_torque - gravity_torque
VCA_torque ~= torque_constant(angle) * current
~~~

The grey box is the plain text version of the equations above.

Gravity changes with camera orientation. Evaluate landscape, portrait,
upward and downward shooting, not just one bench posture. Size the
same actuator for rise and return against worst-case resistance.
VCA torque is signed and includes active braking; add any passive damper
torque separately. A linear VCA route uses the actual angle-dependent
moment arm. Torque constants and their usable ranges remain unmeasured.

For a first ideal symmetric triangular angular-velocity profile through
angle $\Delta\theta$ in motion time $t_{\mathrm{move}}$:

$$
\alpha_{\mathrm{peak}}=\frac{4\Delta\theta}{t_{\mathrm{move}}^2},
\qquad \omega_{\mathrm{peak}}=\frac{2\Delta\theta}{t_{\mathrm{move}}}
$$

~~~text
peak_angular_acceleration = 4 * motion_angle / motion_time^2
peak_angular_speed = 2 * motion_angle / motion_time
~~~

The grey box is the plain text version of the equations above.

This initial sizing profile has abrupt acceleration transitions.
Replace it with a bounded-jerk trajectory and recalculate peak torque,
rise time and driver headroom before qualification; it is not a commanded
motion profile or evidence of a particular rise/settling time.

For terminal stopping:

$$
E_{\mathrm{rot}}=\frac12 J\omega^2,\qquad
\bar{\tau}_{\mathrm{brake}}\geq
\frac{E_{\mathrm{rot}}+E_{\mathrm{drive,remaining}}}
{\Delta\theta_{\mathrm{brake}}}
$$

~~~text
E_rot = 0.5 * J * angular_speed^2
average_brake_torque >=
    (E_rot + remaining_drive_energy) / braking_angle
~~~

The grey box is the plain text version of the equations above.

Angles are in radians. This is a work/energy estimate; it does not size
peak contact force or guarantee no rebound. Use the measured trajectory
and structural compliance for the actual brake/catch design.

A small mirror-angle error doubles reflected-ray angular error:

$$
\Delta\alpha\approx2\Delta\theta,\qquad
\Delta s\approx2d\Delta\theta
$$

~~~text
reflected_ray_angle_error ~= 2 * mirror_angle_error
screen_ray_shift ~= 2 * mirror_to_screen_distance * mirror_angle_error
~~~

The grey box is the plain text version of the equations above.

This illustrates sensitivity; screen shift alone is not the complete
focus/tilt tolerance stack. Optical analysis and measured film-plane
agreement set allowed mirror angle, pivot play, screen height and tilt.

For the ideal central folded path in air:

$$
d_{\mathrm{flange\to mirror}}+d_{\mathrm{mirror\to screen}}=d_{\mathrm{flange\to film}}
$$

~~~text
flange_to_mirror + mirror_to_screen = flange_to_film
~~~

The grey box is the plain text version of the equation above.

The CMOS position is determined separately by the reduction relay.
Calibrate the mirror/screen against the film datum across the field;
a sharp image of screen grain is not scene-focus agreement.

## 5. VCA control and failure behavior

Initial VCA study:
1. In unpowered idle, a mechanical catch retains the down position.
2. Before capture, verify shutter protection/reserve, angle feedback and
   controlled disengagement of endpoint retention.
3. Command the bounded rise/current profile, actively brake and confirm
   full up clearance plus qualified settling before shutter opening.
4. Up retention holds the mirror without relying on continuous coil power.
5. After shutter coverage is confirmed, command bounded return/deceleration,
   establish the down optical datum and verify retained registration.

Power loss must inhibit new shutter opening and prioritize the shutter's
independent closing-energy path. Analyze midstroke mirror drift/fall and
retention in every orientation so it cannot obstruct emergency curtain
closure or strike film/screen. Any necessary emergency mirror restraint/
parking energy becomes part of the safe-stop budget; a routine full
mirror return does not. A fault cannot command a VCA against a captured
mirror. Catch release, backup stops and current/feedback plausibility
need their own instrumented rig.

On a jam, loss of down registration or sensor disagreement, stop the
drive and inhibit further exposures. Following an interrupted capture,
retain uncertainty until physical state and frame journal agree.
Do not force the mirror down while curtain motion or clearance is unknown.

On low-power shutdown or lens-release request, body-shutter coverage has
priority over routine mirror return or viewing restart. Do not
spend the shutdown reserve on those motions. The mirror may remain
mechanically captured up with the shutter covered; returning it is a
subsequent powered recovery after state/clearance checks. It is never the
sole film seal during lens removal or unpowered storage. Follow
[shutter shutdown](shutter.md#battery-reserve-and-film-safe-shutdown) and
[lens-removal interlocks](shutter.md#lens-removal-interlock).

The same MCU handles the sequence. Hardware motion permissions,
watchdog shutdown and current limits remain independent of image/UI task
progress. Validate inductive clamps and current decay against actual
motion timing and EMI. Prove control-loop bandwidth/latency under full
viewing/UI/DMA load without restoring an extra camera-control MCU.

## 6. Settling, viewing and 2 fps

The shared 500 ms budget is in [shutter.md](shutter.md#8-complete-camera-2-fps-timing-budget):
35 ms rise, 20 ms initial settling, 60 ms return/down settling.
These allocations are hypotheses, not measured guarantees.

An up switch means geometric clearance, not vibration settled. Establish
a settling policy from synchronized displacement/accelerometer and
image-sharpness measurements. Initially use a conservative measured
worst-case delay across qualified conditions. A vibration sensor may
later support bounded adaptation; it cannot infer optical alignment.

Provide an optional longer mirror-up/settling mode for critical work,
with its actual delay and loss of 2 fps clearly reported. The standard
cycle still must meet the owner target under qualifying conditions.
If 20 ms proves inadequate, redesign motion/braking or revise allocations
before claiming that target.

EVF receives no current scene while the mirror is up. Freeze or blank
with clear capture status; resume only after down-position registration
and fresh sensor data. Qualify acquisition settings for the available
viewing window. A 100–200 ms low-light metering integration is not assumed
to fit every fast-burst cycle; keep stale measurements labeled and
use only validated supported sampling modes.

For 16 frames at 2 fps, one cycle per frame occupies approximately 8 s.
Qualify repeated full-roll bursts, coil/damper temperature and bearing/
stop behavior; roll length does not establish service life.

## 7. Cross-format derivatives

Reuse qualified VCA control, feedback/safety interface,
firmware state machine and calibration methods. Parameterize mirror
width/height, pivot, actuator/transmission, stops and clearance from the format's
ray envelope and chassis.

For a geometrically similar mirror/carrier of unchanged thickness:

$$
m'\approx\lambda^2m,\qquad J'\approx\lambda^4J
$$

~~~text
mass_new ~= lambda^2 * mass
inertia_new ~= lambda^4 * inertia
~~~

The grey box is the plain text version of the equations above.

If thickness also scales by $\lambda$, inertia instead scales approximately
as $\lambda^5$. These simplified laws explain why a proportionally larger
mirror can need substantially different VCA/brake torque at the same
rise time. Nonuniform format changes require the actual mass model.

Derive the 67 mirror from the 645 mechanism family, then revalidate swept
volume, rear-lens clearance, inertia, damping, actuator headroom, down-position
focus, vibration and cycle time in its dedicated body. Do not enlarge
the 645 chassis or transfer its results without a format-specific test.

## 8. Bench verification, inventory and release

| Stage | Test | Evidence |
| --- | --- | --- |
| M0 — VCA/retention coupons | Torque versus angle/current, angle feedback, current slew, catch loads and braking energy. | Driver headroom, temperature, passive/midstroke safety, wear and orientation effects. |
| M1 — inertial carrier rig | VCA and measured mirror-equivalent mass/inertia; current/angle traces. | Rise/return trajectory, reactions, braking and rebound; tune before risking optics. |
| M2 — optical 645 rig | Real mirror/screen/relay with independent film-plane reference. | Full-field focus agreement and down-position repeatability after cycling. |
| M3 — coupled capture | Mirror plus custom shutter, rigid film datum and representative lens loads. | Clearance, measured settling/blur, light control and abort/restart. |
| M4 — full-roll 2 fps | Real transport, battery and concurrent MCU viewing tasks. | 500 ms intervals, fresh viewing restart, repeated bursts and worst-case current/heat. |
| M5 — larger-format variant | Parameterized geometry and dedicated calibration fixture. | Repeat all geometry, vibration, focus and fault tests. |

Initial screening: record at least 100 consecutive cycles per tested
condition, repeat optical registration at defined intervals, and retain
every failure. This screens assembly behavior; professional lifetime,
drop/environmental limits and statistical qualification remain separate
requirements to establish. Test voltage and temperature across explicitly
declared study conditions before selecting final supported limits.

Use accelerometers at the mirror box and film reference, plus optical
motion/blur measurement, to relate vibration to exposure quality.
Compare trajectory/current/braking and optional damping variants using the same support
and lens. Acceptance requires verified shutter-path clearance, no
exposure-path rebound, film-plane focus agreement within an established
optical error budget, and measured cycle performance. Absolute blur and
focus-error limits are open pending optical allocation; source presence
or a quiet mechanism alone cannot pass these gates.

F14 covers mirror/substrate/carrier-specific parts. F15 covers VCA,
current driver, angle feedback, optional transmission, braking/clamping,
retention, stops and sensing. Its earlier $60 E is a **legacy placeholder**, not a costed
assembly; mark Q and itemize this new scope. Avoid repeating bearings/
fasteners under F30. B14 is now Q for the VCA bench study,
not proof of a complete 2 fps mechanism.

Print noncritical carriers, covers and adjustable fixtures first.
Use independently rigid references and purchased pivots/inserts where
measurement demands them. Release controlled optical datums, material,
tolerance, actuator geometry, alignment method and inspection drawings before
precision fabrication or CAM.

Public damping reference: [ACE rotary-damper overview](https://www.acecontrols.com/us/products/motion-control/rotary-dampers.html).
It supports investigating rotary damping, not selection of a camera-sized
part or any ABBE settling claim.

VCA technology reference: [H2W motion integration](https://h2wtech.com/page/linear-stages)
includes limited-angle torque motors and feedback integration; no quoted
camera actuator or actual mirror torque is established.

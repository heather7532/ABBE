# ABBE Shutter Design

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL — PROPRIETARY ENGINEERING DESIGN STUDY**

Revision r13 — October 11, 2026. Portrait gate, horizontal short-side travel and floor-layout comparisons. First implementation: ABBE 645.
Status: preliminary design and verification specification; no released
CAD, selected curtain material, measured performance or qualified assembly.

## 1. Scope and owner decisions

Design a new body-integrated focal-plane shutter from the ground up.
Owner direction of October 10, 2026 supersedes the serviced-donor-first
and purchased-complete-module routes in earlier prototype planning.
Development proceeds without depending on an available complete shutter.
Purchased actuators, bearings, magnets, drivers and specialist-fabricated
curtain material remain legitimate components of our own mechanism.

Owner refinement now requires **direct VCA drive for vibration control**,
superseding the earlier exposure springs, release electromagnets/sears and
separate cocking motor. Each curtain is driven and returned electronically.
VCA force is electromagnetic, but this is a different mechanism from an
electromagnet releasing a spring. No particular actuator or vibration
performance is qualified. Retain a **2 frames/second complete-camera cycle**.
Owner refinement, October 11, 2026 sets the 645 objectives at
**30 s–1/4000 s plus Bulb and 1/125 s normal focal-plane flash sync**,
matching the historical Contax 645 benchmark. This supersedes the earlier
1/2000 s endpoint and 1/60 s sync goal/1/30 s fallback. Retain those slower
settings as development checkpoints, not an accepted lower product target.
The [Contax instruction manual](https://phsc.ca/repair/Contax/contax_camera_645.pdf)
(p. 93) specifies a 56 × 41.5 mm frame, 1/4000 s maximum and synchronization
at 1/125 s or slower: precedent for feasibility, not qualification of our
VCA mechanism. 1/16000 s remains outside scope. Owner direction also
adds optional interoperability with native lenses containing leaf shutters
for higher qualified flash-sync speeds. This supersedes deferring all
leaf-shutter interface design; a physical leaf-shutter lens remains an
optional separately costed lens program.
These are design objectives requiring qualification, not achieved ratings.

This document owns shutter implementation beneath the interfaces in
[shared architecture](ABBE_Shared_Architecture.md). Format-specific
apertures remain in the product specifications. [mirror.md](mirror.md)
owns the primary mirror. Owner changes are recorded here and synchronized
with the current documents; recovered v6 remains historical.

| Classification | Current basis |
| --- | --- |
| Confirmed requirements | Custom shutter; full nominal 56 × 41.5 mm 645 frame; independent VCA curtain drive; 1/4000 s design endpoint and 1/125 s normal flash-sync target; film protected during viewing/reset, low-power shutdown and lens removal; one camera MCU; 2 fps complete cycle at qualifying short exposures. |
| Engineering hypotheses | Two guided curtain packs, four blades per curtain as the first packaging study, current-controlled bidirectional VCAs with position feedback, active braking, mechanical covered-state retention, isolated emergency closing-energy storage and a 6 ms gate traverse. |
| Validated measurements | None. Dimensions, timing allocations and acceptance limits introduced below remain test hypotheses. |

The body remains usable with ordinary lenses through its focal-plane
shutter. A leaf-shutter lens adds a selectable capability; no higher
sync speed is assigned until the complete body/lens/flash path is tested.

## 2. Initial mechanical design

Develop a removable two-curtain cartridge immediately ahead of the film
gate. Curtain 1 covers the aperture in the ready viewing state; curtain
2 covers it after exposure. Both exposure edges travel in the same
direction. Each curtain has its own bidirectional VCA and position
feedback. Command matched opening/closing trajectories, actively brake
outside the gate, then return both curtains with verified continuous
coverage. Reset motion remains necessary; no spring recharge or separate
cocking motor is assumed.

**First VCA geometry study:** mechanically guided overlapping blade packs,
beginning with four blades per curtain. This replaces the rolled-curtain
first-bench priority as an engineering hypothesis for the direct-drive
study, not a released blade design. Retain travel along the 41.5 mm
dimension. Latest owner direction selects portrait framing, 41.5 mm
horizontal × 56 mm vertical, and left-to-right film feed. The initial
short-side shutter travel is therefore horizontal, superseding the
vertical-travel landscape study. Actual count/spacing remains unqualified.

Test traceable metal and composite blade coupons for opacity, fatigue,
dimensional stability, edge/attachment durability, mass and particulate
shedding. CNC machines make frames and carriers; satisfactory thin blades
require their own process/material evidence. Retain rolled opaque fabric
or thin flexible-metal curtains as a separately validated geometry
alternative; any such route must include winding-radius, tape, bending
life and rotating-inertia tests. Neither geometry is a drop-in substitute.

### Folding-blade count and storage study

Owner discussion, October 10, 2026: compare blade count against folded
storage space and mechanism complexity. For the first VCA blade-pack study, begin
with **four blades per curtain, eight blades total**, comparing three
and five per curtain before choosing a geometry. This is a design study,
not a selected material, thickness or released linkage geometry.

Each curtain uses a mechanically linked blade pack, driven as a unit by
one VCA. Two independent actuator channels control the opening and closing
curtains regardless of the number of blades.
Use paired linkage arms or equivalent positive constraint to keep blade
edges aligned and retain overlap throughout motion; no individual motor
or actuator is assumed for each blade.

For an idealized pack of $N$ equal projected blade extents along travel $h$, adjacent
overlap $o$, and end margin $m$ at each aperture end:

$$
Nh-(N-1)o\geq L+2m,\qquad
h_{\min}=\frac{L+2m+(N-1)o}{N}
$$

~~~text
N * h - (N - 1) * overlap >= L + 2 * end_margin
h_min = (L + 2 * end_margin + (N - 1) * overlap) / N
~~~

The grey box is the plain text version of the equations above.

Illustrative 645 comparison: $L = 41.5\,\mathrm{mm}$,
$o = 1.5\,\mathrm{mm}$ and $m = 1\,\mathrm{mm}$.
Overlap and margins are unvalidated study inputs; off-axis rays, blade
plane separation, skew, flex and manufacturing error set the actual values.

| Blades per curtain | Total for two curtains | Minimum ideal projected extent along travel per blade |
| --- | --- | ---: |
| 3 | 6 | 15.5 mm |
| 4 | 8 | 12.0 mm |
| 5 | 10 | 9.9 mm |

These heights indicate the lower bound for stacked blade storage, not
the height of a finished pocket or entire shutter. Linkage sweep, pivot
ears, acceleration/braking clearance, seals and supports enlarge the
envelope. Blade widths must cover $W$ plus side light-control allowances.

More blades can shorten folded storage along travel but increase pack
thickness, joints, overlap area, friction/wear opportunities and potential
skew. They do not shorten the exposure edge's aperture traverse. At
fixed material, width and thickness, additional overlaps also increase
sheet area and mass. Do not assume a smaller folded pack is a faster or
lighter mechanism.

Electronic timers replace mechanical speed-selection delays/escapements
and coordinate mirror/curtain/film states. They do not replace blade
guidance, positive reset coverage, braking or catches.
Compare complete three/four/five-blade cartridge CAD, measured motion,
opacity and installed inventory. Start with four; add a fifth only if
the measured packaging benefit justifies its added joints and layers.

[Nikon's shutter history](https://imaging.nikon.com/imaging/information/chronicle/rhnc11shut2-e/)
documents the F4's eight-blade shutter, blade arms, driving springs,
stopper magnets and braking. It supports this general mechanism study,
not suitability of a 35 mm shutter geometry/material for our 645 gate.

### Blade thickness, opacity and service life

Owner direction favors modestly thicker blades where measurements show
better durability, stiffness or light blocking while meeting the 1/4000 s target.
Do not minimize sheet thickness merely to pursue 1/16000 s or an extremely
thin cartridge. No blade material or thickness is selected; carbon/CNT
composites and coatings remain investigations. VCA drive is owner-selected;
its size, construction, stroke and control parameters remain unqualified.

Compare traceable material/thickness coupons for transmitted light across
the supported spectrum/EI, flatness, stiffness, edge and attachment wear,
fatigue, delamination where applicable and particle shedding. Test complete
packs for overlap/seam leakage: extra thickness alone cannot repair a gap.
Measure mass/inertia, acceleration/braking energy, blade interference,
timing and fogging before accepting a thicker variant. Retain practical
clearance and recalculate the pack stack and drive; no assumed life gain
or unchanged packaging accompanies a thickness increase.

### Complete four-blade packaging reservation

Owner direction: allow practical assembly and service space rather than
extreme packing. A small body increase, for example 3 mm where it removes
a difficult fit, is acceptable. This relaxes packaging pressure, not
curtain timing, blade alignment, light-seal or optical-datum requirements.

The earlier **130 mm wide × 110 mm high × 24 mm deep** reservation
included a separate cocking-drive pocket. Removing that motor, gears and
spring-release hardware gives us space to reconsider. The r09 VCA study
tests a **130 × 100 × 16 mm compact target**, with a shorter, shallower
driver/safety bay beside the unchanged 100 × 100 × 16 mm core block.
This is a packaging hypothesis, not a calculated actuator fit or a
released outer dimension. Keep the earlier roomy block available in
body mock-ups until complete actuator/feedback/closing-energy CAD and
bench measurements justify adopting the smaller one; enlarge either
block if necessary.

| Packaging comparison | Width | Height | Depth | Status |
| --- | ---: | ---: | ---: | --- |
| Earlier spring/cocking reservation | 130 mm | 110 mm | 24 mm | Conservative mock-up fallback; VCA fit still unproved. |
| Compact VCA study target | 130 mm | 100 mm | 16 mm | Shorter electronics/energy bay; all contents and thermal/service clearance must fit. |
| Conditional reduction | 0 mm | 10 mm | 8 mm | Only if the new bay and core pass the fit and performance gates. |

The reduction comes from retiring the deep cocking-motor pocket and
rearranging its replacement hardware, not from assuming thinner blades.
Blade material/thickness is still unselected; owner preference permits
thicker blades for opacity and service life. Gate size, folded coverage,
off-gate acceleration/braking and guide/linkage sweep still set core
width/height. VCA magnets, coils and feedback occupy real space, and
emergency closing energy may consume the reclaimed pocket. The 16 mm
depth is a trial allocation, not a demonstrated blade-stack thickness.

Use the owner-selected portrait gate, 41.5 mm horizontal × 56 mm vertical,
and horizontal 41.5 mm curtain travel for the initial comparison. Rotate
the core's storage/linkage arrangement, not just the displayed frame.
The separate side bay remains a reference reservation rather than a
required compact-body layout; compare distributed floor electronics.

![Portrait VCA four-blade shutter study with horizontal short-side travel and a reference side bay](diagrams/ABBE_645_Shutter_Packaging_r04.svg)

*Figure r04 — portrait gate and horizontal short-side travel. The compact
VCA target is shown alongside the earlier space reservation.
Blade-stack and actuator symbols are schematic; actual linkage sweep,
parked positions and physical fit remain open. Depth bars show separate
reservations, not a finished mechanical cross-section.*

[Editable draw.io source](diagrams/ABBE_645_Shutter_Packaging_r04.drawio).
The SVG also contains the editable diagram data. Open either file in a
local draw.io editor; regenerate the SVG preview after layout changes.

| Reserved region | Study allocation | Contents / assumptions |
| --- | --- | --- |
| Shutter cartridge core | Approximately 100 × 100 × 16 mm, retained budget | Both four-blade packs, end storage, linkages/guides, VCA envelopes, stops/catches, position sensing and structural/light-control plates; new fit unproved. |
| Left and right end-pocket bands | 27 mm each within core width | Begin with 13 mm projected blade extent along travel, 8 mm off-gate motion and 6 mm for catches/seals/mounting access; actual linkage sweep must fit. |
| Top and bottom mechanism bands | 20 mm each within core height | Blade transverse overlap, pivots/linkage, VCA magnet/coil and feedback volumes; verify full actuator and linkage travel, force and magnetic compatibility. |
| Core structural edges | 2 mm per side as an envelope input | Frame/plate allocation; stiffness, fasteners and datum distortion remain to analyze. |
| Compact integration pocket | 22 × 60 × 12 mm, trial allocation | Closing-energy store, isolation/override and additional feedback circuitry; no sized store or demonstrated fit. Retires the separate 22 × 75 × 22 mm cocking-drive pocket. |
| Local electronics pocket | 30 × 30 × 8 mm, retained budget | Two bidirectional current drivers, feedback interface and connectors; safety/energy hardware may require more space. Camera MCU remains on common assembly. |
| Compact service side bay | 30 × 100 × 16 mm, beside core | 30 mm driver region, 5 mm gap, 60 mm integration region and 5 mm total end allowance. Trial depths leave 8 mm beyond the driver board and 4 mm beyond the integration pocket for mounting/clearance; connectors, wiring and heat paths must fit. Excludes grip battery, film motor and mirror actuator. |
| Earlier service side bay | 30 × 110 × 24 mm, fallback | Retain in printed body studies until the compact target is proved; it is not an additional installed bay. |

For transverse-to-travel gate extent $W_g$ (56 mm vertically), travel
extent $L_g$ (41.5 mm horizontally), transverse-mechanism allowance $S$,
end-pocket allowance $P$, and edge-frame allowance $F$, the portrait
horizontal-travel core's body width and height are:

$$
W_c=L_g+2P+2F,\qquad H_c=W_g+2S+2F
$$

~~~text
core_width  = gate_travel + 2 * end_pocket_band + 2 * edge_frame
core_height = gate_transverse_extent + 2 * transverse_mechanism_band + 2 * edge_frame
~~~

The grey box is the plain text version of the equations above.

Here $W_c = (41.5 + 54 + 4)\,\mathrm{mm} = 99.5\,\mathrm{mm}$ and
$H_c = (56 + 40 + 4)\,\mathrm{mm} = 100\,\mathrm{mm}$,
rounded to a 100 mm core block. Core depth is an allocated 16 mm,
not derived from blade count. Model the actual blade-plane, linkage/
pivot, guide, seal and structural depth stack before release.

With the drive/interface side bay:

$$
\begin{aligned}
W_{\mathrm{assembly}}&=W_c+W_b \\
H_{\mathrm{assembly}}&=\max(H_c,H_b) \\
D_{\mathrm{assembly}}&=\max(D_c,D_b)
\end{aligned}
$$

~~~text
assembly_width  = core_width + bay_width
assembly_height = max(core_height, bay_height)
assembly_depth  = max(core_depth, bay_depth)
~~~

The grey box is the plain text version of the equations above.

Using the compact bay gives the 130 × 100 × 16 mm target; the earlier
bay gives the retained 130 × 110 × 24 mm fallback. PCB mounting, connectors
and moving wires must fit inside their pockets; otherwise enlarge the
bay rather than inventing tolerance or space. VCAs have no selected
SKU/envelope yet: fit magnet, coil, guides/feedback and linkage sweep
in the side bands or enlarge/rearrange the core. This table allocates
space; it does not prove its contents fit.

**Body implications:** the approximately 16 mm core sits ahead of the
film gate and behind the mirror's clear swept envelope. The compact bay
targets the same depth beside it. If the earlier 24 mm bay is needed,
that depth does not extend across the optical opening. A 10 mm height
or 8 mm depth reduction here becomes a body-size saving only if this
assembly sets the limiting body dimension. Compare both bay sides against
spool chambers, grip/battery, film back, relay/screen, mount register and
service access. This reservation cannot simply be added to an existing
body dimension: there is no released body envelope yet. Film-drive,
mirror-actuator, pressure-plate/back and body-electronics volumes are separate.

Use roomy internal fits, accessible fasteners, adjustment and controlled
shims where appropriate; keep precision limited to functional references.
Extra packaging clearance can simplify machining/assembly but does not
eliminate measured blade parallelism, pivot play, curtain-plane and
film-datum requirements. Do not specify ultra-tight cosmetic/pocket
tolerances without a functional reason.

Compare both full printed cartridge/bay blocks and three/four/five-blade CAD
variants. A fifth blade's roughly 2 mm ideal storage saving per end may
disappear behind magnets, linkages or the service bay; count a body-size
benefit only if the limiting outer dimension actually decreases.

**Compact-target release gates:** fit both actuators throughout their
full stroke with feedback, catches, harness flex and replaceable packs;
derive the complete depth stack from actual material/clearance samples;
size and physically fit the isolated emergency store and override;
verify mounting, connector access, heat paths and measured stiffness.
Keep the 8 mm off-gate motion allowance in this first comparison. Shortening
it merely to shrink the body raises acceleration/braking demands and must
receive its own force, vibration and timing assessment. No cost saving
or production fit follows from the smaller bounding block alone.

### Compact body repackaging and gate orientation

Owner refinement, October 11, 2026: target ABBE 645 width below 178 mm,
starting with a 175 mm outer silhouette, 40 mm rear-body depth and 90 mm
total depth excluding the mount ring. The former 130 mm cartridge/bay
width is a reference allowance, not a requirement that overrides that
body objective. See [the compact body study](ABBE_645_Product_Spec.md#body-shape-and-preliminary-dimensions).

**Latest portrait direction:** use 41.5 mm horizontally and 56 mm vertically,
with left supply and right take-up. This supersedes landscape. Retaining
41.5 mm shutter travel, now horizontal, and rotating its storage/linkage
bands gives an approximately 100 × 100 × 16 mm core comparison;
no new actuator fit follows. The r05 lateral body study uses owner-measured
26 mm cavity references, 3 mm gaps and separate walls, removing the earlier
rectangular overlap caused by 35 mm placeholder pockets. Model the full
stroke, cavity profiles, bearings, walls and film guides before release.

Portrait with left/right feed advances across 41.5 mm, targeting 15–16
frames after actual leader/path/end and spacing tests. Keep negative,
screen, EVF framing and mirror coverage portrait. Rotating only a displayed
image does not change the negative orientation or film consumption.

### Narrow-core and floor-actuator comparison

Owner asks to place the film wind motor below the right take-up spool
and compare a mirror VCA below the central optical assembly. The film
wind baseline is a geared rotary motor, not a reciprocating VCA. Mirror
and shutter drives remain separate. Compare the front central floor for
the mirror drive/linkage and the rear floor for shutter drivers and
closing-energy hardware, preserving real tripod/chassis load paths.
These are candidate positions, not shared occupied volume or demonstrated fit.

The side mirror VCA is inside the present rear-body width; moving it alone
does not subtract 18 mm from the 175 mm outer study. A genuinely narrower
shutter core is a separate way to reduce the rear spool span. Compare
vertical 56 mm travel against the horizontal 41.5 mm baseline. With four
blades, the same overlap/margins require approximately 15.63 mm extent per
blade along the longer travel. A 16 mm storage input plus 8 mm off-gate
travel and 6 mm end hardware gives 30 mm end bands, not the old 27 mm.
At the retained 20 mm transverse bands and 2 mm frame edges, this gives:

$$
\begin{aligned}
W_{c,\mathrm{vertical}}&=41.5+2(20)+2(2)=85.5\,\mathrm{mm} \\
H_{c,\mathrm{vertical}}&=56+2(30)+2(2)=120\,\mathrm{mm} \\
W_{\mathrm{rear}}&\approx86+2(26)+2(3)+2(3)=150\,\mathrm{mm} \\
W_{\mathrm{outer}}&\approx75+93=168\,\mathrm{mm}
\end{aligned}
$$

~~~text
vertical_core_width  = 41.5 + 2 * 20 + 2 * 2 = 85.5 mm
vertical_core_height = 56 + 2 * 30 + 2 * 2 = 120 mm
rear_width = 86 + 2 * 26 + 2 * 3 + 2 * 3 = 150 mm
outer_width = rear_left_extent_75 + existing_forward_grip_right_extent_93 = 168 mm
~~~

The grey box is the plain text version of the equations above.

This is a conditional alternative, not a new body dimension. It needs
approximately 9.33 m/s gate speed at 6 ms traverse and 5,444 m/s² ideal
acceleration within 8 mm pretravel, before linkage/friction/jerk effects.
The 120 mm core leaves only 20 mm total beyond it within a 140 mm outer
height before walls, mounting and floor contents. More floor hardware may
increase height/depth; two drives cannot occupy the same region. The
older 86 × 114 mm comparison does not retain the revised four-blade end
allowances. Qualify width, height, force/current, flash, vibration and
complete 2 fps together before adopting this alternative.

**Opaque fabric alternative:** the owner reports a solid fabric curtain
in the Pentax 6x7. Retain fabric as an explicitly compared alternative to
the folding-blade hypothesis; do not treat metal blades or CNT composites
as mandatory. A fabric design still needs drum/tape/guide space, bending
life, opacity/edge sealing, material stability, inertia and independent
VCA-drive feasibility. No shutter type or material changes by this note,
and no legacy spring/cocking mechanism is restored.

**Distribute support hardware:** compare the driver board, feedback
interface and isolated emergency store in forward-floor or other available
regions outside the optical, film, grip and moving keep-outs. They need
not occupy one full-height 30 mm side bay. This is a relocation study,
not deletion of their volume, thermal paths, wiring or safety function.
Keep current loops and emergency closure effective at worst-case supply,
cable/connector losses and temperature. Moving boards alone does not move
the curtain VCA magnets, linkage arms or pivots. Mirror actuation is a
separate envelope and is not reclaimed by this change.

Compare each arrangement on body width **and** height/depth. Simply
rotating a complete side bay below the core trades width for height and
may fail the 140 mm body-height trial. Distributed floor placement has
to clear the mirror sweep, film-drive motor and structural tripod/grip
load paths. Keep the older blocks as bench/fallback references rather
than claiming this outline is a released compact cartridge.

The earlier illustrative 8 ms traverse across the 41.5 mm
short side leaves no ideal fully-open flash window at 1/125 s. The revised
6 ms traverse hypothesis below reserves 2 ms before flash/trigger guards.
Requalify force/current, braking, slit
uniformity, flash window and 2 fps energy/thermal behavior with the actual
geometry. The former vertical 56 mm portrait-travel calculation is an
alternative requiring its own force/storage sizing;
no traverse or maximum-speed rating has been demonstrated.


| Assembly | VCA study construction and adjustment |
| --- | --- |
| Frame / cartridge | CNC 6061-T6 reference frame; replaceable wear surfaces; doweled datums and accessible fasteners. |
| Curtains / guidance | Replaceable blade packs with positive anti-skew guidance; traceable thin-part process and maintained overlap. |
| VCA pair | One actuator per curtain; compare linear-coil/linkage and limited-angle direct-drive arrangements from required work and swept space. |
| Current drivers / feedback | Bidirectional regulated current, feedforward plus measured position/velocity feedback; separate current limits and hardware closure priority. |
| Electronic return | Same VCAs return curtains; positive geometry/constraint keeps the gate covered through reset and interrupted reset. |
| Brakes / catches | Active deceleration outside aperture; backup end stops and covered-state mechanical retention without idle coil power. |
| Closing-energy reserve | Isolated electrical store and battery-independent emergency close path; monitored readiness before opening. |
| Light control | Side labyrinths, curtain-plane overlap and shielded seams; protect film throughout the return stroke. |
| Sensing | Ready, fully covered, retained and actual transit position; independent optical timing measurement during development. |

The frame locates both curtain planes relative to the film datum.
Determine curtain-to-film clearance from film bow, pressure-plate behavior,
mirror clearance and off-axis ray geometry. No nominal clearance is a
manufacturing tolerance. Neither curtain may touch film, backing paper
or the mirror in any operating/fault position.

## 3. Parameter set and packaging study

Use named parameters in the first local CAD assembly. The following
values initialize a bench model; they are not machining dimensions.

| Parameter | 645 r01 study value / status |
| --- | --- |
| Nominal aperture width $W$ | 56 mm. |
| Nominal travel length $L$ | 41.5 mm horizontally in the portrait baseline; vertical 56 mm travel is a separately sized narrow-core alternative. |
| Clear-aperture margin | Calculate from optical ray envelope, cartridge alignment and gate masking; do not set equal to nominal frame by default. |
| Gate traverse time $t_{\mathrm{tr}}$ | 6 ms initial hypothesis for each exposure edge; actual maximum must leave a qualified flash window at 1/125 s. |
| Acceleration / braking travel | Begin with 8 mm outside each end of the nominal aperture, then size from motion/energy measurements. |
| Actuator stroke / linkage ratio | Open; derive from complete blade-pack kinematics, including off-gate motion and return. |
| Curtain-plane spacing | Open; overlap, off-axis leakage and collision tests set it. |
| Side sealing and guides | Additional width outside $W$; no released allowance yet. |
| VCA force / coil / bearings | Size from measured effective inertia, friction, gravity, trajectory and linkage ratio. |
| Voltage / current / emergency store | Open; establish back-EMF headroom, peak/continuous force, dissipation and battery-independent closing energy. |

An initial travel corridor is $(41.5 + 8 + 8)\,\mathrm{mm} = 57.5\,\mathrm{mm}$,
excluding roller
envelopes, catches, bearing blocks and seals. It is not the outer cartridge
height. Fit the complete swept volumes rather than a bare aperture box.
Investigate VCA magnet/coil and feedback modules along the cartridge sides or the lower
mechanical bay; keep the grip battery cavity and mirror/screen path
available. Wiring and replacement access are part of the envelope.

Use **two independent shutter VCA channels**, the separate film motor,
and the preferred mirror VCA study. No separate shutter-cocking or mirror-
return motor is assumed. Sharing one drive across the two curtains is
not the baseline: maintain independently qualified exposure trajectories,
return coverage and emergency closure. Moving-coil cable fatigue or
moving-magnet inertia must be included in the chosen construction.

## 4. Exposure and trajectory equations

Define $t_1(x)$ and $t_2(x)$ as measured times when the opening and closing
edges cross position $x$ in the nominal aperture. The local exposure is:

$$
T_{\mathrm{actual}}(x)=t_2(x)-t_1(x),\qquad 0\leq x\leq L
$$

~~~text
T_actual(x) = t2(x) - t1(x), for 0 <= x <= L
~~~

The grey box is the plain text version of the equation above.

For an ideal constant-speed gate traverse:

$$
v=\frac{L}{t_{\mathrm{tr}}},\qquad w=vT
$$

~~~text
v = L / t_tr
w = v * T
~~~

The grey box is the plain text version of the equations above.

At $L = 41.5\,\mathrm{mm}$ and $t_{\mathrm{tr}} = 6\,\mathrm{ms}$,
$v \approx 6.917\,\mathrm{m/s}$. A $0.25\,\mathrm{ms}$ exposure
(1/4000 s) corresponds to an approximately 1.73 mm traveling slit;
the intermediate 1/2000 s and 1/1000 s points correspond to about
3.46 mm and 6.92 mm. The 6 ms value
covers the aperture only; it excludes pretravel, braking and reset.
Actual exposure is established by measured trajectories, not by a
constant-speed assumption.

Let $\ell_1$ and $\ell_2$ be the measured motion-command-to-first-gate-crossing
delays of the two curtains. An initial motion-command schedule is:

$$
t_{\mathrm{cmd2}}-t_{\mathrm{cmd1}}=T+\ell_1-\ell_2
$$

~~~text
command_delay = T + ell1 - ell2
~~~

The grey box is the plain text version of the equation above.

This compensates repeatable initial delay only. It cannot correct a
different trajectory shape or random actuator/control delay. If the required schedule
cannot be generated before the closing curtain must move, or curtains
cap/overlap within the aperture, that speed remains unavailable.

For identical ideal trajectories, the fully uncovered interval is:

$$
t_{\mathrm{full}}=\max(0,T-t_{\mathrm{tr}})
$$

~~~text
t_full = max(0, T - t_tr)
~~~

The grey box is the plain text version of the equation above.

Flash qualification must instead use the measured latest opening-edge
crossing and earliest closing-edge crossing, allowing flash duration,
trigger latency and guards. At 1/125 s, an ideal 6 ms traverse leaves
2 ms fully open. For a first bench case, allocate a 1 ms effective flash
pulse and 0.5 ms total trigger uncertainty/guards, leaving 0.5 ms further
margin. These are unvalidated test allocations, not universal flash
compatibility. Measure the actual optical pulse, including relevant tails,
across flash output settings; longer pulses may require a faster traverse
or an explicitly slower supported exposure. Trigger only within the
qualified window. An 8 ms traverse would leave no ideal window at 1/125 s.

At 1/60 s and 1/30 s the same 6 ms traverse leaves approximately 10.67 ms
and 27.33 ms fully open respectively. Aperture
size affects feasible travel, inertia and packaging, but does not alone
set the maximum sync speed. For identical ideal trajectories, the
shortest eligible exposure duration satisfies:

$$
T_{\mathrm{sync,min}}\geq t_{\mathrm{tr}}+
t_{\mathrm{flash}}+t_{\mathrm{guard}}
$$

~~~text
T_sync_min >= t_tr + t_flash + t_guard
~~~

The grey box is the plain text version of the equation above.

The guard includes trigger uncertainty and timing margin. Qualify 1/30 s
first, then 1/60 s and the 1/125 s objective against the measured
full-aperture window and actual flash pulse/trigger path. If 1/125 s fails,
record a missed target and the measured supported limit; do not silently
lower the product objective or substitute a slower shutter setting.

### Optional leaf-shutter lens mode

Design a body hold-open state and native-lens protocol so a qualified
lens leaf shutter can time exposure and provide higher normal flash
synchronization. The body first curtain fully uncovers the gate; its
second curtain remains parked until the leaf exposure has finished.
This is ordinary leaf-shutter synchronization, distinct from pulsed-flash
HSS. No HSS feature or numerical leaf-sync rating is implied.

| Step | Required physical state and control |
| --- | --- |
| Compose | Lens leaf shutter open for viewing; body shutter closed and mirror down. |
| Prepare | Identify supported leaf mode, set aperture, close/cock lens shutter and confirm closure; body shutter still protects film. |
| Clear body path | Raise/settle mirror, then open body first curtain only after confirmed leaf closure; verify full gate clearance. |
| Leaf exposure / flash | Command the qualified lens open/close cycle; trigger flash within the lens's calibrated usable aperture window. Body rear curtain remains held. |
| Protect film | Confirm leaf closure, drive body closing curtain and confirm gate coverage. |
| Reset / view | Reset body shutter/mirror/film state and recock lens as required. Reopen leaf for viewing only after body coverage is confirmed. |

The lens interface must advertise shutter presence, supported body/leaf
modes, open/closed/cocked/ready states, supported durations and calibrated
sync limits versus aperture, temperature and flash requirements. Define
command/acknowledgment timeouts, release latency/jitter, abort behavior,
power/current and versioned timing calibration. Reserve a deterministic
sync event path or prove equivalent timer scheduling; an arbitrary
software-message arrival is not a precise flash trigger. Final contacts
and pin assignments remain open in the common mount design.

Keep the same body MCU and the independent closing-curtain safety path.
Loss of lens communication/power or missing closure acknowledgment must
inhibit flash/further capture and attempt body closure; mark the exposure
uncertain. Do not reopen the leaf after reset until body coverage is known.
Capability failure must not silently switch a high-sync shot to a
focal-plane exposure at an incompatible speed. Offer an explicit supported
mode/setting once the photographer can make that choice.

Qualification adds body/leaf sequencing, held-open power/heat, wide-open
and stopped-down flash uniformity, effective exposure through moving leaf
blades, trigger latency/pulse duration and interruption tests. Prototype
the protocol with a lens emulator and opaque external test shutter before
a native leaf-shutter lens exists. Leaf-mode preparation/cocking overhead
must be measured separately before claiming 2 fps in that mode; the
existing 500 ms budget qualifies the focal-plane path.

Record exposure error at each measurement point:

$$
\Delta EV(x)=\log_2\!\left(\frac{T_{\mathrm{actual}}(x)}{T_{\mathrm{set}}}\right)
$$

~~~text
delta_EV(x) = log2(T_actual(x) / T_set)
~~~

The grey box is the plain text version of the equation above.

Initial qualification targets: local duration within ±5% of the set value
and field duration spread no greater than 5% of the set value, after
instrument uncertainty is accounted for. At 1/4000 s, 5% is
$12.5\,\mathrm{\mu s}$; at the intermediate 1/2000 s and 1/1000 s points
it is $25\,\mathrm{\mu s}$ and $50\,\mathrm{\mu s}$ respectively.
Measure optical transition/integrated exposure as well as edge timestamps;
one center reading cannot establish field uniformity.

## 5. VCA sizing, current control and vibration

Use one regulated bidirectional current drive per curtain. A calibrated
feedforward trajectory plus measured position/velocity feedback commands
acceleration predominantly outside the aperture, matched gate crossing
and active deceleration before terminal contact. [H2W's control overview](https://www.cdn.h2wtech.com/category/voice-coil-stages)
describes the actuator, feedback and servo-drive relationship; its
industrial stages are not camera-qualified parts.

For an ideal direct linear actuator with locally constant force constant:

$$
\begin{aligned}
F_{\mathrm{VCA}}&=K_F i \\
m_{\mathrm{eff}}\ddot{x}&=F_{\mathrm{VCA}}-F_{\mathrm{resist}} \\
V&=Ri+L_{\mathrm{coil}}\frac{di}{dt}+K_E\dot{x}
\end{aligned}
$$

~~~text
F_VCA = force_constant * current
effective_mass * acceleration = F_VCA - resisting_force
V = resistance * current + coil_inductance * current_slope + back_EMF_constant * speed
~~~

The grey box is the plain text version of the equations above.

$F_{\mathrm{resist}}$ includes friction and signed gravity. For a linkage-driven
pack, use the actual position-dependent transmission ratio and reflected
inertia. A short coil stroke does not remove the required blade travel
or work; travel amplification trades actuator stroke for force.
Qualify $K_F$ versus stroke/current/temperature and minimum-voltage headroom,
including back EMF, coil inductance, driver losses and current slew.

The illustrative constant-acceleration lower bound from rest to gate
speed $v$ within pretravel $d_a$ is:

$$
a_{\min}=\frac{v^2}{2d_a},\qquad
E_{\mathrm{kin}}=\frac12m_{\mathrm{moving}}v^2+
\frac12\sum_j J_j\omega_j^2
$$

~~~text
minimum_constant_acceleration = speed^2 / (2 * pretravel)
E_kin = 0.5 * m_moving * speed^2 + 0.5 * sum(J_j * angular_speed_j^2)
~~~

The grey box is the plain text version of the equations above.

At $v \approx 6.917\,\mathrm{m/s}$ and $d_a = 8\,\mathrm{mm}$,
$a_{\min}$ is approximately $2{,}990\,\mathrm{m/s^2}$ (305 g), before
friction, linkage effects or a jerk-limited ramp. Compared with the earlier
8 ms traverse, the same moving mass/pretravel requires approximately
1.78 times the ideal acceleration and translational braking energy.
This calculation exposes the force-sizing risk; it is not a demonstrated
trajectory. Measure moving mass including coil or magnet, blades,
linkages and cable forces. Enlarge pretravel or revise traverse if the
needed force, voltage, heat or vibration is impractical. Braking must
handle comparable kinetic energy without rebound or overvoltage.
In the energy expression, $m_{\mathrm{moving}}$ excludes rotating mass already
represented by the $J_j$ terms; avoid counting the same component twice.
The effective mass in the force model instead includes inertia reflected
through the chosen transmission and must be derived from its kinematics.

Mitigation priority:
1. Reduce moving mass while preserving stiffness, opacity and service life.
2. Bound acceleration and jerk, with gate trajectories matched under load.
3. Apply active deceleration off-gate and retain terminal positions mechanically.
4. Size dissipative/clamp paths for braking; do not assume the battery can
   always accept regenerative current, especially near full charge.
5. Keep frame/film datums rigid; isolate covers and incidental wiring.
6. Measure reaction forces and exposure blur. VCA drive reduces controllable
   launch/impact excitation; accelerating and braking mass still loads
   the chassis. Neither zero vibration nor a smaller package is implied.

Measure peak/RMS current, electrical energy per cycle, stalled-load
limits, repeated-roll temperature and long-hold dissipation before
selecting actuator/driver. Mechanical parked-state retention is preferred
over continuous VCA holding current. Any added catch must release under
control and maintain safe overlap; it is not an exposure spring/sear.

## 6. VCA drivers, sensing and one-MCU interface

The same camera MCU schedules both curtain trajectories with hardware
timers/capture, bounded feedback/control tasks and independent current
limits. Choose loop rates, sensing resolution and driver bandwidth from
measured local exposure error, rather than equating timer resolution to
mechanical accuracy. Prove worst-case acquisition/display DMA contention,
control latency, ADC/encoder access and emergency-close priority.

- Opening requires authorized capture, known mount lock, mirror clearance,
  shutter state and a ready emergency closing-energy store.
- Verify full coverage from every supported shutter/reset position,
  including abnormal command order and possible pack/linkage interference.
- Independent watchdog/undervoltage logic inhibits opening and overrides
  normal commands with a qualified closing drive. Dropping VCA current
  alone cannot close an open gate.
- Safety circuitry must close without functioning image/UI tasks or
  camera MCU code. Use hardwired/analog driver override and end detection
  or another qualified hardware path; no second camera MCU/FPGA is assumed.
- Qualify drive behavior during long exposure/Bulb and leaf-mode holds:
  actual current, coil temperature, retained positions and minimum voltage.
  Close early and report interruption if any supported limit is reached.
- Validate current decay, inductive clamps, magnetic interaction, EMI and
  feedback plausibility; reversed polarity alone is not proof of controlled braking.
- Shield any transit-sensor emitters from film, including infrared light.
- A jam or failed actuator/energy store can prevent closure; detect and
  report failure. No unconditional power-loss safety claim is made.

| Logical interface | Responsibility |
| --- | --- |
| Prepare / motion commands | Deterministic MCU scheduling and bounded feedback through hardware opening/closing interlocks. |
| Mirror-clear permission | Actual mirror position plus qualified settling time; UI status cannot grant permission. |
| Power / lens-release permission | Valid reserve/voltage assessment and actual mount-lock state; block opening on low power or a pending lens removal. |
| Ready / covered / retained inputs | Actual position/terminal sensing with plausibility checks, debounce and timeouts. |
| VCA current / voltage / emergency store | Supervised loads, isolated closing reserve, current/temperature limits and separated clean logic rails. |
| Flash trigger | Isolated output within measured full-aperture window. |
| Fault / abort | Inhibit opening/reset/flash/advance; prioritize hardware closing with emergency energy and retain frame uncertainty. |

Timer resolution study: 1 microsecond or better, with actual timer clock
and worst-case output/driver timing measured under full video/DMA/UI/radio
load. Use hardware compare/capture where supported; no application
processor, extra timing MCU or FPGA is introduced.

### Battery reserve and film-safe shutdown

Owner direction: monitor the battery, close before usable power is
exhausted and leave the gate covered. Begin with a **3% indicated state-
of-charge reserve** as a test hypothesis. It is capacity withheld from
ordinary operation for safe shutdown, not a guarantee that 3% always
supplies sufficient energy. Increase the threshold when measurements
require it; battery protection cutoff must remain enabled.

Use the selected gauge's load/temperature/aging model together with
measured pack/rail voltage and peak-current margin. A reported percentage
alone cannot authorize exposure. Qualify the reserve before cell/pack
protection disconnects under the worst supported actuator load. Gauge
technology explicitly accounts for load, temperature and internal
resistance; our thresholds still need camera-specific validation.
[TI fuel-gauge overview](https://www.ti.com/product-category/battery-management-ics/battery-fuel-gauges/overview.html)

Let $E_{\mathrm{available}}$ be a conservative estimate of usable electrical energy
before the operating-voltage/cutoff limit, $E_{\mathrm{safe}}$ the energy for closure
supervision and durable state recording, $E_{\mathrm{finish}}$ the remaining energy
for a proposed exposure (including any VCA holding and lens commands),
and $E_{\mathrm{margin}}$ the uncertainty allowance. Safe-stop and capture admission
require, respectively:

$$
\begin{aligned}
E_{\mathrm{available}}&\geq E_{\mathrm{safe}}+E_{\mathrm{margin}} \\
E_{\mathrm{available}}&\geq E_{\mathrm{finish}}+E_{\mathrm{safe}}+E_{\mathrm{margin}}
\end{aligned}
$$

~~~text
safe_stop_budget: E_available >= E_safe + E_margin
capture_admission: E_available >= E_finish + E_safe + E_margin
~~~

The grey box is the plain text version of the equations above.

$E_{\mathrm{safe}}$ now includes VCA closing energy as well as sensing and persistence.
Also require adequate instantaneous
voltage/current delivery: sufficient total energy cannot prevent brownout
from a load pulse. Do not spend the reserve on film advance, routine shutter return,
mirror return, radio transfer or normal viewing. Finish an already admitted
exposure only while its remaining completion and closure budgets remain
valid. Otherwise close early, mark the frame interrupted/uncertain and
inhibit automatic advance/re-exposure. Bulb needs continuous supervision
and explicit early termination when its safe operating limit is reached.

Shutdown sequence: inhibit new opening/flash/transport/reset commands;
drive the covering curtain when needed; verify full gate coverage; record
frame/transport state and closure result; shed nonessential loads and turn
off. Remain mechanically retained in the covered position without coil
power. The idle gate may be covered by curtain 1 or curtain 2; two curtains
need not both span the aperture. Do not reset merely to obtain closure.
After power returns, verify coverage, mount state and stored frame state
before enabling recovery or further capture.

Gradual depletion software does not cover abrupt pack removal, protection
trip or MCU failure. The VCA baseline requires an isolated electrical
closing-energy store that remains connected to the safety driver after
pack/source loss. Include it in space, cost and power budgets. A monitored
capacitor/hold-up reservoir is the initial hypothesis, not a selected or
sized part. Inhibit opening if it lacks adequate energy or health.

For a capacitor store feeding a closing circuit with conservative
efficiency $\eta$ between usable voltages $V_{\mathrm{hi}}$ and $V_{\mathrm{lo}}$:

$$
C_{\min}\geq
\frac{2(E_{\mathrm{safe}}+E_{\mathrm{margin}})}
{\eta(V_{\mathrm{hi}}^2-V_{\mathrm{lo}}^2)}
$$

~~~text
C_min >= 2 * (E_safe + E_margin) /
         (efficiency * (V_hi^2 - V_lo^2))
~~~

The grey box is the plain text version of the equation above.

Measure $E_{\mathrm{safe}}$ over worst starting positions, temperature, load and
friction. Size capacitance with tolerance/aging, ESR and voltage ratings;
prove current delivery, driver minimum voltage, isolation and emergency
trajectory. Energy alone does not guarantee force at speed. Reserve must
close and mechanically retain the gate, sense the result and persist state
without drawing on an absent battery. Charge/health verification precedes
every exposure; repeated aborts need recharge before another opening.
Recover an interrupted journal as uncertain. A passive backup closure
would be a separately designed/recosted alternative if electrical storage
proves impractical; do not silently restore spring-driven exposure.

### Lens removal interlock

Owner requirement: the body shutter protects the film before a lens or
adapter can be removed, and remains covered with the mount empty.
Sense a release request before bayonet unlocking. Block new exposures,
close/confirm the body shutter when necessary and only then permit
unlocking. Do not depend on detecting an already absent lens, leaf-shutter
closure, lens communication or the reflex mirror as the film seal.

For removal during an exposure, close promptly and classify the frame as
interrupted/uncertain; do not automatically advance it. During reset,
stop in a verified covered state before unlocking. If closure is unknown,
keep the mount locked and enter fault recovery. A mechanical unlock
constraint or equivalent positive interlock must work with passive
adapters and without battery power; its geometry remains to be designed.
Any service override needs a deliberate film-protection/recovery procedure.
Reattaching a lens cannot authorize opening until actual lock/presence
and shutter states pass checks.

An approved adapter with a separately removable legacy lens must also
address its lens-side release: the body's bayonet interlock cannot detect
or prevent that independent removal by itself. Define release sensing/
mechanical coupling or a positive lens-side constraint for that adapter.
Passive focus/aperture support does not waive this safety requirement;
generic adapters are not automatically qualified for it.

## 7. State sequence and light-safe return

| State | Film protection and transition |
| --- | --- |
| Unpowered / idle | Mechanical catches retain known covered states; no dependence on continuous coil power. |
| Prepared | Curtain 1 covers gate; positions/catches agree; both VCA channels and emergency-energy store ready. |
| Armed | Opening interlocks valid; shutter protected; camera records capture intent; mirror allowed to rise. |
| Exposing | After mirror-clear/settling permission, command curtain 1 and schedule matched curtain 2 trajectory. |
| Covered after exposure | Curtain 2 completion confirmed; classify successful/interrupted/uncertain exposure before moving film. |
| Resetting | VCA return with positive geometric coverage; verify ready/retained positions and emergency-store health. |
| Ready | Mirror returned/calibrated, film advance completed with valid linear travel, shutter prepared; next capture allowed. |
| Fault | Attempt closing when physically possible; stop motors; retain uncertain state; no automatic repeated exposure/advance. |

**Reset is a design-critical motion.** The two curtains must return with
positive geometric coverage, using constrained linkage/overlap and a
qualified return sequence. Analyze the complete return stroke, stopped/
interrupted return positions and ray angles, then
measure leakage while resetting. Merely commanding two actuators together
is insufficient. If guaranteed curtain coverage cannot be established,
add a dedicated protective closure and recost/redesign its cycle; do not
rely on the reflex mirror as the only film seal.

On restart, stale persistent state is not proof of curtain position.
Inspect actual sensors and reconcile the frame journal. Do not energize
a VCA to discover position while loaded film may be
exposed. Service recovery may require a dark bag or opaque test cover;
report the uncertain frame to the photographer.

## 8. Complete-camera 2 fps timing budget

Owner target: start consecutive qualifying exposures **500 ms apart**,
including film transport and readiness. Qualify with exposures of
1/30 s or shorter, a held manual aperture or otherwise qualified lens
operation, supported battery state, and a returning mirror/live-view path.
Longer exposure or added mirror-settling modes extend the interval honestly.

A deliberately serial initial allocation avoids depending on overlapping
unproven mechanisms:

| Operation | Retained allocation for VCA study |
| --- | ---: |
| Mirror rise, 35 ms; initial settling, 20 ms | 55 ms |
| Shutter exposure and final coverage, at 1/30 s with 6 ms traverse | 42 ms |
| Closure confirmation / capture state | 5 ms |
| Mirror return and down-position settling | 60 ms |
| Shutter electronic return, retention and reserve readiness | 100 ms |
| Film advance / tension settling | 180 ms |
| Final readiness, state commit and viewing restart | 20 ms |
| Reserved cycle margin | 38 ms |
| **Total** | **500 ms** |

Preparation/driver delays must fit the assigned operations. The exposure
allocation is approximately $T + t_{\mathrm{tr}}$, not two traverses plus $T$;
retain 42 ms (about 39.33 ms nominal plus 2.67 ms internal allowance)
rather than spending the shortened traverse on a faster burst claim. Reject or
revise this budget if measured operations exceed it. Parallel reset/advance
is a later optimization requiring collision, vibration, power and
frame-state evidence.

At 2 fps, 16 start events occur from $t = 0$ to $t = 7.5\,\mathrm{s}$; reserving one full
cycle per frame gives an approximately 8 s burst. The 15-frame case is
approximately 7.5 s by the same cycle accounting. End-of-roll backing-paper
winding is additional and cannot expose a nonexistent next frame.

Qualify a whole roll at beginning/middle/end take-up radii. The 180 ms
advance budget must be met with real film without tearing, slip or excessive
tension. Test successive roll bursts and long idle holds separately; an
8 s burst does not establish service lifetime or thermal recovery.

## 9. Scaling the shutter family

The 645 design establishes a **parameterized mechanism family**. Derive
later cartridges from its aperture, curtain, linkage and frame model;
reuse compatible VCA control, safety/state interface and measurement methods
where qualified. Each format receives its own mechanically verified
variant and drawing revision.

| Format | Nominal short dimension × long dimension | Short-dimension-travel study |
| --- | --- | --- |
| 645 | 41.5 × 56 mm portrait | $L = 41.5\,\mathrm{mm}$ horizontally; $W = 56\,\mathrm{mm}$ transverse to travel. Vertical 56 mm travel is an alternative. |
| 6x6 | Approximately 56 × 56 mm | $L = 56\,\mathrm{mm}$; $W = 56\,\mathrm{mm}$; future study. |
| 6x7 | 56 × 70 mm | $L = 56\,\mathrm{mm}$; $W = 70\,\mathrm{mm}$; physical orientation open. |
| 6x9 | Frame aperture not yet specified | Establish actual clear aperture first; 82–84 mm film advance is not automatically the gate length. |

For scale factors along travel and curtain width:

$$
\begin{aligned}
\lambda_L&=\frac{L'}{L},\qquad \lambda_W=\frac{W'}{W} \\
\frac{m'_{\mathrm{sheet}}}{m_{\mathrm{sheet}}}
&\approx\lambda_L\lambda_W \\
\frac{v'}{v}&=\lambda_L\quad\text{at equal traverse time}
\end{aligned}
$$

~~~text
lambda_L = L_new / L
lambda_W = W_new / W
sheet_mass_ratio ~= lambda_L * lambda_W  # same material/thickness; margins omitted
speed_ratio = lambda_L                  # same gate traverse time
~~~

The grey box is the plain text version of the equations above.

Thus an ideal uniform enlargement by $\lambda$ at fixed thickness and fixed
traverse time makes sheet kinetic energy scale approximately as $\lambda^4$.
If thickness also scales geometrically, it scales approximately as
$\lambda^5$. Linkages, coils/magnets, bars and bearings have separate scaling laws.

For 645 → 6x7 in this orientation, travel increases 1.35× and nominal
sheet area 1.69×. Retaining a 6 ms traverse requires approximately
9.33 m/s and a 2.33 mm slit at 1/4000 s. Retaining the 645 study's
6.917 m/s instead yields about 8.10 ms traverse, leaving no ideal
full-aperture window at 1/125 s. The new 645 targets do not automatically
replace the separately qualified 67 objectives.
These are derived comparisons, not established 67 specifications.

Choose travel direction per body packaging; a constant approximately
56 mm travel across some formats is another valid family study. Revalidate
VCA force/current/voltage, linkage loads, curtain skew, brake energy, seals,
flash window and complete cycle. Common architecture permits proportional
CAD changes; identical speed/sync ratings require measured evidence.

## 10. Fabrication, validation and release gates

| Stage | Build / experiment | Required evidence |
| --- | --- | --- |
| S0 — materials/drive coupons | Opacity/thickness samples, VCA/current/feedback and catch on guarded fixture. | Material traceability, opacity, wear/fatigue, force versus stroke, mass/stiffness, current/heat, emergency-energy sizing and retention. |
| S1 — one curtain | VCA, actual guided pack, pretravel/braking and rigid reference; printed noncritical holders. | Crossing-time trajectory, skew, reaction force, driver headroom/control limits and rebound. |
| S2 — full 645 pair | Full aperture, independent VCAs, constrained covered return and light traps. | Conservative exposure first; continuous idle/reset coverage; abnormal-order, emergency closure and jam tests. |
| S3 — timing qualification | Qualify intermediate speeds through 1/1000 s and 1/2000 s, then the 1/4000 s objective and 30 s/Bulb; qualify 1/30 and 1/60 flash checkpoints, then the 1/125 s objective. Emulate optional lens leaf mode. | Field exposure distributions, sync window, limits, repeatability, VCA hold heating and body/leaf interlocks. A real leaf lens needs separate higher-sync qualification. |
| S4 — integrated 2 fps | Mirror, shutter, real 120 advance and full MCU viewing load. | Entire 15–16-frame burst, 500 ms start intervals, power/current and vibration traces; repeated rolls. |
| S5 — format derivative | Parameterized larger cartridge and format-specific fixture. | All optical/mechanical/timing/fault tests repeated for the new format. |

Use a uniform calibrated light source and a film-plane array spanning
corners/center and multiple positions along travel (initial 3 × 3 grid,
extend if gradients/skew are missed). Record optical waveforms at at least
1 MHz for $0.25\,\mathrm{ms}$ exposures; establish detector response and
total measurement uncertainty of $2.5\,\mathrm{\mu s}$ or better, allocated
within the $12.5\,\mathrm{\mu s}$ tolerance. The sampling rate alone does
not establish that uncertainty; characterize bandwidth, thresholding,
channel alignment and calibration.
Measure integrated transmitted light and edge
times independently. High-speed video assists diagnosis but does not replace
timing/photometric instrumentation.

Inject low-charge shutdown, cold/aged-pack voltage sag, gauge error/stale
telemetry, motor pulses/stalls, long exposure/Bulb, leaf mode, sudden pack
removal/protection cutoff and MCU reset in every shutter/reset state.
Measure closure time, isolated-store energy/ESR and voltage, residual usable
pack energy/voltage, catch retention and
journal recovery. Test lens-release requests during idle, exposure and
reset, with passive adapters and an unpowered body; verify unlocking
follows coverage and no opening occurs with an empty/unlocked mount.
Use bright-light dwell and real-film fog tests after shutdown/removal,
including unpowered storage. Declare the illumination and dwell used.
Set the reserve, voltage thresholds and detection latency from these
results before qualifying the safety policy; no 3% guarantee is assumed.

Measure frame/film-reference motion during launch, transit and stopping,
not only acoustic noise. Use synchronized accelerometers on the shutter
frame and mirror box plus an optical displacement/target method.
Compare exposed sharpness against a settled reference with matched optics.
Map vibration-sensitive exposure durations, lens loads and tripod/handheld
supports. Absolute vibration/blur limits are open and must be set before
claiming a professional image-quality rating.

Initial engineering gates: no measurable exposure-path collision; full
clear aperture with margin; duration/uniformity targets in section 4;
no detected reset/idle leakage above calibrated instrument limits; real-film
fog tests at the highest supported EI and defined illumination/dwell;
safe electrical abort with honest uncertainty; complete 2 fps cycle.
Declare illumination, temperature, voltage, sample count and uncertainty
with every result. Preliminary gates do not replace later environmental
and lifetime requirements.

### Endurance target and qualification

Owner correction, October 10, 2026: the intended design target is
**100,000–150,000 shutter actuations**, superseding the earlier number
that omitted a zero. This is the professional product endurance objective,
not a verified lifetime or published rating. Choose a single claimed
rating only after its qualification basis is established. One count means
a complete opening, closing and covered-return cycle; log aborted/reset
cycles separately and include their wear in the test record.

At 16 frames per roll the target corresponds to approximately 6,250–9,375
rolls. As an external comparison, Nikon states that the D850 shutter was
tested for 200,000 cycles installed in the camera. Different format/use
conditions prevent direct transfer of that rating or test result to ABBE.
[Nikon D850 manufacturer brochure](https://brochures.nikon-asia.com/Brochures/DSLR/Brochure_D850.pdf)

Retain 1,000, 10,000 and 15,000 cycles as early rig inspection checkpoints,
then extend endurance testing through 50,000, 100,000 and 150,000 cycles.
Log timing/field uniformity, opacity/
fogging, blade/guide/cable wear, feedback drift, current/heat, latch retention
and reserve health before/after cycling. Define sample count, conditions,
allowed failures, service/replacement interval and statistical basis
before publishing any rating. Do not extrapolate one survivor to a fleet
guarantee. Professional lifetime testing remains separate from the priced
prototype materials; campaign costs remain unquoted and are not absorbed
into the existing parts allowances.

## 11. Inventory, costing and deliverables

| Shutter inventory | F ledger responsibility |
| --- | --- |
| Frame, blade packs, guides/linkages, bearings, terminal stops/catches, light traps and shutter-specific fasteners | F16 custom mechanism; Q until itemized/fabricated basis exists. |
| Two VCAs, bidirectional current drivers, position/current sensing, isolated emergency-energy store/safety override and shutter harness | F17 actuation/control; Q until drive and closing-energy sizing exists. |
| Gate/pressure plate | F18; avoid repeating shutter-frame items. |
| Flash isolation/connector | F19. |
| Temporary test arrays, accelerometers, fixture trials and outside precision processes | Separate development/workshop costs; quote as required. |

Retire the earlier $450 donor mechanism and $60 supplemental-actuation
allowances as current custom-shutter pricing. B15/B16 are now Q for the
VCA proof rig; their old allowances do not price the new assembly.
Owner design effort and optional review hours are separate from parts;
the optional assistance package is not a complete custom-shutter contract.

Body leaf-mode controls, deterministic lens synchronization and hold-open
qualification are part of interface/firmware design and must be costed
where implemented. Leaf-shutter optics, mechanics and lens actuation are
separate optional lens costs; do not bury them in F16 or assume that the
existing flash-interface allowance includes new mount pins/drivers.

Next controlled artifacts: parameterized 645 cartridge assembly; light-safe
covered-return study; material/drive/retention coupon results; measured VCA/energy
sizing; schematic/pin interface; timing/state specification; fixture and
inspection drawings; costed installed inventory; recorded tests. Release
no CNC program before controlled models, stock/material, datums,
workholding, simulation, postprocessor and inspection plan exist.

## 12. Public technical references

These references support general engineering principles, not an ABBE
component selection, source availability or performance claim.

- [Canon DSLR technology](https://global.canon/en/technology/canon-tech/tech/dslr/):
  first and second mechanical curtains control exposure.
- [Ricoh/Pentax 645NII historical specification](https://www.ricoh-imaging.co.jp/english/products/filmcamera/medium/645n2/spec.html):
  historical 645 1/1000 s and 1/60 s sync reference, not a mechanism to procure.
- [Contax 645 original instruction manual](https://phsc.ca/repair/Contax/contax_camera_645.pdf), p. 93:
  same nominal frame, 1/4000 s shutter and 1/125 s sync benchmark for the
  October 11 owner-directed targets; not a sourced or qualified ABBE assembly.
- [H2W voice-coil control](https://www.cdn.h2wtech.com/category/voice-coil-stages):
  feedback, motion profiles and current amplification; catalogue stages
  are not selected ABBE actuators.
- [ST timer cookbook resources](https://www.st.com/en/embedded-software/x-cube-timcooker.html):
  general timer waveform/capture techniques; verify the actual MCU peripherals.
- [Phase One XF manual](https://www.phaseone.com/wp-content/uploads/2021/12/Manual_Phase_One_XF_Web.pdf):
  precedent for body focal-plane and optional lens leaf shutters with
  different flash-sync capabilities; its ratings do not transfer to ABBE.
- [Phase One guidance for Hasselblad 200-series bodies](https://support.phaseone.com/knowledgebase/article/KA-01159/en-us):
  precedent for holding a body focal-plane shutter open while a lens leaf
  shutter controls exposure; our timing and protection require our own tests.

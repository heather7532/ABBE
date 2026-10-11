# ABBE 67 Product Specification

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

## Product definition

ABBE 67 is a professional electronically assisted 120-film camera
exposing approximately 56 × 70 mm frames, yielding roughly ten exposures
per roll. It is a follow-on format-specific body after ABBE 645 and
follows the ABBE shared optical, electronics, power, firmware, metadata,
and mechanical architecture.

ABBE 645 launches first because its legacy-lens adapter opportunity
allows camera validation and early customer value before native ABBE
lenses are available.  ABBE 67 must reuse validated platform modules
where appropriate, while retaining a dedicated 6x7 mechanical/optical
design and a native-lens-first product identity.

## Optical and exposure system

ABBE 67 follows the shared single-primary-mirror → matte focusing screen
→ fixed reduction relay → one viewing CMOS architecture, controlled by
one real-time MCU. Final exposure is through a body-integrated focal-plane
shutter directly onto film. A focusing screen is required by the current
baseline; a pentaprism, separate AF sensor and sub-mirror are not.

This remains a deferred format study. The active B2/B3 bench and its
costs in [build.md](build.md) prove the 645 path first; 67 screen/relay,
mirror, shutter and packaging geometry require their own validation.

Owner direction, October 10, 2026: derive a parameterized custom shutter
and primary mirror from the 645 designs in [shutter.md](shutter.md) and
[mirror.md](mirror.md). VCA shutter drive, the preferred VCA mirror study, vibration mitigation and
the complete 2 fps objective carry into the format study. Recalculate
travel, inertia, actuator/current/braking loads, shutdown energy and packaging; qualify exposure,
sync, focus registration and cycle timing in the dedicated 67 body.

Include the optional native leaf-shutter lens/body interface defined in
[shared architecture](ABBE_Shared_Architecture.md#optional-leaf-shutter-interoperability).
Higher sync requires qualified lens/flash timing. The focal-plane 1/60 s
goal and 1/30 s fallback require separate 67 travel/sync verification.
The October 11 increase to 1/4000 s and 1/125 sync is a 645 owner target;
it does not automatically change this larger-format study's objectives.

The nominal 56 x 70 mm frame has an approximately 89.6 mm diagonal;
native lenses must cover that image circle with appropriate engineering
margin.  The central body envelope is determined first by native lens
mount, mirror sweep, shutter package, film gate/plane, and the supply
and take-up spool path.  Historical Pentax 67 throat and register
dimensions are useful packaging references only, not ABBE design
constraints.

## Film transport

Automatic transport moves film from supply spool through the gate to the
take-up spool using industry-standard 120 spools. The camera includes one
empty take-up spool. After unloading a completed roll, the photographer
moves the empty left-hand supply spool to the right-hand take-up position
and loads a fresh roll on the left, following the
[shared loading cycle](ABBE_Shared_Architecture.md#path-and-roll-behavior).
The shared linear film-motion
architecture is calibrated for 6x7 frame length, spacing, tension,
motor, and geometry.

## Native lens strategy

ABBE 67 is native-lens-first. An initial normal lens around 100 mm f/2.8
is a target class. Pentax 67 dimensions may inform engineering but do
not define the ABBE mount.

The first lens-family study should also consider a fast wide prime in
the approximately 55--60 mm class and a fast portrait prime around
150 mm.  These are product-direction targets, not frozen optical
prescriptions.  Light gathering and useful performance over the full
6x7 image circle take priority over compactness for its own sake.

Native ABBE 67 lenses must use conventional photographic f-number
semantics.  Body/lens calibration may characterize actual transmission,
aperture, and focus behavior more precisely, but it must not change what
the photographer, external meter, or flash system understands a stated
f-number to mean.

## Professional grip and battery

The right-hand grip has a structural aluminum backbone integral to the
primary chassis and must safely carry the complete camera and heavy
lens. It houses the removable rechargeable Li-ion battery pack.

Battery doors and ergonomic covers are non-load-bearing. The product
follows the shared USB-C PD, charging, separated power domains, fault
isolation, and state-preservation architecture.

## Structural chassis and manufacturing baseline

ABBE 67 uses a format-specific primary chassis sized for the larger 6x7
gate, mirror, film path, and actuator loads.

The engineering and early-production baseline is a CNC-machined 6061-T6
aluminum chassis integrating the lens-mount bulkhead, mirror/shutter
references, film-plane datums, tripod load path, and professional grip
backbone.

Lens mount, chassis, grip, and tripod interface form deliberate
structural load paths. Exterior panels do not establish optical
alignment or carry primary lens loads.

ABBE 67 should reuse validated 645 electronics, controls,
power-management architecture, firmware, film-motion sensing technology,
and compatible transport components wherever practical, without
inheriting 645 dimensions that compromise 6x7 mechanics or ergonomics.

Near-net-shape aluminum or magnesium casting followed by CNC finish
machining remains a later higher-volume optimization if actual volume and
supplier quotations justify it.  For the initial low-volume program,
CNC-machined aluminum is preferred over magnesium mold/casting setup and
permits the primary load paths and tripod interface to be integral to
the body rather than bolt-on structures.

## Physical product experience

The ABBE 67 must not be a Pentax 67 recreation with added electronics.
It has no manual wind lever, removable optical-prism system, or
mechanical shutter-speed-control packaging.  The large mirror box and
film path remain the unavoidable dimensional anchors; reliability, film
flatness, structural stiffness, and professional ergonomics take
priority over arbitrary miniaturization.

The upper housing need contain only the calibrated CMOS/relay viewing
path, EVF, and related electronics rather than a massive optical prism.
The shared rear display is useful for roll setup, film/profile and
metadata review, contact-sheet reference, diagnostics, connectivity, and
limited preferences, but the EVF and direct physical controls remain the
primary normal-shooting interfaces.

The integrated grip may use body volume adjacent to a spool chamber for
battery, power-management, communications, I/O, and controls.  Battery
placement should also be evaluated for useful balance with professional
native lenses; this does not relax the shared requirement for a
continuous structural load path through the grip backbone.

## Manufacturing philosophy

Initial volumes are low enough that design flexibility and precision
outweigh mass-market tooling economics. CNC aluminum is the reference
manufacturing method for prototype and early-production costing. The
design remains compatible with future hybrid cast-and-machined
manufacture without making casting a launch prerequisite.

# ABBE 645 Product Specification

© 2026 Heather Gulledge / Alpenlogic, LLC

**CONFIDENTIAL --- PROPRIETARY CONCEPT DOCUMENT**

## Product definition

ABBE 645 is the first candidate product in the ABBE professional
120-film platform. It exposes approximately 56 × 41.5 mm frames and
targets approximately 15--16 exposures per roll.

Starting with 645 reduces mirror, film-gate, shutter, and body packaging
demands while validating the shared electronics, power, firmware,
transport, and mechanical architecture.

ABBE 645 is also the launch platform because it can support selected
legacy 645 lenses through passive adapters.  That enables real-world
camera validation without waiting for the first native lens, while
providing an immediately useful professional path for photographers who
already own compatible medium-format glass.  This early-adapter value
does not relax the native-lens-first requirement or permit legacy
adaptation to compromise the ABBE mount or first native optics.

## Optical and exposure system

ABBE 645 uses one opaque flipping primary mirror directing light to a
matte focusing screen, then a fixed reduction relay and one CMOS above
the screen. One real-time MCU supplies viewing, contrast/peaking and
mirror/shutter control. Final exposure is through a body-integrated
focal-plane shutter directly onto film; no pentaprism or secondary AF
sensor/sub-mirror is required.

The current cost target in [build.md](build.md) is a complete functional
645 prototype, including enclosure, automatic transport, rear display/
controls, grip battery/charging, wireless and full-aperture shutter.
B2/B3 is the preceding optical/electromechanical bench, not the complete
camera budget. Screen/film-plane focus agreement, grain rejection and
standard MCU/EVF interfaces remain validation gates. Full-camera
shutter speed/sync targets are prototype studies, not released product
ratings; a donor mechanism is not a production-sourcing decision.

## Film transport

Automatic transport moves 120 film from supply spool through the gate to
the take-up spool; there is no rewind. Linear motion sensing uses
645-specific calibration. Travel is based on the approximately 41.5 mm
frame dimension along transport plus interframe spacing, not the
transverse film width.

## Legacy lens adaptation and native register

A sufficiently short native flange register may permit adapters for
Mamiya 645, Contax 645, Pentax 645, and potentially Pentax 67. Reference
legacy registers are approximately 63.3 mm, 64 mm, 70.87 mm, and 84.95
mm respectively.

Native flange focal distance remains open. The previously discussed
55--58 mm range is a candidate study range only and must not be frozen
until mirror swept volume, rear-element clearance, focal-plane shutter
packaging, and native-lens requirements are modeled and prototyped.

Adapters may begin passive, with identification, aperture mechanics, or
electrical capabilities later. Native optics must not be compromised
merely to accommodate legacy lenses.

## Native lens strategy

An initial normal lens around 75--80 mm f/2.8 is a target class, with
electronic focus/aperture and calibrated metadata.

## Professional grip and battery

The substantial right-hand grip has a structural aluminum backbone
integral to the primary chassis. It must safely carry the complete
camera and a heavy medium-format lens.

The removable rechargeable Li-ion pack is inside the grip, not in a
horizontal bottom-mounted motor-drive-style accessory. Battery doors,
grip skins, and cosmetic covers are non-load-bearing.

The 645 follows shared USB-C PD, charging, separated power domains,
protection, and fault isolation. Product engineering determines pack
capacity and peak current.

## Structural chassis and manufacturing baseline

ABBE 645 is the preferred platform for proving the low-volume structure.

The baseline CNC-machined 6061-T6 aluminum primary chassis
incorporates: - reinforced native lens-mount bulkhead; - mirror-box
structural references; - focal-plane shutter references; - film-gate and
film-plane datums; - tripod load path; - integral professional grip
backbone; - mounting interfaces for shared electronics and calibrated
subassemblies.

Lens mount, chassis, grip, and tripod interface form a continuous
deliberate load path. Heavy adapted lenses must not load cosmetic
panels.

The grip is physically part of the body/chassis rather than a separately
attached structural battery grip.

Initial prototypes and production-cost studies use CNC aluminum as the
reference process.  At the intended initial volume of fewer than roughly
300 bodies in the first year, CNC machining from aluminum is the
lower-cost baseline relative to magnesium mold/casting setup. Near-net-
shape aluminum or magnesium casting with CNC finish machining may later
replace selected components only if actual volume and supplier quotations
justify tooling and qualification.

The 645 chassis will not be widened or compromised to share a casting
with 67 or a hypothetical 6x9. Reuse occurs at subsystem, component,
firmware, and interface level.

## Exterior construction

Replaceable non-load-bearing exterior panels and grip surfaces may use
aluminum, magnesium, reinforced polymer, or other suitable materials.
This permits styling, service, sealing, and control-placement changes
without redesigning the precision chassis.

## Low-volume production objective

A few hundred cameras in the first year is commercially meaningful for
this architecture. Manufacturing decisions are evaluated by total cost
through the first several hundred units, not mass-market economics.
High-pressure die-casting tooling is not assumed.

## Shutter

The baseline is a body-integrated focal-plane shutter. Leaf-shutter
interoperability may be investigated later but is not required for
launch.

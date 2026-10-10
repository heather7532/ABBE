# ABBE project context

## Purpose

ABBE is a proposed line of newly designed, professional medium-format
120-film cameras.  The first product is **ABBE 645**; ABBE 67 is the
next format study.  The platform is intended to preserve the character
and final capture of film while applying modern electronics where they
improve the photographic experience.

**Core proposition:** the film is the image sensor.  CMOS, computation,
and displays are assistance systems for live view, autofocus, metering,
exposure preview, UI, diagnostics, and optional digital contact sheets.
They do not replace the film exposure.

The commercial premise is low-volume professional manufacture: hundreds
of cameras per year can be meaningful.  Do not import mass-market
camera assumptions about tooling, chassis construction, or unit volume
without explicitly justifying them.

ABBE is a professional camera body targeted above USD $2,000 before
lenses.  Production hardware must be robust, serviceable, and designed
for years of use.  Hobby/development hardware (for example Arduino-class
modules, generic battery boards, breadboard wiring, and unqualified
motor drivers) can support a lab experiment but is never a production or
production-representative solution.  Professional does not mean
indiscriminate overbuilding: select the lowest-complexity, appropriately
qualified component that meets verified requirements with margin and a
credible lifecycle/supply plan.

## Source of truth

Read these before proposing or changing a design decision:

| File | Authority |
| --- | --- |
| `ABBE_Shared_Architecture.md` | Cross-format optical, electronics, power, firmware, manufacturing, and transport architecture. |
| `ABBE_Component_Candidates.md` | Dated, manufacturer-sourced investigation shortlist; parts and custom assembly approaches are not selected or qualified BOM entries. |
| `build.md` | Parts/assembly inventory, cost-ledger IDs, prototype stages, and workshop tooling; estimates and public prices are not supplier quotations or qualified selections. |
| `README.md` | Project entry point, document map, repository handling, and licensing overview. |
| `LICENSE` | Proprietary commercial licensing notice; no open-source or public commercial-use grant. |
| `ABBE_645_Product_Spec.md` | First-product requirements and 645-specific constraints. |
| `ABBE_67_Product_Spec.md` | 6x7 product study and its format-specific constraints. |
| `ABBE_67_Concept_Protected_v6.md` | Recovered concept/requirements source; mine it for lost product requirements, but do not let it silently override newer shared or product-specific mechanical decisions. |
| `B7E9B1F9-6F92-4160-AFF4-299A4962CED1.png` | ABBE 645 industrial-design/reference rendering; it is not an engineering drawing or a frozen dimensional specification. |

The Markdown specifications are confidential proprietary concept
documents belonging to Heather Gulledge / Alpenlogic, LLC.  Treat them
as private project material.  Do not publish, upload, or quote them to
external services without express authorization.

If two documents ever disagree, stop and flag the conflict rather than
silently reconciling it.  The shared architecture controls shared
interfaces; a product specification controls a format-specific design.

## Current product baseline

### ABBE 645 (first candidate product)

- Nominal film frame: approximately **56 x 41.5 mm**; target yield:
  approximately **15–16 exposures per 120 roll**.
- 645 is deliberately first because it lowers mirror, gate, shutter,
  and packaging risk while proving reusable systems.
- Its legacy-adapter opportunity also permits real-world validation and
  early professional use with selected existing 645 lenses before native
  ABBE lenses are ready.  This is a launch advantage, never a reason to
  compromise the native mount or optics.
- Initial native normal-lens class: approximately **75–80 mm f/2.8**.
- A short native register may enable adaptation of legacy Mamiya 645,
  Contax 645, Pentax 645, and possibly Pentax 67 lenses.  Native optics
  take priority over adaptation.
- The substantial right-hand grip is a structural part of the chassis,
  houses the removable battery, and must carry camera-plus-heavy-lens
  loads.  It is not a bolt-on motor-drive-style battery grip.

### ABBE 67 (follow-on product study)

- Nominal film frame: approximately **56 x 70 mm**; target yield:
  roughly **10 exposures per 120 roll**.
- Uses a dedicated, larger chassis for its gate, mirror, film path, and
  actuator loads; it must not inherit 645 dimensions that compromise the
  larger camera.
- Initial native normal-lens class: approximately **100 mm f/2.8**.
- Pentax 67 dimensions may inform engineering, but do not define the
  ABBE mount.

### Future formats

6x6 and 6x9 are potential family members.  A future 6x9 has an
approximately **82–84 mm** frame advance plus spacing.  They may reuse
platform modules and interfaces, but must receive their own mechanical,
optical, transport, ergonomics, and validation work.  Never treat the
645 chassis as a universal body shell.

## Architectural decisions currently established

### Exposure and viewing path

- Use a **full opaque flipping reflex mirror**.
- With the mirror down, lens light is directed through a calibrated
  relay/reduction optical assembly to a CMOS viewing sensor.
- With the mirror up, the path to film is fully clear; a
  **body-integrated focal-plane shutter** exposes the film.
- The EVF is an OLED display of the CMOS view.  A traditional
  pentaprism/focusing screen is not required merely because the exterior
  may resemble a prism camera.
- Relay/viewing calibration must establish correspondence between CMOS
  focus and the physical film plane.  This is a critical system-level
  requirement, not a cosmetic feature.

### Shooting and exposure modes

- All bodies support M, Av, Tv, and P with direct physical selection and
  EVF status, as defined in `ABBE_Shared_Architecture.md` under
  **2. Shooting and exposure modes**.
- Fully passive adapted lenses support M and stopped-down Av.  Tv and P
  require qualified body aperture control; manual focus alone does not
  restrict exposure modes.  Mode availability must reflect actual
  lens/adapter capability without silent substitution.
- Automatic exposure uses the selected film EI without changing it.
  Exposure modes are independent of focus and viewing-assistance settings.

### Electronics, firmware, and power

- Use an application/imaging processor for computational work, EVF/UI,
  AF algorithms, metadata, storage, and communication; use a separate
  low-power real-time MCU for deterministic mirror, shutter, transport,
  sensors, motors, and power-state control.
- Prefer common electronic modules with stable interfaces.  Allow
  format-specific carrier boards when connector, motor, sensor, or
  packaging constraints require them.
- Separate clean logic/imaging power from high-current mechanical/
  actuator power.  A mechanical stall must not brown out the processor
  or MCU.
- Use removable rechargeable Li-ion packs, USB-C PD, in-camera charging,
  protected power-path management, and electrical/thermal monitoring.
- On transport fault, preserve roll/frame/transport state, mark position
  uncertainty when appropriate, disable the actuator safely, and report
  the condition.  Do not assume a fault means the user can safely
  continue shooting.
- Size the viewing sensor and compute for calibrated live view, focus,
  metering, overlays, camera state, and any defined contact sheets—not
  for high-resolution digital medium-format image processing.  An
  APS-C-class Sony or comparable sensor is a viable study category, not
  a frozen component choice.
- Treat EVF quality as a central product requirement: exact format
  framing, a large immersive apparent view, low latency, focus-assist
  clarity, readable overlays, reliable outdoor/low-light usability, and
  user-adjustable diopter correction.  A direct manual EVF adjustment
  wheel/slider is the first-product baseline; menu/UI control is optional
  only if it proves a clear benefit.  It affects the user’s view of the
  display only and is never a substitute for film-plane/CMOS optical
  calibration.
- Sensor selection must verify ABBE-host-accessible dense PDAF/dual-pixel
  or equivalent focus-confidence data at live-view rates.  Do not accept
  an advertised AF sensor if its relevant data is locked inside a
  vendor-only stack.
- EVF Active Focus Point is a manual-focus-assistance study: automatic
  active-region selection with confidence-qualified feedback, not
  joystick-driven focus-box placement.  If it is not continuously on by
  user setting, at least two assignable physical rear controls must be
  able to invoke it at the eye.  Eye-presence sensing is not eye-gaze
  tracking; gaze guidance requires separate hardware, calibration,
  privacy, and fallback design.

### Film transport

- 120 film feeds supply spool -> film gate -> take-up spool; there is no
  rewind.
- Measure actual linear film/backing-paper travel with a guide roller or
  equivalent, rather than relying on take-up-spool rotation whose radius
  varies across a roll.
- A reusable film-motion sensing module is desirable.  Its target
  distance, spacing, acceleration, deceleration, tension, and recovery
  behavior are format-calibrated.
- Magnetic encoding is a candidate sensing technology, not a committed
  component selection.

### Chassis and manufacture

- Each format gets a **format-specific primary chassis**.  Reuse modules
  and interfaces, not a compromised universal center casting.
- Prototype and early-production baseline: precision CNC-machined
  **6061-T6 aluminum** chassis.
- At the intended first-year volume of fewer than roughly **300 bodies**,
  CNC aluminum is the established lower-cost baseline versus magnesium
  mold/casting setup.  Treat casting as a demonstrated-volume option,
  not a launch optimization.
- The chassis establishes lens-mount, mirror, shutter, film-plane,
  tripod, grip, and major-subassembly datums and load paths.
- The lens mount, chassis, integral grip backbone, and tripod interface
  form deliberate continuous load paths.  Cosmetic panels, grip skins,
  and battery doors are non-structural.
- Use local steel or other wear-resistant inserts where justified.
  Consider 7075 or another material only with analysis/test evidence.
- Near-net aluminum/magnesium casting plus CNC finishing is a later
  optimization, not a launch assumption.  Evaluate it with actual
  supplier quotations, tooling, qualification, scrap, finishing, and
  revision costs.
- Design the CNC chassis for practical low-volume manufacture and service:
  avoid high-volume-style inaccessible nooks, extreme packing, and
  difficult tool access merely to save tiny amounts of volume.  If radio
  operation requires it, use a deliberate RF-transparent nonstructural
  window or upper-housing component; aluminum is not a radio-transparent
  enclosure.

### Lenses and metadata

- Native electronic lenses use a robust common mount protocol for AF,
  aperture control, and calibrated metadata.
- The body-integrated focal-plane shutter is the launch baseline.
  Leaf-shutter interoperability is a future investigation, not a launch
  requirement.
- Record loaded-film box speed and photographer-selected exposure index
  as distinct metadata.

## Deliberately open decisions — do not present as settled

- Native lens mount geometry and final flange focal distance.  The
  645 55–58 mm discussion is only a study range.  Validate mirror swept
  volume, rear-element clearance, shutter packaging, native-lens design,
  and adapter geometry first.
- Exact CMOS, relay/reduction optics, calibration process, and permitted
  focus/parallax error across lens, distance, aperture, temperature, and
  production tolerance.
- Shutter model and performance envelope; flash synchronization,
  maximum speed, durability, acoustic/vibration behavior, and service
  strategy are not yet specified.
- Battery chemistry/package capacity, peak-current budget, connector,
  charge rates, thermal limits, removed-pack charging design, and field
  runtime targets.  A 2S 7.2–7.4 V pack is only a study starting point.
- Motor, actuator, sensor, encoder, tension-control, gate/pressure-plate,
  sealing, and recovery mechanisms.
- Exact common-module boundaries, electrical connectors, software
  protocols, data schema, security/update strategy, and test fixtures.
- Environmental operating range, ingress protection, drop/vibration
  targets, reliability/life targets, serviceability, regulatory path,
  production test/calibration, supply chain, unit economics, and final
  industrial dimensions.

## Working rules for future contributors

1. Separate **confirmed requirements**, **engineering hypotheses**, and
   **validated measurements** in every proposal.  A concept render,
   legacy-camera dimension, or nominal film size is not a manufacturing
   tolerance.
2. Preserve the central split: reusable electronics/firmware/interfaces
   and format-specific precision mechanics.  Do not trade film-plane,
   mirror, shutter, or ergonomic correctness for superficial parts
   commonality.
3. Treat the optical chain (mount -> mirror -> shutter -> film plane;
   mirror -> relay -> CMOS) as a coupled tolerance stack.  Any change to
   one datum requires an alignment and calibration impact assessment.
4. Treat 120 film as a variable physical material.  Validate transport
   with real backing paper and representative films, at beginning/middle/
   end roll radii and across temperature/humidity, not only with a fixed
   motor rotation model.
5. Design faults to preserve the exposed/unexposed state of film and
   give the photographer an honest recovery path.  Never silently infer
   frame position after a slip or interrupted advance.
6. Keep structural and cosmetic CAD assemblies distinct.  Precision
   datums, mount interfaces, film plane, shutter references, tripod
   insert, and grip load path need controlled drawings, material/finish,
   tolerance, and inspection plans before CNC programming.
7. For any part proposed for reuse, define its mechanical envelope,
   datum scheme, electrical/pin interface, firmware protocol, calibration
   parameters, environmental limits, revision compatibility, and test
   evidence.  “Fits both bodies” alone is not reuse.
8. Do not let legacy lens adaptation constrain the native mount or first
   native optics.  Adapters should be designed as bounded compatibility
   products with documented limits.
9. Keep visual concepts explicitly labeled as concepts until physical
   packaging, controls, display visibility, thermal behavior, assembly,
   and service access are validated.
10. When CAD/CAM work begins, do not create production CNC toolpaths from
    conceptual dimensions.  Require a released drawing/model revision,
    material/temper, datum strategy, tolerance stack, workholding plan,
    tool list, simulation, inspection plan, and controlled postprocessor.
11. Do not turn an engineering-rig component into a camera component by
    default.  Before a production selection, document qualification,
    protection, operating margin, lifecycle/availability, manufacturability,
    service strategy, and verification evidence; avoid unjustified
    component excess as carefully as hobby-grade shortcuts.
12. Documentation refactors must preserve requirements, constraints, and
    open decisions. Compare against the pre-edit version and recovered v6
    source as needed; reorganizing is not permission to simplify away a
    feature. Keep shared requirements authoritative and component research
    in the linked shortlist, with sources and qualification gaps explicit.

## Recommended next engineering artifacts

These are proposed work products, not completed work:

1. System requirements and verification matrix with measurable targets.
2. 645 optical/mechanical packaging envelope and tolerance-stack study,
   including native register tradeoffs and film-plane calibration.
3. 120-film transport risk-reduction rig using real film/backing paper;
   characterize linear travel, tension, slip, and fault recovery.
4. Power budget and actuator-current transient characterization; derive
   battery, BMS, PD, rail-isolation, and thermal requirements.
5. Common-module interface-control documents (ICDs) for processor/MCU,
   power, transport sensing, controls, EVF/CMOS, lens mount, and service
   diagnostics.
6. Structural load cases and finite-element analysis for mount, grip,
   tripod, chassis, and adapted-lens use; convert results into prototype
   test plans.
7. Calibration, end-of-line test, firmware-update, fault logging, and
   field-service strategy before locking architecture around unserviceable
   assemblies.

## Repository conventions

- Designated remote: `https://github.com/heather7532/ABBE.git`. Local Git
  initialization is blocked by managed `.git` filesystem permissions.
  Do not claim the remote is configured or private without verification;
  remote configuration alone does not authorize a push or publication.
- The project is proprietary/commercial, not open source. Preserve the
  `LICENSE` notice and third-party rights; separate signed agreements
  govern commercial grants, confidentiality, and contributor ownership.
- Keep build cost labels P (public price), E (unverified planning estimate),
  and Q (quote/design required) distinct. Never count mutually exclusive
  candidates together, treat unknowns as zero, or conflate workshop/NRE
  spend with per-camera material cost.
- This repository currently contains concept specifications and a render;
  it is not yet a source-code or released-CAD repository.
- Preserve existing document names and the confidentiality notice.
- Prefer additive, reviewable documentation changes.  Do not silently
  rewrite settled architecture to make a new idea fit.
- Name future deliverables with format and revision, for example
  `ABBE_645_Transport_Rig_Test_Plan_r01.md` or
  `ABBE_Common_Lens_Mount_ICD_r01.md`.
- Keep BOMs, drawings, CAD, CAM, firmware, test data, and supplier files
  under version control with clear released vs. experimental status once
  those artifacts are introduced.

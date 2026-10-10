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

## Active engineering phase — October 10, 2026 owner-directed scope expansion

**Cost and specify a complete, battery-powered functional ABBE 645 prototype.**
B2/B3 remains the first viewing/focus/mirror/shutter risk-reduction bench,
not the complete prototype or the only active costing scope.
This owner instruction explicitly supersedes the older split-compute,
screenless relay and dense phase-data prerequisite. Do not restore those
assumptions from the recovered v6 or older cost tables.

- One opaque primary mirror → matte focusing screen → simple fixed
  reduction relay → one viewing CMOS above the screen.
- One real-time MCU, bare metal/light RTOS, handles viewing, contrast/
  peaking, overlays and mirror/shutter safety. No application processor,
  companion MCU, complex compute power-management IC, DDR/gigabyte RAM
  or FPGA/custom high-speed translator.
- No separate autofocus sensor, sub-mirror, secondary linkages or
  second-mirror stops. Primary-mirror up/down stops and sensing remain.
- Rigid integrated high-density Micro-OLED capsule; manual optical diopter
  retained. Standard bridges only, with exact compatibility verified.
- Keep B2/B3 and complete-camera costs separate in `build.md`: B01–B23
  is the bench; F01–F44 is the standalone complete-camera BOM. Never
  add both installed totals or price a bench as a full camera.
- The complete prototype includes CNC enclosure/integral grip, actual
  automatic 120 transport, integrated rear screen/full controls, protected
  removable grip battery, USB-C charging, wireless, adapter and a
  full-645 shutter. Bare materials/2–4-layer PCBs and owner workshop
  fabrication remain the cost basis.
- Keep required charger/BMS/protection even though the compute PMIC
  architecture is removed. Standard display/radio controllers are
  peripherals, not separate camera-control/application MCUs.
- Paid engineering is now a separate priced optional assistance package,
  not camera parts or a turnkey outsourced-development promise. No
  production tooling, certification campaign, outsourced yield model or
  commercial launch framework returns to the prototype budget.
- Separate reusable workshop investment: Nomad 4 $5,400, assembled Prusa
  CORE One-class $1,299, cutters/workholding and basic electronics tools.
  Fusion is a recurring license, not camera material or one-time equipment.

**Engineering gates:** H563 lacks native DSI display output; the example
ECX339A is LVDS, not MIPI. Investigate a graphics-capable single MCU such
as U5A9 plus documented camera/display bridges, or reselect compatible
sensor/panel interfaces. No combination is qualified yet. Low-quantity
Sony pricing is unquoted. Screen grain rejection and film-plane agreement
must be measured before claiming reliable focus feedback.

Full-camera enclosure, transport, rear display, controls, battery/charging
and wireless are now in the complete prototype scope, but not the bench
subtotal. Native lenses, powered adapters, gaze/subject tracking and
commercial lifetime/environmental qualifications stay separate. Manual
lenses do not gain powered aperture/AF control by virtue of this scope
expansion. Shutter speed/sync targets are explicit prototype studies,
not established product ratings; a serviced donor is an allowed prototype
investigation, not a production-sourcing decision.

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

- Use one **full opaque flipping primary reflex mirror**.
- Mirror down: taking lens → mirror → matte focusing screen → fixed
  reduction relay → one viewing CMOS directly above the screen.
- Mirror up: fully clear path → body-integrated focal-plane shutter → film.
- The EVF displays the screen-derived CMOS image. A focusing screen is
  required by the new baseline; a pentaprism is not.
- Calibrate screen image plane to film plane, mirror repeatability and
  relay mapping. Validate scene focus across the field, lenses and light
  levels; a crisp image of matte grain is not a focus-success measurement.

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

- Use **one real-time MCU** for all functions, bare metal or lightweight
  RTOS. Separate deterministic timer/interlock paths from bounded
  acquisition, focus/graphics and UI tasks; video DMA must not corrupt
  shutter timing or prevent shutdown.
- MCU candidates: graphics-capable STM32U5A9 first investigation;
  STM32H563 only with a proved compatible reduced-memory display path.
  Distinguish CSI-2 camera input from DSI display output. These candidates
  require a documented camera bridge for a CSI-2 sensor.
- Prefer stable common interfaces and simple 2–4-layer boards; prove
  package escape/return-path feasibility. Format-specific carriers may
  differ without adding compute tiers.
- Budget internal RAM and optional small static SRAM/PSRAM explicitly,
  not DDR. Do not assume a native high-density EVF frame fits SRAM or that
  the panel can be driven at full-native 60 Hz.
- Keep clean logic/viewing rails separate from actuator transients.
  Simple regulators, required panel rails, current limits, watchdogs and
  reset protection remain necessary; a stall must not brown out the MCU.
- B2/B3 bring-up uses a protected bench supply. The complete prototype
  must run from its protected removable grip battery and provide USB-C
  charging; include these material costs and validate power transitions.
- One IMX283/IMX299-class CMOS supplies the view and contrast/peaking.
  Actual sensor mode, low-quantity supply and delivered cost remain open.
  High megapixel recording and mandatory phase-data access are excluded.
- Focus feedback must agree with the film plane and reject screen grain.
  Contrast/peaking alone does not supply signed defocus, subject distance
  or numeric DOF. Autofocus needs controllable lens movement; passive
  manual lenses receive assistance, not automatic actuation.
- Preserve central EVF quality: negative-size/aspect framing, immersive
  apparent view, readable overlays, measured latency and low-light use.
  Manual wheel/slider is the optical diopter baseline, independent of
  screen/film-plane calibration.
- EVF Active Focus Point selects regions automatically, not by joystick.
  Persistent setting or at least two assignable physical rear controls
  must invoke it at the eye. Eye presence is not eye-gaze tracking;
  gaze and subject-recognition functions remain separate deferred studies.
- Complete-prototype transport faults must preserve exposure/frame state, explicitly
  mark uncertainty and safely disable actuation. The same MCU is the
  authority; UI tasks cannot infer an ambiguous advance is safe.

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
- Exact screen/CMOS/relay prescription, grain rejection, calibration,
  field focus error and behavior across lens, distance, aperture and
  temperature. Simple low-cost optics have not been validated.
- Exact single-MCU/video chain, standard bridges, panel timing/mapping,
  framebuffer budget, supported EVF resolution/refresh and four-layer
  package/routing feasibility. Example parts are not a purchase-ready set.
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
   mirror -> matte screen -> fixed relay -> CMOS) as a coupled tolerance
   stack. Any datum change requires an alignment/calibration assessment.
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
    Owner-directed architecture changes are exceptions, but record exactly
    which earlier constraints are superseded and synchronize current docs.
13. Keep active-phase cash separate from deferred product features, owner
    effort and reusable workshop investment. Provisional component
    allowances are not quotations, verified functionality or a retail
    margin calculation. Never solve an interface gap by silently restoring
    a removed processor, second sensor/mirror or FPGA.

## Recommended next engineering artifacts

Current staged prototype priority:

1. Obtain exact sensor/panel interface documentation and first-order
   prices; prove one camera-bridge → MCU → display chain with test patterns.
2. Define bounded memory, acquisition/display rate and worst-case
   shutter-timer/interrupt/DMA behavior.
3. Design a 645 mirror/screen/relay bench with film-plane reference and
   fixed reduction optics; measure focus agreement and grain rejection.
4. Build a conservative full-645-aperture shutter test mechanism;
   instrument timing, clearance, light leaks and fault shutdown.
5. Release small fixture revisions with datums, machining setup and
   inspection records; use print → CNC → measure → revise loops.
6. Integrate automatic 120 transport, full CNC enclosure, grip battery/
   charging, rear UI and wireless; record real-film results and offline
   operation. A populated BOM is not a functional prototype.
7. Verify complete-camera shutter targets and measured exposure
   uniformity; never transfer a donor's factory rating without retesting.

Native-lens programs, advanced recognition and commercial qualification
remain separate from prototype material cash. Structural/power, transport,
storage/schema and fault-safety analysis are required as their complete
assemblies are designed; they are not unpriced magical integrations.

## Repository conventions

- Verified October 10, 2026: local repository is initialized, branch is
  `main`, and `origin` is `https://github.com/heather7532/ABBE.git`.
  Do not repeat the obsolete “Git initialization blocked” note. Repository
  visibility was not verified; local configuration does not establish
  privacy. Check current status before any Git operation.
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

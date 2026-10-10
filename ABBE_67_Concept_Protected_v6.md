# Modern 6×7 Film Camera System

> **Recovered-source status (2026-10):** This v6 document preserves
> requirements and product ideas recovered from an earlier ABBE 67-first
> concept. It is not the current launch-sequencing authority. ABBE 645
> is the initial body because its legacy-lens adapter path enables
> real-world validation and immediate value for current medium-format
> lens owners before native ABBE lenses are available. Refer to
> `ABBE_645_Product_Spec.md`, `ABBE_67_Product_Spec.md`, and
> `ABBE_Shared_Architecture.md` for current architecture. Do not let
> this historical document override newer mechanical or platform
> decisions without an explicit review. In particular, its sub-1 kg and
> magnesium-structure discussion has been superseded: CNC-machined 6061-
> T6 aluminum is the current lower-cost low-volume structural baseline;
> casting is a later demonstrated-volume option.

## Concept and Platform Direction

### ABBE 67: a professional modern camera whose image sensor happens to be film

**ABBE** is the working name for a new family of modern professional
film cameras. The name reflects the Gulledge system concept: a camera
platform designed from first principles around film as a premium
photographic medium rather than as a legacy constraint.

At the time this recovered v6 concept was written, **ABBE 67** was
envisioned as the first camera in the line: a native 6×7 professional
120-film camera.  The current launch sequence begins with ABBE 645;
ABBE 67 remains the native 6×7 follow-on body.

Film should not feel like a liability.

A new 6×7 system designed from the ground up should preserve what makes
film desirable---the physical negative, chemistry, tonal behavior,
grain, highlight response, and the imperfect perfection of an analog
image---while eliminating as much of the accidental difficulty of
traditional film photography as possible.

The goal is not to recreate a Pentax 6×7 with newer electronics. It is
to design the film camera that might exist today if professional
film-camera development had never stopped.

The photographer should be able to raise the camera to the eye and
encounter a familiar modern experience: accurate TTL metering,
autofocus, exposure modes, an electronic viewfinder, automatic film
transport, exposure preview, depth-of-field preview, roll and frame
information, and useful metadata. When the shutter is released, however,
the digital viewing system gets out of the optical path and the
photograph is made directly on 6×7 film.

That changes the economics and psychology of ten frames per roll. Ten
frames are much more approachable when modern focusing, metering,
transport, and exposure assistance make eight good photographs out of
ten a realistic expectation instead of two or three technically
successful frames.

The scarcity of 6×7 becomes part of the luxury rather than a penalty.

This system should also be approachable to photographers who have only
known digital cameras. The operating experience should feel modern and
immediately understandable, while the resulting photograph remains
unmistakably physical film rather than a digital simulation of film.

------------------------------------------------------------------------

## Brand and Product Naming

**ABBE** is the working company and camera brand.  This recovered
concept originally treated the **ABBE 67** as the first camera; current
product sequencing begins with ABBE 645.

The branding should remain deliberately simple:

-   **ABBE** on the viewfinder/upper viewing housing.
-   **67** alone on the upper-right front of the camera body.
-   Native lenses carry the ABBE name with focal length and maximum
    aperture.
-   Future formats can extend the family naturally, for example **ABBE
    645**, without introducing a separate system-name layer.

No prescribed pronunciation is required for the brand. Natural readings
such as "Abby" or "A-B" are acceptable; recognition and meaning are
expected to come from the product and the reputation built around it.

The current wordmark direction is a modern, slightly softened geometric
sans treatment derived from the A11 branding study. A separate optical
symbol remains optional rather than mandatory.

### Current Brand Application

The current industrial-design direction places the **ABBE** wordmark
prominently on the upper viewing housing, with the model designation
**67** alone on the upper-right front of the body. Native lenses carry
the ABBE brand with focal length and maximum aperture.

![ABBE 67 current branding concept](ABBE_67_brand_render.png)

**Figure 1 --- ABBE 67 branding concept.** Current visual direction
using the modern rounded geometric ABBE wordmark, a restrained model
designation on the body, and matching native-lens branding. The body
shown is a styling concept rather than a frozen mechanical design.

# 1. Platform Architecture

## 1.1 ABBE Identity

**ABBE** is the umbrella camera and lens platform. Individual models
identify their native film format in the model name.

The body proposed first in this historical concept was:

> **ABBE 67**

where **GS** identifies the ABBE line, **67** identifies the native 6×7
format, and **Mark I** identifies the first generation of the body.

This naming leaves room for future ABBE bodies without forcing them to
share the ABBE 67's exact mechanical or optical architecture.

## 1.2 Native 6×7 Platform

The **ABBE 67** is unapologetically a native 6×7 ABBE camera using 120
film.

The initial platform should optimize for approximately 56 × 70 mm
negatives and roughly ten exposures per 120 roll. It should not
compromise the first-generation camera or lenses merely to support
hypothetical future formats.

Future 645, 6×6, or 6×9 products may reuse software, electronics,
protocols, user-interface concepts, and control architecture. They do
not need to share the same optical system or lens image circle.

The architectural principle is:

> The platform should not unnecessarily prevent adaptation to other 120
> formats, but the 6×7 camera remains a dedicated native product rather
> than a compromised derivative.

## 1.3 Reflex TTL Electronic Viewing Architecture

The current preferred architecture uses a conventional fully reflecting
reflex mirror rather than a permanently translucent beam splitter.

### Viewing state

With the mirror down:

1.  Light enters through the actual taking lens.
2.  The mirror redirects the complete image into an electronic sensing
    path.
3.  A CMOS sensor receives the TTL image.
4.  The CMOS system provides:
    -   EVF imagery
    -   autofocus
    -   subject/eye detection
    -   TTL exposure metering
    -   exposure analysis
    -   depth-of-field viewing
    -   long-exposure prediction
    -   optional digital contact-sheet imagery

The viewing CMOS is an instrumentation sensor, not the photographic
medium.

### Exposure state

At shutter release:

1.  Focus and exposure are finalized.
2.  The reflex mirror moves completely out of the optical path.
3.  The focal-plane shutter operates.
4.  The taking lens projects directly onto the 6×7 film.
5.  No beam splitter remains in the photographic path.

The principle is simple:

> During composition, electronics own the optical path. During exposure,
> film owns the optical path.

This eliminates the permanent light loss inherent in a fixed splitter.
There is no need to sacrifice 5%, 10%, 15%, or more of every exposure to
support the electronic viewing system.

## 1.4 Electronic Viewing Module

The reflex mirror does not need to feed a traditional focusing screen
and enormous optical pentaprism.

Instead, the upper housing contains a compact electronic viewing module
consisting conceptually of:

-   relay/reduction optics
-   CMOS sensor
-   image processor
-   autofocus processing
-   metering engine
-   EVF display and optics

The CMOS does not need digital-camera-class photographic resolution. Its
requirements should be driven by autofocus, metering, viewfinder
quality, sensitivity, dynamic range, power consumption, readout speed,
and long-term component availability.

A modest-resolution sensor with excellent low-light behavior may be
preferable to a high-resolution still-imaging sensor.

## 1.5 Focus-Plane Calibration

The electronic viewing path must be precisely optically conjugate with
the film plane.

A focus indication that is correct on the CMOS but incorrect at the film
plane is unacceptable, particularly with fast 6×7 lenses and shallow
depth of field.

Mechanical precision should establish the fundamental relationship.
Factory electronic calibration can characterize residual body and lens
variation.

Individual bodies and lenses may carry calibration information rather
than relying exclusively on nominal design values.

## 1.6 Autofocus Philosophy

Autofocus accuracy is more important than extreme tracking speed.

With only approximately ten frames per roll and shallow depth of field
from fast medium-format optics, a missed focus point is expensive.

The system should support modern subject-aware autofocus where
practical, particularly eye detection for portraiture.

Low-light autofocus can use the full viewing CMOS signal before
exposure. The film's ISO does not limit the electronic viewing sensor's
gain.

## 1.7 Exposure System

The camera should support:

-   Manual
-   Aperture Priority (Av)
-   Shutter Priority (Tv)
-   Program (P)
-   exposure compensation
-   AE lock
-   TTL metering
-   external-meter workflows
-   film box ISO and separately selected Exposure Index (EI)

Photographic exposure semantics must remain compatible with the broader
photographic ecosystem. Standard concepts such as f-number, shutter
duration, ISO/EI, stops, EV, flash metering, and external light meters
must behave as photographers expect.

Internally, the camera can know much more precise calibrated values than
are exposed in the user interface.

## 1.8 Film-Aware EVF

The EVF should normally represent the exposure expected on the loaded
film rather than behaving like an automatically normalized
digital-camera display.

If the selected film/EI and current aperture/shutter combination would
produce a dark exposure, the normal viewfinder should communicate that.

A separate explicit **Low-Light Assist** mode can increase CMOS gain for
composition and focusing without implying that the film will record the
scene that brightly.

Low-Light Assist must be clearly identified in the EVF.

## 1.9 Long-Exposure Prediction

Long-exposure support should be a signature capability.

Because the camera can measure the scene electronically while knowing
the selected film profile, EI, aperture, and intended exposure time, it
can predict accumulated film exposure.

Film profiles may include reciprocity-failure data. The camera could
therefore distinguish between:

-   metered exposure time
-   film-specific reciprocity-adjusted exposure time
-   photographer-selected exposure time

This is particularly valuable for landscape, night, architectural, and
long-exposure work.

## 1.10 Mirror and Shutter Operation

A large reflex mirror is mechanically feasible; the Pentax 6×7 family
already demonstrates that the required optical geometry can fit within a
practical body.

A modern implementation should investigate motor-controlled mirror
movement with controlled acceleration and deceleration rather than
simply reproducing a historical spring-driven mechanism.

Critical/tripod exposure modes could raise the mirror and allow
vibration to settle before opening the shutter.

Body accelerometers could potentially provide vibration-aware exposure
timing.

A body focal-plane shutter is the expected baseline. Future lenses may
optionally support leaf shutters if high-speed flash synchronization
justifies them.

## 1.11 Automatic Film Transport

Manual winding is eliminated.

The camera should provide:

-   automatic loading/positioning assistance
-   automatic frame advance
-   accurate 6×7 frame spacing
-   electronic frame count
-   end-of-roll detection
-   roll rewind/wind completion behavior appropriate to 120 film
-   transport diagnostics

Film transport reliability and film flatness are critical professional
requirements.

------------------------------------------------------------------------

## 1.12 Preliminary Reference Architecture and Dimensional Layout

The following concept illustration captures the current ABBE 67 reflex
architecture and provides a starting point for dimensional packaging
work.

![ABBE 67 preliminary cutaway, exploded view, optical path, and
dimensional layout](ABBE_67_architecture_reference.png)

**Figure 1 --- Preliminary ABBE 67 reference architecture.** The drawing
illustrates the intended relationship among the lens mount, reflex
mirror, relay/reduction optics, CMOS viewing sensor, focal-plane
shutter, 56 × 70 mm film gate, and spool-to-spool 120 transport. It also
illustrates mirror-down viewing/AF/metering and mirror-up film exposure
states.

The dimensional values derived from the Pentax 6×7 are **reference
constraints and starting points, not frozen ABBE 67 production
dimensions**:

-   72 mm Pentax inner mount/throat diameter: useful historical
    reference for the scale of a proven 6×7 reflex mirror box.
-   84.95 mm Pentax flange focal distance: useful packaging reference,
    but the native ABBE mount geometry remains to be designed.
-   56 × 70 mm nominal image gate: native ABBE 67 film-image
    requirement.
-   Approximately 89.6 mm frame diagonal: establishes the minimum
    full-frame optical coverage requirement before appropriate design
    margin.
-   External body dimensions shown in the illustration are conceptual
    estimates only.

The final ABBE 67 geometry should be driven by the native lens mount,
mirror sweep and clearance envelope, shutter package, film-flatness
requirements, automatic transport, relay optics, CMOS module, EVF,
integrated grip, battery, and electronics packaging. The Pentax 6×7 is
evidence that the required mechanical envelope is practical; it is not
the ABBE 67 mechanical architecture.

# 2. Physical Body Design

## 2.1 Pentax 6×7 as an Envelope, Not a Template

The Pentax 6×7 provides a useful reference for the approximate physical
scale required by a 6×7 mirror box, film gate, focal-plane shutter, and
120 film transport.

Its architecture and ergonomics should not be copied.

The new camera does not need:

-   a massive optical pentaprism
-   a removable prism interface
-   a manual wind lever
-   traditional mechanical shutter-speed hardware
-   legacy mechanical control packaging
-   an accessory-style external grip

The primary mandatory central volume is the optical/mirror box and the
film path surrounding it.

## 2.2 Mirror Box as the Dimensional Anchor

The mirror sweep, lens mount, shutter, and 6×7 film gate define the
central camera geometry.

The film supply and take-up spool chambers define additional minimum
width, but they do not require the same external packaging as historical
cameras.

Industrial design should begin by packaging:

1.  lens mount
2.  mirror sweep
3.  shutter
4.  film plane/gate
5.  supply spool
6.  take-up spool

Everything else should be fitted around those hard constraints.

## 2.3 Integrated Modern Grip

A deep built-in right-hand grip should be part of the body rather than
an accessory.

One of the 120 spool chambers can occupy body volume behind the grip.
The grip therefore does not have to represent entirely additional camera
width.

The grip provides substantial useful internal volume for:

-   battery
-   power-management electronics
-   wireless electronics
-   I/O
-   controls
-   potentially other low-volume electronics

Placing the battery low and forward can also help balance larger
medium-format lenses.

The grip should provide modern shutter-button placement and allow the
camera to be held like a contemporary professional camera rather than a
large rectangular box.

## 2.4 Reduced Upper Housing

The characteristic Pentax pyramid-shaped prism housing is unnecessary.

The upper body needs only enough volume for the CMOS viewing path, relay
optics, EVF, and related electronics.

The optical path may potentially be folded to reduce vertical height.

The result should still visibly accommodate the large central 6×7
optical system, but the upper housing can be substantially less massive
than a traditional 6×7 pentaprism.

## 2.5 Width and Packaging

The body can potentially be somewhat narrower than a Pentax 6×7 because:

-   the manual wind lever and its sweep disappear
-   mechanical control assemblies disappear
-   electronics can be distributed into the grip and upper housing
-   one film spool can package behind the grip
-   there is no removable optical prism system

The goal should not be arbitrary miniaturization. Reliability, film
flatness, mirror clearance, ergonomics, and structural stiffness take
priority over shaving millimeters.

## 2.6 Weight

The system should aggressively reduce weight without compromising
professional durability.

Candidate construction methods include:

-   magnesium structural chassis
-   carbon- or glass-reinforced engineering polymers
-   precision steel/aluminum inserts at high-load locations
-   lightweight mirror construction
-   modern compact motors
-   engineered polymer gears where appropriate
-   metal film rails and pressure-plate surfaces where required

A body under approximately 1 kg should be an engineering objective.
Roughly 800--900 g would be an attractive stretch region if durability
and mechanical performance permit it.

The intent is not to make 6×7 tiny. It is to remove historical mass that
no longer serves a purpose.

## 2.7 Rear Display

A small rear display is useful but should not dominate the camera.

Its purposes include:

-   roll setup
-   film selection
-   roll/frame information
-   digital contact sheet
-   metadata review
-   wireless status
-   diagnostics
-   a limited number of camera preferences

It does not need to become the center of a complex digital-camera menu
system.

During normal photography, most relevant status information belongs in
the EVF.

------------------------------------------------------------------------

# 3. Control Surface

## 3.1 Philosophy

The camera should have direct physical controls for photographic actions
and use software primarily for configuration and information.

The photographer should not have to navigate menus to operate the
camera.

## 3.2 Primary Physical Controls

Expected dedicated controls include:

-   shutter release
-   AF-ON / back-button focus
-   depth-of-field preview
-   exposure-mode selection
-   AE lock
-   exposure compensation access
-   Low-Light Assist
-   EI/ISO access
-   front command wheel
-   rear command wheel

Mode selection should provide the familiar:

-   M
-   Av
-   Tv
-   P

## 3.3 Command Wheels

Front and rear command wheels provide the normal shooting controls.

A conceptual default:

### Manual

-   front: aperture
-   rear: shutter

### Aperture Priority

-   front: aperture
-   rear: exposure compensation

### Shutter Priority

-   rear: shutter
-   front: exposure compensation

### Program

-   program shift and/or exposure compensation

Exact assignment can remain configurable without turning the camera into
a menu-driven system.

## 3.4 ISO and EI

ISO should not behave like digital-camera ISO.

Film box ISO is primarily a property of the loaded roll. Exposure Index
is the photographer's chosen exposure rating for that roll or,
intentionally, a portion of it.

Changing EI should require a deliberate operation so that it cannot be
bumped accidentally.

For example:

> Hold EI/ISO button + rotate command wheel.

The EVF should make the distinction visible when relevant:

> HP5 PLUS 400 \| EI 800

Changing EI during a roll should be recorded in frame metadata.

## 3.5 Depth-of-Field Preview

Depth-of-field preview should physically stop the taking lens to the
selected aperture.

Because the viewing CMOS can electronically compensate display
brightness, the photographer can observe actual optical depth of field
without the severe viewfinder darkening of traditional SLRs.

This is a significant advantage of the reflex-CMOS architecture.

## 3.6 EVF Information

The EVF should provide concise photographic information rather than
digital-camera clutter.

Typical information may include:

-   film stock
-   box ISO
-   EI
-   frame number / frames remaining
-   aperture
-   shutter speed
-   exposure compensation
-   meter state
-   AF target/status
-   flash status
-   Low-Light Assist indication
-   long-exposure/reciprocity information when relevant

For example:

> HP5 400 \| EI 800 \| 07/10\
> 1/125 \| f/2.6 \| +0.3 EV

The EVF is the primary operational status display.

------------------------------------------------------------------------

# 4. Software and Metadata

## 4.1 Film as a First-Class Object

The camera should understand film stocks rather than treating ISO as an
isolated number.

It should ship with a configurable database of popular film types and
speeds.

A user loading film can select from favorites, recently used stocks, or
the larger installed library.

Users must be able to create and edit custom film profiles.

Film definitions should be data rather than hard-coded firmware so that
new, discontinued, specialty, or personally characterized films can be
added without a firmware release.

## 4.2 Film Profile

A conceptual Film Profile may contain:

-   manufacturer
-   stock name
-   box ISO
-   process type
-   negative/positive type
-   color/monochrome
-   reciprocity characteristics
-   useful exposure characteristics
-   user notes
-   profile identifier

The profile should not confuse the manufacturer's box speed with the
photographer's selected EI.

## 4.3 Roll Record

Loading a roll creates a persistent Roll Record.

Conceptually:

``` text
Roll
  rollId
  filmProfileId
  boxISO
  EI
  loadedAt
  unloadedAt
  frameCount
  developmentIntent
  userNotes
```

Examples of development intent might include normal, +1, -1, or a custom
note. This should not redefine the underlying film stock.

## 4.4 Frame Record

Every shutter release creates a Frame Record associated with the current
roll.

Potential metadata includes:

-   Roll ID
-   frame number
-   film stock
-   box ISO
-   EI
-   lens model
-   actual/calibrated focal length
-   aperture
-   shutter duration
-   exposure compensation
-   metering mode
-   focus distance
-   AF target information where useful
-   date/time
-   flash state
-   external-meter information
-   long-exposure prediction
-   reciprocity compensation
-   optional GPS from a paired device
-   camera and lens identifiers

## 4.5 Digital Contact Sheet

The viewing CMOS can optionally capture a small reference image at the
time of exposure.

This is not intended to be a second photographic output.

The feature should be framed as a **Digital Contact Sheet**.

Possible modes:

-   Off
-   Metadata Only
-   Preview + Metadata

The preview exists to answer practical questions such as:

-   What did I photograph?
-   What was the composition?
-   Were the subject's eyes open?
-   Which frame on this roll was this?
-   What settings did I use?

It should not pretend to predict the exact chemical rendering of the
developed film.

The camera need not provide RAW capture, high-resolution digital stills,
elaborate playback editing, or other features that would turn the
sensing system into a competing digital camera.

## 4.6 Film-Edge Identification

The camera should investigate exposure-data imprinting in the unused
film margin.

A compact optical/LED writer could place:

-   Roll ID
-   frame number
-   selected core exposure information
-   a compact machine-readable identifier

on the film edge outside the photographic image.

Human-readable information should survive independently of the camera's
database.

The machine-readable identifier provides a durable bridge between the
physical negative and the electronic metadata.

## 4.7 Sidecars and Open Metadata

Camera metadata should be exportable using an open, documented format.

A roll might export conceptually as:

``` text
ROLL-00427/
    roll.json
    frame-01.json
    frame-01.jpg
    frame-02.json
    frame-02.jpg
    ...
```

The exact format remains to be designed, but it should not require
proprietary software to interpret basic photographic metadata.

## 4.8 FieldLight Integration

FieldLight is a natural downstream consumer of the camera's roll and
frame metadata.

After film development and scanning, FieldLight could associate a
scanned negative with its Roll ID and Frame ID and restore metadata that
film photography normally loses.

The resulting scan or sidecar could contain standard EXIF/XMP-compatible
information such as:

-   camera
-   lens
-   focal length
-   aperture
-   exposure time
-   capture date/time
-   GPS

Film-specific information can be represented through appropriate
XMP/custom metadata where standard EXIF has no suitable field:

-   film stock
-   box ISO
-   EI
-   Roll ID
-   frame number
-   development intent
-   reciprocity information

The physical negative, camera metadata, digital contact-sheet preview,
and final scan therefore remain connected throughout the workflow.

## 4.9 Wireless and External Systems

The camera should support modern wireless connectivity where it adds
photographic value.

Potential uses include:

-   metadata synchronization
-   FieldLight/companion application synchronization
-   firmware and film-profile updates
-   phone-assisted GPS
-   wireless flash systems
-   external incident/spot-meter input

Exposure measurement and lighting control should remain separate
architectural services.

A professional photographer should still be able to use an external
meter and conventional exposure values without proprietary conversion.

------------------------------------------------------------------------

# 5. Lens System

## 5.1 Philosophy

The lens line is a new medium-format optical system and should not be
constrained unnecessarily by traditional 35mm marketing conventions.

At the same time, it must remain interoperable with the established
photographic ecosystem.

Aperture, focal length, shutter speed, stops, ISO/EI, EV, flash
metering, and external light-meter behavior must retain their normal
photographic meanings.

## 5.2 Light Is a Primary Requirement

Fast optics are not optional luxury specifications on a professional
film camera.

A digital camera can compensate for a slower lens by increasing
electronic ISO. Film cannot.

If ISO 100 film is loaded, the photographic medium remains ISO 100
regardless of the sophistication of the camera electronics.

Lens priorities should therefore broadly be:

1.  light gathering / useful maximum aperture
2.  optical quality across the 6×7 frame
3.  autofocus accuracy
4.  rendering
5.  professional mechanical quality
6.  weight
7.  physical size
8.  manufacturing cost

Size and weight matter, but they should not drive the system toward
unnecessarily slow glass.

## 5.3 Standard Photographic Aperture Semantics

Because the reflex mirror moves completely out of the photographic path
during exposure, the lens system no longer needs to compensate for
permanent TTL light diversion.

Native ABBE lenses should therefore use conventional photographic
f-number semantics and familiar aperture values. A stated f/2.8, f/2.4,
or other aperture should mean what photographers, external light meters,
flash systems, and photographic software expect it to mean.

Internal calibration may still characterize actual transmission and
manufacturing variation more precisely, but the user-facing lens
specification and exposure controls should remain conventional and
interoperable.

## 5.4 Electronic Lens Identity and Calibration

Each native lens should contain nonvolatile identification/calibration
data.

Potential information includes:

-   lens model and serial number
-   nominal and calibrated focal length
-   maximum geometric aperture
-   aperture/iris calibration curve
-   measured transmission characteristics
-   focus-position calibration
-   focus-distance mapping
-   lens-specific AF calibration
-   firmware/protocol version
-   optical characteristics useful to exposure calculations
-   shutter capability if future leaf-shutter lenses are introduced

The photographer can continue to work in familiar photographic values
while the exposure and AF engines use more precise physical information
internally.

## 5.5 Initial Native Lens Direction

Detailed optical specifications remain intentionally thin at this stage.

The first system should probably emphasize a small number of excellent,
fast primes rather than attempting an overly ambitious zoom.

Conceptually:

-   fast wide-angle prime in approximately the 55--60 mm region
-   fast normal prime around 100 mm
-   later fast portrait prime around 150 mm

The exact focal lengths and maximum apertures should emerge from optical
engineering rather than being forced to familiar 35mm-era product
numbers.

The normal lens should be a statement lens and a modern successor in
spirit to the exceptional normal lenses available for historical 6×7
systems.

## 5.6 Physical Lens Envelope

Large professional lenses are acceptable.

A 70--82 mm or larger front/filter diameter is normal
professional-camera territory and is not, by itself, a reason to reduce
maximum aperture.

The large 6×7 image circle already creates substantial optical
requirements. The system should use the available physical envelope to
deliver speed and image quality rather than chasing compactness for its
own sake.

## 5.7 Native Mount

The native electronic mount should be designed for:

-   large 6×7 image circle
-   optical freedom
-   high mechanical stiffness
-   electronic aperture
-   autofocus
-   lens identity/calibration
-   firmware/version negotiation
-   future capabilities
-   possible future leaf-shutter lenses
-   practical adaptation of selected legacy lenses where geometry
    permits

Exact throat diameter and flange distance should not be finalized until
the reflex mirror geometry and optical path have been modeled.

## 5.8 Lens Ecosystem Strategy

The company should control the initial lens designs and mount
specification closely enough to avoid dependency on a single contract
manufacturer.

Where practical, it should own or have unrestricted rights to:

-   optical prescriptions
-   mechanical designs
-   firmware
-   calibration methods
-   tooling
-   manufacturing documentation

Manufacturing can be outsourced to established optical manufacturers.

Third-party access to the electronic mount can come later, once an
installed base gives outside manufacturers a reason to participate.

The objective is not primarily lens-protocol licensing revenue. A
healthy lens ecosystem increases the value of the camera body.

------------------------------------------------------------------------

# 6. ABBE Product Experience and Positioning

This system should not ask photographers to tolerate old-camera
limitations merely to gain access to film.

Its promise is almost the opposite:

> **Keep the film. Remove the excuses.**

A digital photographer should be able to pick up the camera and
immediately understand the fundamental experience:

-   look through an EVF
-   select M/Av/Tv/P
-   focus with modern AF
-   meter TTL
-   see meaningful exposure information
-   adjust aperture and shutter with command wheels
-   press the shutter
-   see the frame count advance
-   optionally see a contact-sheet reference
-   retain complete metadata

Yet the final image is not a digital file with a film preset.

It is a real 6×7 negative or transparency created by light passing
through the taking lens directly onto photographic film.

The system should remove the technical failures that make a ten-frame
roll intimidating while preserving the deliberate nature of having only
ten frames.

If accurate autofocus, exposure assistance, modern ergonomics, and
reliable transport mean that eight of those ten frames are technically
successful rather than two or three, ten frames stops feeling like a
liability.

It becomes ten opportunities to make something worth keeping.

That is the luxury proposition:

> **The convenience and confidence of a modern professional camera, with
> the physical image and imperfect perfection of film chemistry.**

------------------------------------------------------------------------

Copyright © 2026 Heather Gulledge / Alpenlogic, LLC. All rights
reserved. Confidential and proprietary.

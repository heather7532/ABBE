# ABBE

© 2026 Heather Gulledge / Alpenlogic, LLC

**Confidential proprietary project — not open source.**

ABBE is a professional medium-format 120-film camera platform. Film
captures the final photograph; calibrated CMOS viewing, an electronic
viewfinder, and computation provide framing, metering, focus assistance,
controls, diagnostics, and optional digital contact sheets.

The first body is **ABBE 645**, followed by the **ABBE 67** study. Future
6x6 and 6x9 bodies may reuse qualified electronics, software, controls,
power, and transport components with format-specific precision mechanics.

## Project documents

| Document | Purpose |
| --- | --- |
| [Shared architecture](ABBE_Shared_Architecture.md) | Authoritative cross-format requirements, assembly boundaries, shooting modes, interfaces, manufacturing, and verification. |
| [645 product specification](ABBE_645_Product_Spec.md) | First-body constraints, legacy-adapter strategy, and format-specific requirements. |
| [67 product specification](ABBE_67_Product_Spec.md) | Follow-on 6x7 study; not a launch-body specification. |
| [Component candidates](ABBE_Component_Candidates.md) | Manufacturer-sourced alternatives, integration risks, and qualification gates. |
| [Build and cost plan](build.md) | Identified parts/assemblies, provisional costing, prototype stages, and workshop tooling. |
| [Project context](AGENTS.md) | Established decisions and rules for contributors and engineering agents. |
| [Recovered v6 concept](ABBE_67_Concept_Protected_v6.md) | Historical requirements source; does not override newer mechanical decisions. |
| [645 concept rendering](B7E9B1F9-6F92-4160-AFF4-299A4962CED1.png) | Industrial-design reference, not a dimensional engineering drawing. |

## Engineering baseline

- Professional body targeted above USD $2,000 before lenses, with years
  of service and appropriately qualified parts—not hobby-grade production
  modules or unnecessary overbuilding.
- Full opaque reflex mirror and calibrated reduction optics for viewing;
  the mirror clears the film path for body focal-plane-shutter exposure.
- High-quality integrated OLED EVF, manual optical diopter adjustment,
  integrated rear display, and common physical controls across formats.
- Automatic manual-focus assistance is a study gated on accessible sensor
  focus data and film-plane calibration; normal use is not joystick-driven.
- Automatic forward-only 120 transport with actual linear-motion sensing,
  honest position uncertainty, and fault-safe MCU control.
- CNC-machined 6061-T6 primary chassis with integral structural grip and
  tripod load path is the low-volume baseline. Battery packs are removable
  and rechargeable inside the grip.
- Selected legacy-lens adapters support 645 testing before native lenses
  are ready; native optics and mount integrity retain priority.

## Status and contribution rules

This repository contains design studies and planning documents, not
released CAD, verified firmware, a qualified BOM, or safe-to-run CNC
programs. Candidate listings and planning estimates are not procurement
decisions. Read [AGENTS.md](AGENTS.md) before changing architecture.

Preserve requirements when refactoring. Record measurements separately
from hypotheses, keep format-specific constraints intact, and control
calibration and service implications of every precision-interface change.

## Repository and confidentiality

Designated remote: `https://github.com/heather7532/ABBE.git`.

Keep the remote private and verify its visibility before any upload.
The URL alone does not establish privacy. Publishing, pushing, vendor
uploads, or cloud-CAD synchronization of proprietary material require
explicit authorization; adding a remote does not authorize a push.

The current managed workspace blocks creation of `.git`. Once Git
metadata writes are permitted, initialize and configure locally with:

```bash
git init -b main
git remote add origin https://github.com/heather7532/ABBE.git
```

Do not run `remote add` if `origin` already exists; inspect it first.
These commands do not commit or push project files.

## License

See [LICENSE](LICENSE). All rights are reserved. No open-source or public
commercial-use grant is made; commercial licensing requires a separate
written agreement with the applicable rights holder.

Third-party parts, trademarks, software, and source documents remain
subject to their own rights and terms.

The repository notice is not a customer EULA, signed NDA, contributor
assignment, or patent protection. Copyright protects eligible expression,
not the underlying technical ideas or methods; see the
[U.S. Copyright Office overview](https://www.copyright.gov/what-is-copyright/).
Have counsel review ownership and the applicable agreements before
external licensing or distribution.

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
- One opaque primary mirror, matte focusing screen and fixed reduction
  relay to one viewing CMOS; mirror clears the film path for exposure.
- High-quality integrated OLED EVF, manual optical diopter adjustment,
  integrated rear display, and common physical controls across formats.
- Automatic manual-focus assistance is a contrast/peaking study gated on
  screen-grain rejection and film-plane calibration; not joystick-driven.
- Automatic forward-only 120 transport with actual linear-motion sensing,
  honest position uncertainty, and fault-safe MCU control.
- CNC-machined 6061-T6 primary chassis with integral structural grip and
  tripod load path is the low-volume baseline. Battery packs are removable
  and rechargeable inside the grip.
- Selected legacy-lens adapters support 645 testing before native lenses
  are ready; native optics and mount integrity retain priority.

## Current build phase and budget

October 10, 2026 scope expansion: **complete battery-powered ABBE 645
functional prototype**, preceded by the B2/B3 risk-reduction bench.
One real-time MCU and one screen-reading sensor remain the architecture;
no application processor, DDR, separate AF sensor/sub-mirror or FPGA.

The full prototype budget now includes CNC enclosure/integral grip,
automatic 120 transport, rear screen/controls, protected removable battery,
USB-C charging, wireless, adapter and a full-645 shutter mechanism.

Provisional best guesses from [build.md](build.md):

| Outlay | USD, before tax |
| --- | ---: |
| Complete prototype parts/accessories | $2,877 |
| Complete prototype cash, with reserve/trials/testing/shipping | $4,206 |
| Reusable workshop equipment | $8,619 |
| Workshop initialization and first-year Fusion | $9,699 |
| Complete prototype plus new workshop, owner implementation | $13,905 |
| Optional targeted paid engineering, 80 review/support hours | $10,000 |

B2/B3 alone remains $1,010 parts / $1,222 cash; **do not add that entire
subtotal to the standalone full-camera ledger**. Camera figures are
unverified estimates, not a qualified BOM. The shutter budget assumes a
serviced 645 donor investigation, not a newly quoted commercial-rated
module or validated professional lifetime. Owner implementation is
excluded labor cash, not zero effort; turnkey outsourced engineering
is not included in the optional review package.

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

Local Git is initialized on `main`, with the above `origin` verified
October 10, 2026. Check current status rather than rerunning initialization
or adding an existing remote. Remote visibility is not yet verified.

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

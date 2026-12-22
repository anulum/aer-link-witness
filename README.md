<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
AER-LINK-WITNESS — repository foundation
-->

<p align="center">
  <img src="docs/assets/aer-link-witness_header.png" width="1280" alt="AER Link Witness: Address-event link throughput, loss, reordering and starvation">
</p>

# AER Link Witness

[![Repository correctness](https://github.com/anulum/aer-link-witness/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/aer-link-witness/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/aer-link-witness)](https://api.reuse.software/info/github.com/anulum/aer-link-witness)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17571/badge)](https://www.bestpractices.dev/projects/17571)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981494.svg)](https://doi.org/10.5281/zenodo.24981494)

AER Link Witness is being built to observe address-event links and routers under complete prior traffic schedules, locating loss, duplicate delivery, reorder, service delay and lack of progress. This checkout contains repository validation tooling and documentation. Full foundation qualification is in progress. There is no installed link-analysis package, traffic generator, public link-analysis command or qualified link report.

AER Link Witness is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

## Boundary

This project owns the intended instrument generator and monitor, traffic schedules, independent sequence and pending-work analysis, and report. SC-NeuroCore owns the implementations under test. Loop Timing Witness supplies the actual capture, timebase, instrument acceptance and target adapters. Evidence Manifest Toolkit supplies shared evidence operations.

Original spike opportunities, accepted packets, expected fanout deliveries and legitimate receipts are different populations. Software models, instrument simulation and measured fabric are different evidence scopes. A finite sweep cannot establish universal capacity, starvation freedom or a probabilistic zero-loss guarantee.

## Current tooling

Seven repository controls inspect metadata, source attribution, workflows, dependency alignment, native documentation, inventory and preflight orchestration. Native-tool bootstrap checks selected development executable and licence bytes. Domain capabilities, claims and qualified formats remain empty at architecture-only maturity.

Use the exact environment in [Contributing](CONTRIBUTING.md). Named commands are make metadata, make source-provenance, make workflows, make dependencies, make docs, make inventory and make licence. Full CI/preflight belongs in CI or an explicitly admitted pre-push environment. See [Validation](VALIDATION.md) for the scope.

## Intended evidence

A report will retain the actual source, routing and adapter configuration, all prior pattern/load/repeat/flow cells, exact event and payload identities, complete capture and drain coverage, clock interpretation and located outcomes. Missing observations and unqualified instrument inputs remain visible. The planned report format is neither registered nor qualified here.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff). No released package, traffic acquisition, independent instrument qualification, measured fabric result or hosted service is claimed.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.

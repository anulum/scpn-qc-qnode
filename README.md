<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_qnode_header.png" width="1280" alt="SCPN QC QNode — batched parameters enter a quantum node and return an expectation and Jacobian">
</p>

# SCPN QC QNode

[![Repository correctness](https://github.com/anulum/scpn-qc-qnode/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-qnode/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981631.svg)](https://doi.org/10.5281/zenodo.24981631)

SCPN QC QNode is being built as the differentiable quantum nodes of the SCPN quantum computing repositories: parameterised quantum nodes, their measurement and batching semantics, and their bindings to supported machine-learning frameworks. It covers:

- quantum nodes with declared measurements and output shapes;
- batching semantics, valid and invalid;
- the gradient policy that keeps hardware runs safe;
- framework bindings, each an optional extra with a documented absence path.

SCPN QC QNode is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no evaluate or bind command, no registered record format, and no quantum node, framework binding or gradient policy.

**What does not exist yet:**

- a quantum node or its CI;
- a framework binding;
- a gradient policy record;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Quantum node | A parameterised circuit with its measurements and output shapes |
| Measurement specification | What a node measures and returns |
| Batch specification | How parameters are batched, and which shapes are refused |
| Gradient policy | Which gradient methods a node may use on hardware |
| Framework binding | One optional framework extra and its absence behaviour |

**Static imports:** only SCPN QC AD, SCPN QC Sim and SCPN QC Compiler. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing quantum-node outputs and Jacobians at a pinned release, by digest, for parity checks |

**Downstream:** SCPN QC Learn imports it; machine-learning users on existing frameworks use its bindings.

**Explicit non-claims and operating boundaries:**

- Each framework is an optional extra; removing it gives the documented absence behaviour, not an import error deep in a run.
- An invalid batch shape is refused.
- On hardware, only gradient methods allowed by the policy are used.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every quantum node will be checked through the actual framework entry points for two valid batch shapes and one invalid shape, and the absence path of every framework extra will be tested with the extra removed.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981631](https://doi.org/10.5281/zenodo.24981631), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a quantum node, a framework binding or a gradient policy.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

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

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.

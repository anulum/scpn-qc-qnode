<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository foundation
-->

# Decision: keep quantum nodes and framework bindings in SCPN QC QNode

## Context

Framework bridges are the largest and fastest-changing code in the workbench. Kept with simulation, they make every simulation user install every framework. A separate package with optional bindings keeps the core light and the bridges testable.

## Decision

**What SCPN QC QNode owns:**

- quantum node;
- measurement specification;
- batch specification;
- gradient policy;
- framework binding.

**What it imports:** only SCPN QC AD, SCPN QC Sim and SCPN QC Compiler.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| automatic differentiation | SCPN QC AD |
| simulation | SCPN QC Sim |
| compilation | SCPN QC Compiler |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every framework binding is an optional extra.
- Gradient methods on hardware follow an explicit policy.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

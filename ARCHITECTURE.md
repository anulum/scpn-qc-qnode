<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC QNode is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Declare.** A node declares its circuit, measurements and output shapes.
2. **Batch.** Parameters are batched under the node's batch specification; an invalid shape is refused.
3. **Evaluate.** The node returns expectations and, where allowed, Jacobians.
4. **Bind.** A framework extra exposes the node to that framework, or reports its absence.

## Ownership

**This project owns** the planned SCPN QC QNode records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| automatic differentiation | SCPN QC AD |
| simulation | SCPN QC Sim |
| compilation | SCPN QC Compiler |

## Interpretation

- **Shapes are contracts.** A node's output shape is declared and tested.
- **Absence is documented.** A missing framework gives a stated result, never a hidden failure.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.

<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- parameters and batches;
- framework objects;
- gradient requests.

They grant no authority to:

- accept an invalid batch shape;
- use a gradient method outside the hardware policy;
- require a framework that is not installed.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| A batch shape silently broadcast to a wrong result | Batch specifications list valid and invalid shapes; invalid ones are refused |
| A gradient method that multiplies hardware cost unseen | The gradient policy states allowed methods and their cost |
| A missing framework failing deep in a run | The absence path is tested with the extra removed |

## Residuals named, not removed

- **Framework changes.** A binding holds for the framework versions it was tested with.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.

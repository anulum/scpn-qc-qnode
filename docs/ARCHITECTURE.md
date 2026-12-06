<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Quantum node | A parameterised circuit with its measurements and output shapes | Declared shapes and measurement |
| Measurement specification | What a node measures and returns | Observable and return type |
| Batch specification | How parameters are batched, and which shapes are refused | Valid and invalid batch shapes |
| Gradient policy | Which gradient methods a node may use on hardware | Allowed methods and their cost |
| Framework binding | One optional framework extra and its absence behaviour | Behaviour with the extra removed |

## Isolation

- **Optional frameworks.** No framework is a required dependency.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_qnode.quantum_node.v1`
- `scpn_qc_qnode.measurement_spec.v1`
- `scpn_qc_qnode.batch_spec.v1`
- `scpn_qc_qnode.gradient_policy.v1`
- `scpn_qc_qnode.framework_binding.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.

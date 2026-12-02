<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-QNODE — repository construction preview
-->
# Architecture

Differentiable parameterized quantum nodes, measurement and batching semantics, and integration with supported ML frameworks.

Source layout: `src/scpn_qc_qnode`. Planned direct package dependencies: SCPN-QC-AD, SCPN-QC-SIM, SCPN-QC-COMPILER.

Expose the selected differentiable node to a clean installed consumer with declared shape, dtype, wire order and interface convention.

See [boundary decision](docs/adr/0001-repository-boundary.md).

# Routing compatibility work

The `spec2si-extensions` branch starts from upstream
`3f5aa0d9483a63719ec7bc206d3be3cd8b003c27`. This first entry records
triage only. No routing algorithm or technology rule has been changed.
The initial probes ran with OpenROAD
`dcf36133a369abc8f3c5e5738cd4d82e4903c0e0`, the executable in LibreLane
3.0.19. Rerun minimized public cases on the branch build before patching.

## What a zero violation count can miss

The routing experiments encountered the following warnings. The corresponding
unsupported branches are still present in the integration baseline's
[technology reader](../openroad/drt/src/io/io.cpp).

| Diagnostic | Rule requiring independent coverage |
|---|---|
| DRT-0139 | Minimum enclosed area qualified by width |
| DRT-0142 | Notch length spacing |
| DRT-0349 | LEF58 enclosure without a cut class |
| DRT-0625 | LEF58 wrong-direction minimum width |

Check [generated default vias](../openroad/drt/src/io/io_parser_helper.cpp)
separately when DRT-0160 occurs. Compare actual cut and metal geometry with
the intended rules. A generated via is neither a missing rule nor evidence
that the new geometry is legal.

### First implementation targets

1. Separate parser loss in OpenDB from rule selection and geometry checking
   in detailed routing. Record each supported construct and any ignored
   qualifiers. Preserve the original diagnostics until checks exist.
2. For each rule, construct an independent synthetic LEF/DEF case just below,
   at and above the threshold. Include a non-applicable orientation or class
   and verify clean and failing controls with an independent geometry oracle.
3. Exercise pin access, routing and post-route checking separately. A path
   through empty space cannot establish standard-cell access, color legality
   or dense placement support.
4. Keep licensed kits and proprietary designs outside this repository.
   Upstreamable changes should be small and include public Bazel tests.

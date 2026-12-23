# Routing compatibility work

## Width-qualified holes and classless enclosures

This branch now imports two previously skipped cases. The changes apply to
all processes. No platform-specific data or via preferences are built in.

* **DRT-0139**. Preserve 64-bit `MINENCLOSEDAREA` and its optional `WIDTH`.
  For each undersized hole, use the short dimension of maximal metal
  rectangles sharing a positive-length boundary segment with that hole.
  At least one such width must strictly exceed the qualifier. Width equality
  and area equality are legal. A distant wide branch is irrelevant.
* **DRT-0349**. Import ordinary two-overhang `ENCLOSURE` on cut layers
  without cut classes. OpenDB also uses the LEF58 representation for legacy
  LEF. Index unclassified cuts separately from class zero. Reuse the
  existing above/below, width bucket and rotated overhang checks. Missing
  containing plates fail unconditional enclosure checks. Keep the diagnostic
  for mixed class precedence and unsupported classless combinations.

See the [LEF 5.8 reference on enclosure](https://coriolis.lip6.fr/doc/lefdef/lefdefref/lefdefref.pdf#page=24)
and [minimum enclosed area](https://coriolis.lip6.fr/doc/lefdef/lefdefref/lefdefref.pdf#page=63).
These are local geometry checks. Fixed-only geometry, access via selection,
and full-chip verification still need separate coverage.

Run `bazelisk test -c fastbuild --test_output=errors //openroad/drt/test:gc_unittest`.
The suite passed 239 cases on Linux, including 15 new cases in
[the parser](../openroad/drt/test/parserTest.cpp) and
[geometry checker](../openroad/drt/test/gcTest.cpp). The external pilot
used an older binary. An integrated route with a rebuilt executable and a
comparison against independent polygon checks remain necessary.

DRT-0142 remains open. The legacy spacing import preserves the presence
of NOTCHLENGTH but loses its threshold. Restore the database value and
round-trip tests before checking notch geometry. DRT-0625 needs separate
wrong-direction minimum-width handling in routing and checking. Neither
warning is suppressed here.

## Initial investigation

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

## Incremental routing and ECO route protection

A routed net can be locked for a detailed routing pass with
`$net setWireType FIXED` before calling `detailed_route`. The detailed
router checks the current net flag as well as the wire's original path
encoding. A fixed path in a DEF remains protected even when the net flag
is reset. Remove obsolete wires for edited nets before rerouting. Save
the database first and limit the operation to a disposable copy.

The regression `Fixture.RefreshEcoWireLocks` in
[parserTest.cpp](../openroad/drt/test/parserTest.cpp) checks the initial
import, dynamic locking and unlocking, explicit fixed paths and removal
of a wire. It runs in `//openroad/drt/test:gc_unittest`.

Use incremental legalization and global routing around a local edit.
The detailed routing pass still needs valid access points, guides and
available tracks. Verify preserved geometry, connectivity, DRC and timing
before accepting a checkpoint. If a fixed neighbor blocks the edit, report
the failure and choose a larger repair region explicitly.

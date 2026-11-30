# xPhotonic-Transformers-ML

Public-consumption subset of Sterling Aegis Equity Holdings Limited (SAEHL) research on transformer neural quantum
states for photonic lattices.

**Status: private staging copy. Nothing here is approved for public release yet.** The repository holds only
material written for readers outside the research project; the research code, tests, evidence and internal records
stay in a separate private repository.

## What the research is

The work asks whether a transformer wavefunction designed for electrons can represent photons. Photons are bosons:
many can occupy one optical mode. The original architecture ends in a determinant, which gives zero amplitude to any
state with two or more photons in one mode, so it cannot describe photonic physics unchanged. The project replaces
the determinant with an output head that reads photon occupations directly and tests the result against exact
solutions of small systems on synthetic data: a six-cavity Bose–Hubbard chain and a four-cavity
Jaynes–Cummings–Hubbard chain.

Of six hypotheses, three were supported as stated and three were not; one verdict first published as supported was
corrected to not supported. All results are on synthetic data, small systems and CPU only, and are not validated on
experimental data.

## Contents

| Path | What it is | Status |
| --- | --- | --- |
| [`publications/2026-11-30-code-review-public-report.md`](publications/2026-11-30-code-review-public-report.md) | Code review public report: purpose, design decisions, review method, findings by category, verification and limitations | Draft 0.1, not approved |
| [`publications/2026-10-25-photonic-band-energy.md`](publications/2026-10-25-photonic-band-energy.md) | Technical note: where each part of the photonic band energy ε(k) = +2\|J\| cos k comes from, traced to mathematics, physical law or modelling assumption | Version 1.0 |
| [`publications/README.md`](publications/README.md) | Index of publications | — |
| [`PROVENANCE.md`](PROVENANCE.md) | Where each file came from, its checksum, and the rule that decides what may be copied here | — |
| [`LICENSE`](LICENSE), [`NOTICE`](NOTICE) | Terms of use and attribution | — |

## Before anything here is released

1. Verify the cited literature and the licences of third-party software named in the report.
2. Confirm export-control status (stated by the author; not independently verified).
3. Have the release reviewed for disclosure risk by someone independent of the author.
4. Record the owner's approval, then change this repository's visibility.

## Licence

Proprietary. Copyright Sterling Aegis Equity Holdings Limited (SAEHL); all rights reserved. See [`LICENSE`](LICENSE).

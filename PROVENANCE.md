# Provenance

Every file in this repository is either copied from the private research repository or written for this repository.
Nothing else may be added.

## Rule for what may be copied here

Only material in the **Public** class of the research repository's data classification: publications written for
readers outside the project, after their content (not only their classification) has been reviewed. Source code,
tests, tools, experiment evidence, run logs, journals, internal reports and review records are Confidential and are
never copied here, even though this repository is private.

## Files

Source commit for copied files: `74b280087b74ed39120fe944210a71a0af055ae1` (research repository, 2026-11-30).

| File in this repository | Origin | SHA-256 |
|---|---|---|
| `publications/2026-11-30-code-review-public-report.md` | Copied unchanged from `docs/publications/2026-11-30-code-review-public-report.md` | `909da8bc8373a36f83dd8174db2fb2754c2546021972cf6782bf9d473b579174` |
| `LICENSE` | First six lines of the research repository's `LICENSE` (the licence terms); its internal adoption note is omitted | `18ed43a2836a945660b3f0e17dbfdb5ef3b77860f5997e5225e82fb77267e2f5` |
| `NOTICE` | Written for this repository, adapted from the research repository's `NOTICE` | `5164c2916cc2c640ba3ff1a36494a144337aecea3c21002d42b9bc9b2f47c10e` |
| `README.md` | Written for this repository | `718954279c36b6a1e4de0c87a7c710138f8ae20a4a256f68207ed17d7917ea9b` |
| `publications/README.md` | Written for this repository | `83f04590b60fc6695c29595c0cf9ba40d80bb2341b3188daf5a0cab33e1389d4` |
| `PROVENANCE.md` | This file | — |

Check a copied file against its origin: `sha256sum publications/*.md` and compare with the table, and with the same
file in the research repository at the source commit.

## Withheld

| Item | Why | What releases it |
|---|---|---|
| 2026-10-25 band-energy technical note | Its repository copy ends with an unrelated sentence (review finding REV-19) | Correct the canonical note, refresh the copy in the research repository, then copy it here |

## Updating

Change the source in the research repository first (its publications procedure), then copy the file here unchanged,
update the table with the new source commit and checksum, and record the copy in the research repository's
`release/public-subset/MANIFEST.md`.

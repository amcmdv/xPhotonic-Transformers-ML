# Provenance

Every file in this repository is either copied from the private research repository or written for this repository.
Nothing else may be added.

## Rule for what may be copied here

Only material in the **Public** class of the research repository's data classification: publications written for
readers outside the project, after their content (not only their classification) has been reviewed. Source code,
tests, tools, experiment evidence, run logs, journals, internal reports and review records are Confidential and are
never copied here, even though this repository is private.

## Files

Source commits for copied files (research repository): `74b280087b74ed39120fe944210a71a0af055ae1` for the code review report and the licence terms; `65f246f3b1db9680f4c38a5d9149ea905a663d16` for the band-energy note (both 2026-11-30).

| File in this repository | Origin | SHA-256 |
|---|---|---|
| `publications/2026-11-30-code-review-public-report.md` | Copied unchanged from `docs/publications/2026-11-30-code-review-public-report.md` | `909da8bc8373a36f83dd8174db2fb2754c2546021972cf6782bf9d473b579174` |
| `publications/2026-10-25-photonic-band-energy.md` | Copied unchanged from `docs/publications/2026-10-25-photonic-band-energy.md` after a stray closing line was removed at the author's direction (noted at the file's foot) | `4ff2009bb57c7cdb464bec951a5b66c37e472158f19a845627a7256145db2714` |
| `LICENSE` | First six lines of the research repository's `LICENSE` (the licence terms); its internal adoption note is omitted | `18ed43a2836a945660b3f0e17dbfdb5ef3b77860f5997e5225e82fb77267e2f5` |
| `NOTICE` | Written for this repository, adapted from the research repository's `NOTICE` | `5164c2916cc2c640ba3ff1a36494a144337aecea3c21002d42b9bc9b2f47c10e` |
| `README.md` | Written for this repository | `1d9bc3f79b5959d620ec13afcf767ff152ce8ce645fbeab71db5440c9bf43ed4` |
| `publications/README.md` | Written for this repository | `2246166c2e69203a092593429c42d62eefc0a3181bab1adb164d2d9877816e2b` |
| `PROVENANCE.md` | This file | — |

Check a copied file against its origin: `sha256sum publications/*.md` and compare with the table, and with the same
file in the research repository at the source commit.

## Withheld

Nothing at present. The band-energy note was withheld on 2026-11-30 until its stray closing line was removed; it was
added the same day.

## Updating

Change the source in the research repository first (its publications procedure), then copy the file here unchanged,
update the table with the new source commit and checksum, and record the copy in the research repository's
`release/public-subset/MANIFEST.md`.

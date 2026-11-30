# Decomposing the Photonic Band Energy ε(k) = +2|J| cos k

25 October 2026

Version 1.0 · Research Anthony Maregesi Chamba Muganda · Technical note

## Summary

The expression gives the energy of a single photon moving along a ring of coupled optical cavities when the coupling between neighbouring cavities has the reversed ("wrong") sign.

```latex
\varepsilon(k) = +2\,|J|\cos k
```

- **What it says:** a photon spread across the ring with quasi-momentum k has energy ε(k), measured from the bare cavity energy. The band is 4|J| wide, and its lowest point sits at k = π.
- **Where each part comes from:** the 2 and the cosine both come from one fact, that each cavity has two neighbours (one forward hop, one backward hop), combined through Euler's formula. The plus sign records that the coupling J is negative.
- **Where the derivation stops:** traced level by level, every component ends in one of four kinds of root: a mathematical definition, a postulate of quantum mechanics, a fundamental constant or law, or a modelling assumption.
- **Why it matters:** only the modelling assumptions are choices. If the expression fails to describe a real device, those assumptions are where the fault lies, so they are where validation should be aimed.

This note was prepared as part of work adapting transformer neural-network wavefunctions to lattices of light. The derivations are standard textbook results, set out here in full so that every step can be checked.

## Notation and scope

Three conventions are easy to misread, and one rule decides where the decomposition ends.

- **Lowercase k, not capital K.** Here k is a quasi-momentum. Capital K usually means something else in this field: the Luttinger parameter, a Kerr constant, or kelvin.
- **J is a coupling energy, not joules.** It is the hopping amplitude between neighbouring cavities. The unit symbol J also stands for joules, a common source of confusion.
- **Single-photon band only.** The expression is the energy of one photon, or of photons that do not interact. With a photon–photon (Kerr) interaction present, it is the starting band, not the full many-photon spectrum.
- **Sign convention.** The hopping term is conventionally written −J(…) with J > 0. A ratio such as J/U should be read as |J|/U, with the sign of J stated separately.

**Stop rule.** Any derivation can regress indefinitely, into set theory and the foundations of physics. This note stops at the first item in one of four categories:

| Code | Root category | Example |
| --- | --- | --- |
| M | Mathematical definition | Euler's formula, π |
| P | Postulate of quantum mechanics | Canonical commutation relation |
| C | Fundamental constant or law | ħ, Maxwell's equations |
| A | Modelling assumption: a choice, not a derivation | Nearest-neighbour coupling only |

## Symbols

Nine symbols appear in the expression; twelve more are hidden inside it and surface during the derivation.

**Symbols in the expression**

| Symbol | Name | Meaning here | Units | Other common meanings or notations |
| --- | --- | --- | --- | --- |
| ε(k) | Dispersion relation (band energy) | Energy of one photon in the delocalised mode with quasi-momentum k, measured from the bare cavity energy ħω\_c | Energy | Also written E(k), or ħω(k) as a frequency; ε also denotes permittivity or a small quantity |
| = | Equality | ε(k) takes this value for every allowed k | — | — |
| + | Sign | Records that J < 0 has been substituted (reversed coupling) | — | — |
| 2 | Factor of two | Two nearest neighbours in one dimension: one forward hop and one backward hop | Dimensionless | Equals the coordination number z = 2d of a hypercubic lattice in d dimensions |
| J | Hopping (tunnelling) amplitude | Energy of coherent photon transfer between neighbouring cavities; its sign sets the phase gained per hop | Energy | Also t or κ for hopping; J also means spin exchange coupling, joules, current density or angular momentum |
| \|·\| | Absolute value | \|x\| = x if x ≥ 0, −x if x < 0 | — | Norm or modulus |
| \|J\| | Hopping magnitude | Sets the bandwidth, 4\|J\| | Energy | — |
| cos | Cosine | cos k = (e^{ik} + e^{−ik})/2 | Dimensionless | — |
| k | Quasi-momentum (crystal momentum) | Phase advance of the photon amplitude per cavity; allowed values 2πm/L | Dimensionless (in units of 1/a); physical momentum is ħk/a | The optical wavenumber 2π/λ, which is a different and far larger quantity |

**Symbols hidden inside the expression**

| Symbol | Meaning | Role in the derivation |
| --- | --- | --- |
| H, H\_hop | Hamiltonian (energy operator); its hopping part | ε(k) is an eigenvalue of H\_hop |
| aⱼ, aⱼ† | Annihilate / create a photon in cavity j | Build the hopping term |
| j | Cavity index, 0 … L−1 | Labels the cavities |
| L | Number of cavities on the ring | Fixes the allowed k |
| m | Integer labelling the allowed momenta | k = 2πm/L |
| a | Lattice spacing (cavity separation) | Set to 1, which makes k dimensionless |
| ħ | Reduced Planck constant | Converts rates and frequencies into energies |
| ω\_c | Bare cavity frequency | Removed by working in the rotating frame |
| n\_k | Number of photons in mode k | Counts occupation of each band state |
| i | Imaginary unit, i² = −1 | Enters through Euler's formula |
| e | Euler's number | Base of the exponential in e^{ik} |
| π | Pi | Sets the allowed momenta and the band minimum at k = π |

## Decomposition to roots

The expression unwinds in three derived levels before every branch reaches one of eight roots (R1–R8). Read each row as "this item comes from that one, by this relation".

The starting point is the hopping Hamiltonian on a ring of L identical cavities:

```latex
H_{\mathrm{hop}} = -J \sum_{j=0}^{L-1} \left( a_j^{\dagger} a_{j+1} + a_{j+1}^{\dagger} a_j \right)
```

| Level | Item | Comes from | Relation | Type |
| --- | --- | --- | --- | --- |
| 0 | ε(k) = +2\|J\| cos k | Levels 1a and 1b | Substitute J = −\|J\| into −2J cos k | Derived |
| 1a | ε(k) = −2J cos k | H\_hop acting on the Bloch state \|k⟩ | H\_hop\|k⟩ = ε(k)\|k⟩ | Derived |
| 1b | J = −\|J\| | Definition of absolute value, for J < 0 | — | Derived (M) |
| 2a | H\_hop as written above | Tight-binding model of coupled cavities | One mode per cavity, nearest-neighbour coupling only | Derived from R8 |
| 2b | \|k⟩ = L^{−½} Σⱼ e^{ikj} aⱼ†\|0⟩ | Translation symmetry of the ring (Bloch's theorem) | The Fourier transform diagonalises H\_hop | Derived |
| 2c | Σⱼ aⱼ†aⱼ₊₁ → Σ\_k e^{ik} n\_k | Level 2b substituted into 2a | The forward hop contributes e^{ik}, the backward hop e^{−ik} | Derived |
| 3a | e^{ik} + e^{−ik} = 2 cos k | Euler's formula | Source of both the 2 and the cosine | Derived from R1 |
| 3b | k = 2πm/L | Periodic boundary, aⱼ₊L = aⱼ | Requires e^{ikL} = 1 | Derived from R2, R3 |
| 3c | The value of J | Overlap of neighbouring cavity mode fields (coupled-mode theory) | J = ħ × coupling rate; the sign follows from the symmetry of the coupled modes | Derived from R6, R7 |
| 3d | aⱼ, aⱼ† | Quantisation of each cavity mode as a harmonic oscillator | \[aⱼ, aₗ†\] = δⱼₗ | Derived from R4 |
| 3e | Zero of energy at ħω\_c | Rotating frame | Subtract ħω\_c Σ nⱼ, a constant at fixed photon number | Derived from R5 |
| R1 | e^{iθ} = cos θ + i sin θ, with i² = −1 | Definitions of the exponential series and of i | — | **Root (M)** |
| R2 | π | Ratio of a circle's circumference to its diameter | — | **Root (M)** |
| R3 | The integers j, L, m | Counting | — | **Root (M)** |
| R4 | Canonical commutation relation \[a, a†\] = 1 | Quantisation of the electromagnetic field | — | **Root (P)** |
| R5 | The Hamiltonian generates time evolution (Schrödinger equation) | Postulate of quantum mechanics | — | **Root (P)** |
| R6 | ħ | Fixed exactly by the SI definition of the Planck constant (2019) | — | **Root (C)** |
| R7 | Maxwell's equations | Determine the cavity modes, and therefore the magnitude of J | — | **Root (C)** |
| R8 | One-dimensional ring; nearest-neighbour coupling only; uniform J; one mode per cavity; rotating-wave approximation; J < 0 | Chosen to define the model | — | **Root (A)**: not derivable, only justifiable |

## Worked check: a four-cavity ring

On a ring of L = 4 cavities with |J| = 0.3, the band has four levels and its minimum is −0.6 at k = π.

| m | k = 2πm/L | cos k | ε(k) = +2(0.3) cos k |
| --- | --- | --- | --- |
| 0 | 0 | 1 | +0.6 |
| 1 | π/2 | 0 | 0 |
| 2 | π | −1 | **−0.6 (minimum)** |
| 3 | 3π/2 | 0 | 0 |

With the conventional sign (J > 0) the same four energies appear, with the roles of k = 0 and k = π swapped. That is why, on a ring with an even number of cavities, the reversed sign is physically equivalent to the ordinary one: multiplying alternate cavities' amplitudes by −1 maps one onto the other.

On a three-cavity ring the allowed momenta are 0 and ±2π/3. The value k = π is not among them, so the minimum becomes a degenerate pair. No such relabelling exists, and the reversed sign is genuinely different physics, a situation known as frustration.

## What the roots tell us

Only root R8 is a choice; every other root is either mathematics or accepted physics. If the expression fails to describe a real device, the fault therefore lies in R8, and each of its assumptions names a concrete test.

| Assumption in R8 | How it can fail in a real device | What would show it |
| --- | --- | --- |
| Nearest-neighbour coupling only | Fields of cavities two apart still overlap | Extra cos 2k term in the measured band |
| Uniform J | Fabrication spread in cavity spacing | Band levels shifted or split away from 2πm/L |
| One mode per cavity | A second cavity mode lies close in frequency | Additional bands appear near the first |
| Rotating-wave approximation | Coupling comparable to the cavity frequency | Photon number no longer conserved |
| One-dimensional ring with periodic boundary | An open chain, or a break in the ring | Standing-wave levels instead of 2πm/L |

The general lesson is epistemic as much as physical. Tracing an expression to its roots separates what is known from what is assumed, and points validation effort at the assumptions.

---

*Repository copy of the Claude Docs note "Decomposing the Photonic Band Energy", taken on 2026-11-19 at revision 130. The Claude Docs version is canonical; this copy is a snapshot and is not updated automatically.*

*Corrected on 2026-11-30 at the author's direction: an unrelated closing line present at revision 130 was removed from this copy. The same line is to be removed from the canonical note.*

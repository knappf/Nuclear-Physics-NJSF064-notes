# NJSF064 — Nuclear Physics: lecture notes

LaTeX lecture notes for the course NJSF064 *Nuclear Physics* (Charles University, Faculty of Mathematics and Physics), by František Knapp.

## Contents

| Folder | Topic |
|---|---|
| `block1 - Deuteron and NN interactions/` | Isospin; the deuteron (square-well model, spin, magnetic dipole and electric quadrupole moments, tensor force); low-energy NN scattering (scattering length, effective range, partial waves); operator structure of the NN interaction and the Argonne potentials. |
| `block4 - Low energy excitations and nuclear models/` | Shell model (mean field, Woods–Saxon potential, spin–orbit splitting, magic numbers, Hartree–Fock, two-particle configurations and the sd shell); electromagnetic transitions (B(Xλ), selection rules, Weisskopf estimates); collective states: surface vibrations and rotations of deformed nuclei. |

Each folder holds the main `.tex` file (`NJSF064_block*.tex`) and the PNG figures it includes.

## Building

The notes use only standard packages (amsmath, braket, tikz, hyperref, …) and compile with `pdflatex`:

```
pdflatex NJSF064_block1.tex
```

Run it twice to resolve cross-references. The repository is synchronised with an Overleaf project.

# A Taylor Swimming Sheet under a Finite Brinkman Layer

Mathematica notebooks and supporting files for the analysis of a Taylor swimming sheet beneath a porous Brinkman layer of finite thickness.

The repository accompanies the paper:

**T. Iqbal, C. Penington, C. Thomas and L. Koens**,  
“A Taylor swimming sheet under a finite Brinkman layer,”  
*Physical Review Fluids* **10**, 074102 (2025).

[https://doi.org/10.1103/s7jz-7k79](https://doi.org/10.1103/s7jz-7k79)

## Contents

| File | Description |
|---|---|
| \`NBN First Order Solution.nb\` | Mathematica notebook containing the first-order solution calculations. |
| \`NBN Second Order Solution.nb\` | Mathematica notebook containing the second-order calculations; it includes a symbolic verification section. |
| \`slip.nb\` | Mathematica notebook containing a slip-related calculation. |
| \`mean_beta.odg\` | Supporting OpenDocument drawing file. |
| \`means_base.odg\` | Supporting OpenDocument drawing file. |
| \`means_viscosity.odg\` | Supporting OpenDocument drawing file. |
| \`LICENSE\` | GNU General Public License, version 3. |

## Requirements

The calculation files are native Wolfram Mathematica notebooks. They were saved using Mathematica 13.1 and 13.2.

To inspect or work with the calculations, use Wolfram Mathematica and open the \`.nb\` files directly.

## Working with the notebooks

1. Clone or download this repository.
2. Open \`NBN First Order Solution.nb\` in Mathematica to inspect the first-order calculation.
3. Open \`NBN Second Order Solution.nb\` for the second-order calculation and its verification section.
4. Open \`slip.nb\` for the separate slip-related calculation.

The notebooks are provided as interactive Mathematica documents; this repository does not currently provide a separate command-line runner.

## Citation

If you use these materials in your research, please cite the associated article:

\`\`\`bibtex
@article{Iqbal2025TaylorBrinkman,
  author  = {Iqbal, Tasawar and Penington, Catherine and Thomas, Christian and Koens, Lyndon},
  title   = {A Taylor swimming sheet under a finite Brinkman layer},
  journal = {Physical Review Fluids},
  volume  = {10},
  pages   = {074102},
  year    = {2025},
  doi     = {10.1103/s7jz-7k79}
}
\`\`\`

## Origin and license

This repository is a fork of [LKoens/Brinkman-Layer-Taylor-Sheet](https://github.com/LKoens/Brinkman-Layer-Taylor-Sheet). The original GNU General Public License, version 3, is retained in \`LICENSE\`.

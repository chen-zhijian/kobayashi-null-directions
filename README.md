# Null directions of the Kobayashi metric and tangents to entire curves

**Zhijian Chen** · Research draft · Version 1 · 12 December 2026

[Read the paper](papers/paper_v1.pdf) · [LaTeX source](papers/src/main.tex) · [Personal website](https://chen-zhijian.github.io/#kobayashi-null-directions)

On a smooth projective threefold a nonzero tangent vector can have zero infinitesimal Kobayashi metric while no entire curve through the point is tangent to it. Higher-dimensional examples give an explicit metric and a prescribed dimension for the space of velocities of entire curves.

This draft addresses Problem S48 in [*Some problems in complex variables*](https://github.com/chen-zhijian/scv-problem-list). The numbering follows the 10 December 2026 version. The arguments are offered for independent verification.

## Build the paper

Run the following command from the repository root with Python 3 and pdfLaTeX installed.

```sh
python verification/scripts/build.py
```

The script runs three LaTeX passes, checks the final log for unresolved references, and writes the compiled PDF to `build/main.pdf`. The [licensing notice](LICENSE-NOTICE.md) records the manuscript’s licensing status.

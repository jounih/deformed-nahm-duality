# Perturbative duality of deformed Nahm sums and the limits of low-order modularity tests

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24988035.svg)](https://doi.org/10.5281/zenodo.24988035)

**Author:** Jouni Helminen (`jouni@helminen.co`)  
**Preprint PDF (7 pages):** [`main.pdf`](main.pdf)  
**Zenodo Archive (v1.0.0):** [10.5281/zenodo.24988035](https://zenodo.org/records/24988035) (Concept DOI: `10.5281/zenodo.24988034`)

## Summary

We study the general rank-$r$ deformed and shifted Nahm $q$-hypergeometric series inspired by page 365 of Ramanujan's Third Notebook. Conjugating the exact $r$-variable $q$-difference Weyl system by an explicit Gaussian gauge operator and fixing integration constants via the two saddle endpoints ($y_i \to 0$ and $y_i \to 1$) proves Zagier's perturbative coefficient duality $S_1(\mathbf{y}; A, \mathbf{B}) + S_1(\mathbf{1}-\mathbf{y}; A^{-1}, A^{-1}\mathbf{B}) = -r/24 + \frac{1}{2}\mathbf{B}^\top A^{-1}\mathbf{B}$ and $S_k(\mathbf{1}-\mathbf{y}; A^{-1}, A^{-1}\mathbf{B}) = (-1)^k S_k(\mathbf{y}; A, \mathbf{B})$ uniformly across all ranks $r \ge 1$, all loop orders $k \ge 1$, and all regular complex saddles. We also certify the global rank-1 unshifted sign law of $S_2$ for all $A > 0$, exhibit a certified real shifted common zero $S_2 = S_3 = 0$, $S_4 \neq 0$ at $A \approx 0.13387174$, provide exact rational rank-2 low-order obstructions, and compute the exact complex-instanton collision $\operatorname{Im}\Delta S_\pm(a) = \pm\pi\log a$ for deformed Rogers-Ramanujan ($A = 2$).

## Reproducibility

To rebuild `main.pdf` from LaTeX source:

```bash
pdflatex main && pdflatex main
```

## AI-Assistance Disclosure

AI-assisted symbolic checking, numerical verification, and drafting tools were used during preparation; all mathematical proofs, formalizations, citations, and numerical outputs were independently audited and verified by the author.

## License

The manuscript (`main.tex`, `main.pdf`) is distributed under **CC-BY-4.0** (matching the Zenodo archive). Code and formalization scripts, where included, are released under the [MIT License](LICENSE).

<p align="center">
  <img src="./assets/banner.svg" alt="Dependency Hell, Solved — Interactive SAT Solver Explainer" width="100%" />
</p>

<p align="center">
  <a href="https://aryangh-imp.github.io/dependency-hell-solved/">
    <img src="https://img.shields.io/badge/Live_Demo-GitHub_Pages-3B82F6?style=for-the-badge" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Stack-Vanilla_HTML%2FCSS%2FJS-121A26?style=for-the-badge&labelColor=1E2836" alt="Vanilla HTML CSS JS" />
  <img src="https://img.shields.io/badge/Topic-SAT_&_CDCL-10B981?style=for-the-badge&labelColor=1E2836" alt="SAT and CDCL" />
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-FBBF24?style=for-the-badge&labelColor=1E2836" alt="MIT License" />
  </a>
</p>

## Overview

Every `pip install`, `uv pip install`, or `conda install` hides a classical **NP-complete** logic puzzle under the hood. Yet modern package managers resolve hundreds of packages—or prove a conflict is impossible—in milliseconds.

**Dependency Hell, Solved** is a zero-prerequisite, interactive visual explainer that walks step-by-step from a real failing Python installation (`fastapi==0.95.0` vs. `pydantic-settings==2.1.0`) to Boolean Satisfiability (**SAT**), **CNF** encodings, **3-SAT** reductions, and modern **CDCL / PubGrub** conflict learning.

👉 **[Launch the Interactive Explainer](https://aryangh-imp.github.io/dependency-hell-solved/)**

---

## Interactive Labs & Curriculum (14 Slides)

Designed both as a self-paced web essay and a keyboard-driven presentation deck (`←` / `→` arrows or touch swipe):

| Section | Topic | Interactive Experience |
| :--- | :--- | :--- |
| **01–03** | **The Real Conflict & PyPI Index** | Simulate `uv pip install` conflicts, explore overlapping `pydantic` version ranges, inspect raw `requires_dist` JSON, and delete constraints to trigger runtime crashes. |
| **04–05** | **Combinatorial Explosion & CNF** | Drag project size ($10^N$ candidate worlds), solve a 3-clause Boolean switchboard, and assemble the full CNF formula $\Phi$ step-by-step with a live 16-assignment solver. |
| **06** | **Sequential / Ladder Encoding** | Compare $O(n^2)$ pairwise conflicts vs. $O(n)$ sequential flags, and try to "cheat" a 4-version ladder circuit to watch brake clauses fire live. |
| **07–08** | **P, NP, NP-Complete & 3-SAT** | Step through Cook's theorem and interactively disguise a 3-SAT formula as fake software packages (`pkg_x`, `Clause_*`, `My_App`) via Mancinelli et al.'s reduction. |
| **09–11** | **DPLL, CDCL & Resolution** | Replay DPLL vs. CDCL search-tree animations, step through zero-guess Unit Propagation on `FastAPI`, and derive learned conflict clauses `(¬A ∨ ¬D)` in the Resolution Sandbox. |
| **12–14** | **Memory Lifecycle & Beyond** | Toggle process exit to see how RAM (`Incompatibility Set`) differs from disk (`uv.lock`) and stateless PyPI registries, plus real-world SAT applications (CPU verification, Z3, AWS Zelkova). |

---

## Engineering Highlights

- **Zero Frameworks & Zero Build Step:** Pure vanilla HTML5, CSS3, and ES6+ JavaScript in a single self-contained `index.html` (with KaTeX for crisp mathematical typesetting).
- **Accessible & Responsive:** Keyboard navigation (`ArrowLeft` / `ArrowRight` / `PageUp` / `PageDown`), touch swipe support on mobile, and `inert` management on off-screen slides.
- **Mathematically Faithful Models:** Real PyPI metadata constraints, exact $3n - 4$ sequential counter circuits, and verified exhaustive/resolution solvers running live in the browser.

---

## Run Locally

No dependencies or package installation required:

```bash
git clone https://github.com/AryanGh-imp/dependency-hell-solved.git
cd dependency-hell-solved
```

Open `index.html` directly in your browser, or serve locally:

```bash
python3 -m http.server 8000
```

---

## References

- Davis, Putnam, Logemann & Loveland (1962) — *A Machine Program for Theorem-Proving* ([DOI](https://dl.acm.org/doi/10.1145/368273.368557))
- Cook (1971) — *The Complexity of Theorem-Proving Procedures* ([DOI](https://dl.acm.org/doi/10.1145/800157.805047))
- Marques-Silva & Sakallah (1996) — *GRASP: A New Search Algorithm for Satisfiability* ([DOI](https://doi.org/10.1109/ICCAD.1996.569607))
- Mancinelli, Boender & Di Cosmo (2006) — *Managing the Complexity of Large Free and Open Source Package-Based Software Distributions* ([DOI](https://doi.org/10.1109/ASE.2006.49))
- Weizenbaum (2018) — *PubGrub: Next-Generation Version Solving* ([Spec](https://github.com/dart-lang/pub/blob/master/doc/solver.md))

---

## License

This project is licensed under the [MIT License](./LICENSE) — Copyright (c) 2026 **Aryan Ghasemi**.

## Author

**Aryan Ghasemi**
- GitHub: [@AryanGh-imp](https://github.com/AryanGh-imp)
- LinkedIn: [Aryan Ghasemi](https://www.linkedin.com/in/aryan-ghasemi-7ab454351)
<p align="center">
  <img src="./assets/banner.svg" alt="Dependency Hell, Solved — Interactive SAT Solver Explainer" width="100%" />
</p>
 
<p align="center">
  <b>A zero-prerequisite, interactive tour of how package managers resolve version conflicts.</b>
</p>
 
<p align="center">
  <a href="https://aryangh-imp.github.io/dependency-hell-solved/"><img src="https://img.shields.io/badge/Live_Demo-Open-3B82F6?style=flat-square" alt="Live demo" /></a>
  <img src="https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-64748B?style=flat-square" alt="HTML, CSS and JavaScript" />
  <img src="https://img.shields.io/badge/Topic-SAT%20%26%20CDCL-10B981?style=flat-square" alt="SAT and CDCL" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-FBBF24?style=flat-square" alt="MIT License" /></a>
</p>
 
<p align="center">
  <a href="https://aryangh-imp.github.io/dependency-hell-solved/"><b>Launch the explainer</b></a> ·
  <a href="#curriculum">Curriculum</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#references">References</a>
</p>
 
<p align="center">
  <img src="./assets/demo.gif" alt="A failing install of fastapi and pydantic-settings, traced to incompatible pydantic ranges and proven unsatisfiable by unit propagation" width="800" />
</p>
 
## Overview
 
Every `pip install` or `conda install` hides an **NP-complete** logic puzzle. Yet modern package managers can often resolve hundreds of packages, or prove that no valid set of versions exists, in milliseconds.
 
This explainer starts with a real failing installation (`fastapi==0.95.0` vs. `pydantic-settings==2.1.0`) and builds up one step at a time:
 
> **Version conflict → SAT → CNF → 3-SAT → CDCL / PubGrub**
 
## Curriculum
 
14 slides, readable as a web essay or presented as a deck. Navigate with `←` `→`, `PageUp` `PageDown`, or swipe.
 
| Slides | Topic | What you do |
| :---: | :--- | :--- |
| 01–03 | The real conflict & PyPI | Break an install and inspect its constraints |
| 04–05 | Combinatorial explosion & CNF | Build the formula $\Phi$ and solve it live |
| 06 | Ladder encoding | Try to cheat a 4-version circuit |
| 07–08 | P, NP & 3-SAT | Disguise a formula as software packages |
| 09–11 | DPLL, CDCL & resolution | Replay search trees and derive learned clauses |
| 12–14 | Memory lifecycle & beyond | Compare RAM with `uv.lock`, explore real uses |
 
## Highlights
 
- **No framework, no build step.** Vanilla HTML, CSS and JavaScript in a single `index.html`, with KaTeX for math.
- **Accessible and responsive.** Keyboard and touch navigation, with off-screen slides marked `inert`.
- **Faithful models.** Real PyPI constraints, an exact $3n - 4$ clause sequential counter, and solvers running live in the browser.
 
## Run locally
 
No package installation required.
 
```bash
git clone https://github.com/AryanGh-imp/dependency-hell-solved.git
cd dependency-hell-solved
python3 -m http.server 8000
```
 
Then visit <http://localhost:8000>, or simply open `index.html` in your browser.
 
## References
 
- Davis, Logemann & Loveland (1962). [A Machine Program for Theorem-Proving](https://dl.acm.org/doi/10.1145/368273.368557)
- Cook (1971). [The Complexity of Theorem-Proving Procedures](https://dl.acm.org/doi/10.1145/800157.805047)
- Marques-Silva & Sakallah (1996). [GRASP: A New Search Algorithm for Satisfiability](https://doi.org/10.1109/ICCAD.1996.569607)
- Mancinelli et al. (2006). [Managing the Complexity of Large Free and Open Source Package-Based Software Distributions](https://doi.org/10.1109/ASE.2006.49)
- Weizenbaum (2018). [PubGrub: Next-Generation Version Solving](https://github.com/dart-lang/pub/blob/master/doc/solver.md)
 
## Author
 
**Aryan Ghasemi** · [GitHub](https://github.com/AryanGh-imp) · [LinkedIn](https://www.linkedin.com/in/aryan-ghasemi-7ab454351)
 
## License
 
[MIT](./LICENSE) © 2026 Aryan Ghasemi
 

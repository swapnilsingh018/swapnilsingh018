<p align="center">
  <a href="https://www.swapnilsingh.co.in/lab.html">
    <img src="./periastra-hero-banner.svg" alt="Swapnil Kumar Singh — Periastra Labs: Certified Physics AI & Multiphysics Engineering" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.swapnilsingh.co.in"><img src="https://img.shields.io/badge/Portfolio-swapnilsingh.co.in-d49b54?style=for-the-badge" alt="Website" /></a>
  <a href="https://www.swapnilsingh.co.in/workbench.html"><img src="https://img.shields.io/badge/Live%20Workbenches-57%20Verified%20Solvers-181513?style=for-the-badge&labelColor=d49b54" alt="57 Live Physics Workbenches" /></a>
  <a href="https://pypi.org/project/periastra-rlvr/"><img src="https://img.shields.io/pypi/v/periastra-rlvr?style=for-the-badge&label=periastra-rlvr&color=57bfa1" alt="PyPI periastra-rlvr" /></a>
  <a href="https://pypi.org/project/periastra-coolops/"><img src="https://img.shields.io/pypi/v/periastra-coolops?style=for-the-badge&label=periastra-coolops&color=57bfa1" alt="PyPI periastra-coolops" /></a>
  <a href="https://inspirehep.net/authors/2052015"><img src="https://img.shields.io/badge/INSPIRE--HEP-2052015-26201a?style=for-the-badge&labelColor=d49b54" alt="INSPIRE-HEP Author" /></a>
</p>

---

### Open-Core Engineering & Physics Infrastructure (Periastra Labs)

| Engine | Core Capability & Validation Boundary | Verified Benchmark | Live Demo / Install |
| :--- | :--- | :--- | :--- |
| **[`periastra-rlvr`](https://github.com/swapnilsingh018/periastra-rlvr)** | 9-Environment Anti-Reward-Hacking Physics & Industrial RLVR Engine for HuggingFace TRL (`GRPOTrainer`) & Prime Intellect (`verifiers.v1`) | **`0 / 950` (`0.0%`)** red-team bypass vs **`614 / 950` (`64.6%`)** naive graders · **`2,250 / 2,250`** fuzzed tasks · **442+ / 1,215+ verif/s** | `pip install periastra-rlvr` · [RLVR Arena →](https://www.swapnilsingh.co.in/rlvr.html) |
| **[`periastra-coolops`](https://github.com/swapnilsingh018/periastra-coolops)** | Fail-closed liquid-cooling digital twin, read-only Modbus-TCP/Redfish adapters, 10-fault diagnosis, & OpenFOAM `chtMultiRegionFoam` LHS generator *(software-verified; `READ_ONLY_ADVISORY`)* | **`0 / 10`** missed injected faults · **0 overheating hours** across 259 simulated facilities · exact 1st-Law closure | `pip install periastra-coolops` · [CoolOps Twin →](https://www.swapnilsingh.co.in/coolops.html) |
| **[`periastra-pnn`](https://github.com/swapnilsingh018/periastra-pnn)** | Differentiable Hard Conservation Projection (`Π_FVM`), Physics-Residual Split-Conformal Bounds & Exact FVM Auto-Fallback | **`0 / 200`** unsafe false clearances (vs **`43 / 200`** Soft-PINNs) · **`<= 7.60e-15`** 1st-Law closure across 4 industrial domains | [PNN Workbench →](https://www.swapnilsingh.co.in/pnn.html) |
| **[`periastra-guard`](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-guard)** | Double-Precision Conservation-Law Runtime Firewall (2D MAC Curl, Dykstra Debye Enthalpy, SHA-256 Audit Receipts) | **`646`** verified C++ FVM & PyTorch runs · **`2.7e-17`** MAC divergence · **`−28.5%`** cryogenic OOD RMSE | [LawBench →](https://www.swapnilsingh.co.in/lawbench.html) |
| **[`periastra-adjoint-cht`](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-adjoint-cht)** | 2D Darcy-Brinkman porous flow & upwind conjugate heat transfer solver with reverse-mode discrete adjoint topology optimization | **`< 1e-5`** relative error vs central finite differences across Helmholtz + Heaviside chain | [Adjoint Solver →](https://www.swapnilsingh.co.in/workbench/adjoint-coldplate-topo.html) |

<p align="center">
  <a href="https://www.swapnilsingh.co.in/pnn.html">
    <img src="./periastra-architecture-strip.svg" alt="Periastra Certified Physics Runtime Architecture & Verified Benchmarks" width="100%" />
  </a>
</p>

---

### Interactive Workbench & Multiphysics Research Suite

- **[`thecosmologicalphysicist`](https://github.com/swapnilsingh018/thecosmologicalphysicist):** Hosts **57 interactive browser physics & engineering workbenches** (2D Navier-Stokes cavity, cold-plate Pareto optimizer, two-phase CHF, EV 4C thermal runaway, Kerr black-hole raytracer, conformal calibrator, shock tube Riemann solver, and more), the reproducible **C++17 / OpenFOAM / PyTorch `thermal-twin`** stack, and **162 automated `float64` verification tests** checked on every push.
- **Selected Technical Scope:**
  - **CFD & Thermal Engineering:** OpenFOAM (`chtMultiRegionFoam`), direct liquid cooling & cold plates, EV battery phase-change cooling, ASME GCI mesh-independence studies, and discrete adjoint topology optimization.
  - **Scientific ML & Physics AI:** Conservation-projected PyTorch/JAX surrogates, split-conformal out-of-distribution uncertainty quantification, and anti-gaming RLVR post-training environments.
  - **Statistical Inference & Cosmology:** Full-covariance Bayesian MCMC (`emcee`, `Cobaya`), string compactifications, and early-universe cosmology ([INSPIRE-HEP](https://inspirehep.net/authors/2052015)).

---

### Technical Collaboration & Advisory (Florence, CET)

Working selectively with AI infrastructure, liquid-cooling, EV thermal, fusion, and scientific-AI teams on **fixed-scope verification sprints**, **OpenFOAM / multiphysics digital twins**, and **custom RLVR physics evaluation suites** under mutual NDA.

→ **[Engineering Work](https://www.swapnilsingh.co.in/work.html)** · **[57 Live Workbenches](https://www.swapnilsingh.co.in/workbench.html)** · **[Publications](https://www.swapnilsingh.co.in/publications.html)** · **[Contact / Scope a Sprint](https://www.swapnilsingh.co.in/contact.html)**

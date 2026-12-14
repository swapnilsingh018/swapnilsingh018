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
  <a href="https://inspirehep.net/authors/2052015"><img src="https://img.shields.io/badge/INSPIRE--HEP-14%20Papers-26201a?style=for-the-badge&labelColor=d49b54" alt="INSPIRE-HEP Author" /></a>
</p>

<p align="center">
  <a href="https://github.com/swapnilsingh018/swapnilsingh018/actions/workflows/update-telemetry.yml">
    <img src="./periastra-live-telemetry.svg" alt="Periastra Labs Live Automated Telemetry Strip" width="100%" />
  </a>
</p>

---

### Integrated Open-Core Stack (Periastra Labs)

<p align="center">
  <a href="https://www.swapnilsingh.co.in/lab.html">
    <img src="./periastra-ecosystem-map.svg" alt="Periastra Labs 3-Layer Open-Core Physics Architecture" width="100%" />
  </a>
</p>

| Engine | Core Guarantee & Validation Boundary | Verified Empirical Benchmark | Install / Live Demo |
| :--- | :--- | :--- | :--- |
| **[`periastra-rlvr`](https://github.com/swapnilsingh018/periastra-rlvr)** | 9-Environment Anti-Reward-Hacking Physics & Industrial RLVR Verifier for HuggingFace TRL (`GRPOTrainer`) & Prime Intellect (`verifiers.v1`) | **`0 / 950` (`0.0%`)** red-team bypass vs **`614 / 950` (`64.6%`)** naive graders · **`2,250 / 2,250`** fuzzed tasks · **442+ / 1,215+ verif/s** | `pip install periastra-rlvr`<br>[RLVR Arena →](https://www.swapnilsingh.co.in/rlvr.html) |
| **[`periastra-coolops`](https://github.com/swapnilsingh018/periastra-coolops)** | Fail-closed AI data-center liquid-cooling twin, read-only Modbus-TCP/Redfish adapters, 10-fault diagnosis & OpenFOAM `chtMultiRegionFoam` LHS generator *(`PHYSICAL_FACILITY_VALIDATED = False`)* | **`0 / 10`** missed injected faults · **0 overheating hours** across 259 simulated facilities · **97.45%** safety-core line coverage | `pip install periastra-coolops`<br>[CoolOps Twin →](https://www.swapnilsingh.co.in/coolops.html) |
| **[`periastra-pnn`](https://github.com/swapnilsingh018/periastra-pnn)** | Differentiable Hard Conservation Projection (`Π_FVM`), Physics-Residual Split-Conformal Bounds & Exact FVM Auto-Fallback | **`0 / 200`** unsafe false clearances (vs **`43 / 200`** Soft-PINNs) · **`<= 7.60e-15`** 1st-Law closure across 4 industrial domains | [GitHub Source](https://github.com/swapnilsingh018/periastra-pnn)<br>[PNN Workbench →](https://www.swapnilsingh.co.in/pnn.html) |
| **[`periastra-guard`](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-guard)** | Double-Precision Conservation-Law Runtime Firewall (2D MAC Curl, Dykstra Debye Enthalpy, SHA-256 Audit Receipts) | **`646`** verified C++ FVM & PyTorch runs · **`2.7e-17`** max `\|div u\|` · **`−28.5%`** cryogenic OOD RMSE | [Source Module](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-guard)<br>[LawBench →](https://www.swapnilsingh.co.in/lawbench.html) |
| **[`periastra-adjoint-cht`](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-adjoint-cht)** | 2D Darcy-Brinkman porous flow & upwind conjugate heat transfer solver with reverse-mode discrete adjoint topology optimization | **`< 1e-5`** relative error vs central finite differences across Helmholtz + Heaviside chain | [Source Module](https://github.com/swapnilsingh018/thecosmologicalphysicist/tree/main/periastra-adjoint-cht)<br>[Adjoint Solver →](https://www.swapnilsingh.co.in/workbench/adjoint-coldplate-topo.html) |

---

### Verify in 10 Seconds (Zero External Dependencies)

```bash
pip install periastra-rlvr periastra-coolops
python -c "import periastra_rlvr as r, periastra_coolops as c; print(f'RLVR v{r.__version__} ({len(r.list_env_ids())} envs) | CoolOps v{c.__version__} (mode={c.DEFAULT_AUTHORITY_MODE}, hw_validated={c.PHYSICAL_FACILITY_VALIDATED})')"
```

<p align="center">
  <a href="https://www.swapnilsingh.co.in/pnn.html">
    <img src="./periastra-architecture-strip.svg" alt="Periastra Certified Physics Runtime Architecture & Verified Benchmarks" width="100%" />
  </a>
</p>

---

### Interactive Deep-Dives

<details>
<summary><strong>1. 57 Live Browser Physics & Engineering Workbenches (162 Automated CI Tests)</strong></summary>
<br />

Hosted in **[`thecosmologicalphysicist`](https://github.com/swapnilsingh018/thecosmologicalphysicist)** and verified against analytical & literature benchmarks (`Ghia 1982`, `Toro Table 4.1`, `Tuckerman-Pease`, `Churchill-Chu`, `Novikov-Thorne`, `ASME GCI`) on every push:

- **Thermal, CFD & Liquid Cooling:** [Adjoint Cold-Plate Topology](https://www.swapnilsingh.co.in/workbench/adjoint-coldplate-topo.html) · [Cold-Plate Pareto Optimizer](https://www.swapnilsingh.co.in/workbench/coldplate-pareto.html) · [Two-Phase CHF](https://www.swapnilsingh.co.in/workbench/two-phase-chf.html) · [DLC Rack Sizer](https://www.swapnilsingh.co.in/workbench/dlc-sizer.html) · [2D Navier-Stokes Cavity](https://www.swapnilsingh.co.in/workbench/navier-stokes-cavity.html) · [CFD GCI Mesh Convergence](https://www.swapnilsingh.co.in/workbench/cfd-gci.html)
- **Energy, Fusion & Multiphysics:** [EV 4C Thermal Runaway](https://www.swapnilsingh.co.in/workbench/ev-4c-runaway.html) · [Stefan Phase-Change FVM](https://www.swapnilsingh.co.in/workbench/stefan-phase-change.html) · [CDU Heat Exchanger NTU](https://www.swapnilsingh.co.in/workbench/cdu-hx-ntu.html) · [C++17 / OpenFOAM Thermal Digital Twin](https://www.swapnilsingh.co.in/projects/thermal-digital-twin.html)
- **Scientific ML, UQ & Astrophysics:** [Split-Conformal Calibrator](https://www.swapnilsingh.co.in/workbench/conformal-calibrator.html) · [1D HLLC Shock Tube](https://www.swapnilsingh.co.in/workbench/shock-tube.html) · [Kerr Black-Hole Raytracer](https://www.swapnilsingh.co.in/workbench/kerr-raytracer.html) · [All 57 Workbenches →](https://www.swapnilsingh.co.in/workbench.html)

</details>

<details>
<summary><strong>2. Theoretical Physics, Cosmology & INSPIRE-HEP Record (14 Papers)</strong></summary>
<br />

MS Physics researcher at the **University of Florence** — **14 papers indexed on [INSPIRE-HEP (`2052015`)](https://inspirehep.net/authors/2052015)** spanning early-universe cosmology, supergravity inflation, higher-derivative regularization, and full-covariance Bayesian MCMC tomography:

- *The Kähler Stability Wall in Perturbative Brane–Antibrane Inflation* (2026) — [Interactive Companion →](https://www.swapnilsingh.co.in/research/kahler-stability-wall/)
- *Oscillatory Freeze from Inertial Holographic Dark Energy* (2026)
- *Symmetry-protected α-attractor hybrid inflation in supergravity and constraints from ACT DR6 and DESI DR2* (2025)
- *Three-loop gauge beta functions in supersymmetric theories with exponential higher covariant derivative regularization* (2025)
- *What new physics can we extract from inflation using the ACT DR6 and DESI DR2 observations?* (2025)

</details>

<details>
<summary><strong>3. Technical Collaboration & Fixed-Scope Engineering Sprints (Florence, CET)</strong></summary>
<br />

Partnering selectively with AI infrastructure, liquid-cooling, EV thermal, fusion, and frontier scientific-AI teams under mutual NDA:

- **CFD & Thermal Verification Sprints:** OpenFOAM (`chtMultiRegionFoam`) cold-plate / battery CHT studies, ASME GCI mesh-independence audits, and discrete adjoint topology optimization.
- **Certified Surrogate & Digital-Twin Wrapping:** Embedding existing OpenFOAM, ANSYS, or COMSOL solvers inside exact conservation projection (`Π_FVM`) and split-conformal OOD escalation gates.
- **Custom RLVR Physics Verification Suites:** Parametrically infinite `float64` post-training environments and anti-reward-hacking rubrics for TRL GRPO and `verifiers.v1`.

→ **[Engineering Case Studies](https://www.swapnilsingh.co.in/work.html)** · **[Capabilities](https://www.swapnilsingh.co.in/services.html)** · **[Scope a Technical Sprint](https://www.swapnilsingh.co.in/contact.html)**

</details>

---

<p align="center">
  <sub>Swapnil Kumar Singh · Computational Physicist &amp; Multiphysics Engineer · Florence, Italy (CET) · <a href="https://www.swapnilsingh.co.in">swapnilsingh.co.in</a></sub>
</p>

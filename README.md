# Darwin PBPK v2.0 — Epistemic PBPK, Bioresorbable Biomaterials & 28-Organ Circulation

**Physiologically-Based Pharmacokinetic modeling, bioresorbable scaffold mechanics/hydrolysis, and ISO GUM / Knightian uncertainty propagation in Sounio.**

Part of the [Sounio](https://github.com/Sounio-lang/sounio) ecosystem — the L0 systems + scientific programming language for epistemic computing.  
**Master's Dissertation Release (v2.0.0 — 2026-12-11):** *Biomateriais e Medicina Regenerativa — PUC-SP (Sorocaba)*.

---

## 5-Layer Architecture

| Layer | Core Modules | Physics / Solver | Epistemic & Safety Verification |
| :--- | :--- | :--- | :--- |
| **L1 — Scaffold Hydrolysis & Percolation Mechanics** | `stdlib/biomaterials/hydrolytic_degradation.sio`, `scaffold_mechanics.sio`, `epistemic_safety.sio` | Pitt (1981) / Wang–Pan (2008) RK4 + bicarbonate electroneutrality ($\text{p}K_a = 3.86$) + Gibson–Ashby $(1-p)^2 \phi^{1.6}$ + Avrami neotissue handoff | 4×4 central Jacobian (`epistemic::covariance`), unilateral 95% gates ($\text{pH}_{\text{L95}} \ge 6.20$, $E_{\text{L95}} \ge E_{\text{crit}}$), fail-closed `BiomaterialRefusal`, **C++23 twin parity `max_rel_delta = 4.994e-13`** |
| **L2a — Triphasic Drug Release × 2-Cmt PBPK** | `stdlib/biomaterials/drug_release_pbpk.sio` | Surface burst + Fickian percolative diffusion + late autocatalytic bulk-erosion dump ($M_n \to 1.35 M_{n,\text{crit}}$) | 4×4 GUM covariance, `[MEC, MTC]` therapeutic window gate, `DrugReleaseSafetyVerdict` (`< 1e-15` mass residual) |
| **L2b — 14-Compartment Adaptive Tsit5 PBPK** | `stdlib/darwin_pbpk/tsit5_pbpk14.sio`, `epistemic_pbpk14.sio`, `scenarios/des_sirolimus.sio`, `core/rodgers_rowland.sio`, `stdlib/pbpk/{rapamycin_params,stent_release}.sio` | Tsitouras 5(4) adaptive ODE + Lie–Trotter Higuchi DES elution; Rodgers–Rowland neutral $K_p = K_{pu} f_{u,p}$ | **Surgical `rb_ratio` mass-conservation fix** (`rel_err = 0.000000` for `rb_ratio != 1.0`), **Cypher stent `0.392 mg` unit fix** (`1000×` $\mu\text{g}\to\text{mg}$ correction), 1st-order GUM vs. MC ($N=2000$, **94.85% empirical 95% CI coverage**) |
| **L2c — 28-Organ Closed-Loop Circulatory Kernel (`circ28`) & Coupling** | `stdlib/darwin_pbpk/circ28.sio`, `circ28_drug_sirolimus.sio`, `epistemic_pbpk28_hessian.sio`, `stdlib/biomaterials/circ28_sirolimus_coupling.sio` | Closed arterial/venous/pulmonary/portal loop, saturable FKBP12 erythrocyte binding ($B_{\max}=475\text{ ng/mL}, K_d=16.7\text{ ng/mL}$), 4-stage Erlang gut transit, Alexander (1977) L-stable SDIRK | **3-pool mass conservation `5.24e-15`** (PLLA `5.2396e-15`, PLGA 75:25 `2.1383e-14`, PLGA 50:50 `1.7560e-14`), 2nd-order Hessian GUM correction, joint polymer/PK/toxicity refusal (`mask=7`) |
| **L3 — Knightian Epistemology, Conformal & Compile-Time Gates** | `stdlib/darwin_pbpk/knightian_pbpk.sio`, `conformal_weaning.sio`, `stdlib/epistemic/*`, `tests/compile-fail/*` | `KPBox` epistemic/aleatory separation, Mondrian conformal $(k+1)/(n+1)$, `Knowledge<T, ε>` type constraints | **Compile-time Knightian refusal `error[E314]`** when uncalibrated uncertainty ($\varepsilon = \bot$) flows into calibrated clinical sinks (`tests/compile-fail/knight_biomaterials_circ28_uncalibrated.sio`) |

---

## Verified Silicon Highlights (v2.0.0)

- **C++23 Numerical Twin Parity (`biomaterials_scaffold_twin.cpp`)**: `max_rel_delta = 4.994e-13` across all 5 scaffold degradation/mechanics cases (`PLLA`, `PCL`, `PLGA 75:25`, `PLGA 50:50 Acidosis`, `PLGA 50:50 Collapse`) and all 4 triphasic drug-release regimes (`SAFE`, `BURST`, `LATE`, `SUB`).
- **3-Pool Mass Conservation (`biomaterials × circ28`, $D_0 = 0.392\text{ mg}$, 90 days)**:
  - **PLLA** (`ACCEPTED`, `code=0, mask=0`): $\varepsilon_{3\text{-pool}} = \mathbf{5.24 \times 10^{-15}}$ (`5.2396e-15`), $\text{pH}_{\text{L95}} = 7.357$, $E_{\text{L95}} = 139.73\text{ MPa}$.
  - **PLGA 75:25** (`ACCEPTED`, `code=0, mask=0`): $\varepsilon_{3\text{-pool}} = 2.14 \times 10^{-14}$, $\text{pH}_{\text{L95}} = 6.570$, $E_{\text{L95}} = 17.07\text{ MPa}$.
  - **PLGA 50:50** (`REFUSED_JOINT_MULTI_GATE_FAILURE`, `code=4, mask=7`): $\varepsilon_{3\text{-pool}} = 1.76 \times 10^{-14}$, fails acidosis ($\text{pH}_{\text{L95}} = 2.872 < 6.20$), mechanics ($E_{\text{L95}} = 3.07\text{ MPa} < 12.0\text{ MPa}$), and coronary/arterial toxicity ($U_{95,\text{heart}} = 2.418 > 1.85\text{ ng/mL}$, $U_{95,\text{art}} = 1.424 > 1.25\text{ ng/mL}$).
- **14-Cmt `rb_ratio` Mass Conservation Fix (`tsit5_pbpk14.sio`)**: Shared exchange flux `flux_i = prm.q_i * (c_blood - st.i * prm.rb_ratio / prm.kp_i)` eliminates the previous `+64.76%` spurious mass drift at `rb_ratio = 0.58` (`CL = 0`, 168 h), achieving `rel_err = 0.000000` (`< 1e-11`).
- **Stent Loading Unit Fix (`stdlib/pbpk/rapamycin_params.sio`, `stent_release.sio`)**: Fixes the `1000×` $\mu\text{g} \to \text{mg}$ bug (`0.000392 mg` $\to$ `0.392 ± 0.020 mg`) with canonical `1.5 ± 0.3 g` vessel wall mass.
- **GUM vs. Monte Carlo Validation (`examples/pbpk_gum_vs_montecarlo.sio`)**: Empirical 95% CI coverage of `0.948500` (~94.85%) across $N=2000$ samples; `examples/dissertation_pbpk_rapamycin.sio` passes 7/7 checks.
- **Static Knightian Safety Gate (`tests/compile-fail/knight_biomaterials_circ28_uncalibrated.sio`)**: Refused at compile time with `error[E314]` before code generation.

---

## Repository Structure

```text
stdlib/
├── biomaterials/
│   ├── mod.sio                         # Public biomaterials API
│   ├── hydrolytic_degradation.sio      # Autocatalytic polyester hydrolysis + bicarbonate pH
│   ├── scaffold_mechanics.sio          # Gibson-Ashby + percolation + Avrami neotissue
│   ├── epistemic_safety.sio            # 4x4 GUM covariance + fail-closed scaffold verdicts
│   ├── drug_release_pbpk.sio           # Triphasic release + 2-cmt PBPK + therapeutic window
│   └── circ28_sirolimus_coupling.sio   # 6-state scaffold x 28-organ circ28 sirolimus coupling
├── darwin_pbpk/
│   ├── circ28.sio                      # 28-state closed-loop circulatory PBPK (SDIRK)
│   ├── circ28_drug_sirolimus.sio       # Sirolimus whole-blood FKBP12 + Qgut + hepatic CL
│   ├── epistemic_pbpk28_hessian.sio    # 2nd-order Hessian GUM correction
│   ├── knightian_pbpk.sio              # KPBox epistemic vs. aleatory PBPK bounds
│   ├── conformal_weaning.sio           # Mondrian conformal prediction
│   ├── tsit5_pbpk14.sio                # 14-cmt Tsit5 solver (with rb_ratio mass-conservation fix)
│   ├── epistemic_pbpk14.sio            # 14-cmt GUM finite-difference Jacobian
│   ├── core/rodgers_rowland.sio        # Rodgers-Rowland partition + log-sensitivity scaling
│   ├── scenarios/des_sirolimus.sio     # Cypher DES 14-cmt GUM variance attribution
│   └── validation/                     # rapamycin_clinical, gum_vs_mc, pbpk28_rapamycin_clinical
├── pbpk/                               # 2-cmt & clinical rapamycin gates (0.392 mg stent fix)
└── epistemic/                          # Knowledge<T, ε>, covariance, knightian, GUM, PCE, Sobol

examples/
├── dissertation_pbpk_rapamycin.sio              # 3-cmt PBPK + GUM + Hypothesis gate (7/7 PASS)
├── pbpk_gum_vs_montecarlo.sio                   # GUM vs MC N=2000 validation (94.85% coverage)
└── dissertation_biomaterials_circ28_sirolimus.sio # PLLA vs PLGA 75:25 vs PLGA 50:50 on circ28

tests/
├── run-pass/
│   ├── rapamycin_epistemic_pbpk.sio             # 3-cmt rapamycin validation (6/6 PASS)
│   └── test_biomaterials_circ28_sirolimus.sio   # 19 invariants (3-pool < 1e-11, GUM sum=100%)
├── stdlib/
│   ├── darwin_pbpk/test_rb_ratio_mass_conservation.sio
│   └── biomaterials/{test_biomaterials_scaffold_e2e.sio, refusal_strict_*_witness.sio, twins/}
└── compile-fail/
    └── knight_biomaterials_circ28_uncalibrated.sio # Static error[E314] Knightian refusal
```

---

## Running with Sounio (`souc` / `madaros`)

Core compiler math builtins (`stdlib/math/*`) live in the Sounio compiler distribution. To run standalone against this repository's `stdlib/` (overlaying core compiler builtins if needed):

```bash
# Example: overlay core Sounio stdlib with darwin-pbpk v2 stdlib taking precedence
mkdir -p /tmp/darwin-pbpk-stdlib-overlay
cp -rs /path/to/sounio/stdlib/* /tmp/darwin-pbpk-stdlib-overlay/
cp -rsf ./stdlib/* /tmp/darwin-pbpk-stdlib-overlay/
export SOUNIO_STDLIB_PATH=/tmp/darwin-pbpk-stdlib-overlay

souc run tests/stdlib/darwin_pbpk/test_rb_ratio_mass_conservation.sio
souc run examples/dissertation_pbpk_rapamycin.sio
souc run examples/pbpk_gum_vs_montecarlo.sio
souc run examples/dissertation_biomaterials_circ28_sirolimus.sio
souc run tests/run-pass/test_biomaterials_circ28_sirolimus.sio

# Expected compile-time Knightian refusal (error[E314], rc=1)
souc check tests/compile-fail/knight_biomaterials_circ28_uncalibrated.sio
```

---

## References

- JCGM 100:2008 — *Guide to the Expression of Uncertainty in Measurement (GUM)*
- Pitt CG et al. (1981) *Biomaterials* — Autocatalytic hydrolytic degradation of aliphatic polyesters
- Wang Y, Pan J (2008) *Biomaterials* 29:2858–2868 — Reaction-diffusion degradation & autocatalysis
- Ferron GM et al. (1997) *Clin Pharmacol Ther* 61:696–708 — Sirolimus population pharmacokinetics
- Lampen A et al. (1998) *Biochem Pharmacol* — Sirolimus P-gp efflux & BBB transport
- Higuchi T (1963) *J Pharm Sci* 52:1145 — Matrix diffusion release kinetics
- Sousa JE et al. (2003) *Circulation* 107:2274 — Cypher sirolimus-eluting stent clinical data
- Rodgers T, Rowland M (2006) *J Pharm Sci* 95:1238–1257 — Tissue-to-plasma partition coefficients
- Alexander R (1977) *SIAM J Numer Anal* 14:1006–1022 — Diagonally implicit Runge-Kutta methods (SDIRK)
- Tsitouras Ch (2011) *Comput Math Appl* 62:770 — Runge-Kutta 5(4) pairs
- FDA (2018) — *Physiologically Based Pharmacokinetic Analyses — Format and Content Guidance*

## License

MIT

## Author

Demetrios Chiuratto Agourakis — `demetrios@agourakis.med.br`  
PUC-SP (Sorocaba) — Programa de Mestrado em Biomateriais e Medicina Regenerativa  
ORCID: [0000-0002-8596-5097](https://orcid.org/0000-0002-8596-5097)

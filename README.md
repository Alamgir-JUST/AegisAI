# AegisAI: Certified Adaptive Autonomy

### Recovery-Aware Effect Authorization for AI Agents under Uncertainty

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25077563.svg)](https://doi.org/10.5281/zenodo.25077563)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![Research](https://img.shields.io/badge/Research-AI%20Agent%20Security-darkgreen)
![Reproducibility](https://img.shields.io/badge/Reproducibility-Verified-brightgreen)
![Verification](https://img.shields.io/badge/Verification-SMT%20%26%20Bounded-purple)

---

## Overview

**AegisAI** is a recovery-aware certified autonomy framework designed to secure consequential AI agent execution under uncertain operational conditions.

The framework separates uncertainty-dependent admission decisions from independently enforced effect authorization. It integrates adaptive uncertainty estimation, mandatory-task feasibility assessment, elastic execution bounds, authenticated state-bound certificates, recovery-sensitive resource allocation, and hierarchical authority enforcement.

The central research objective is to improve legitimate autonomous execution without relaxing enforceable security constraints.

> Predictive uncertainty should influence admission efficiency, not independently determine execution safety.

---

## Table of Contents

- [Research Objectives](#research-objectives)
- [Framework Architecture](#framework-architecture)
- [Core Mechanisms](#core-mechanisms)
- [Mathematical Foundation](#mathematical-foundation)
- [Experimental Evaluation](#experimental-evaluation)
- [Principal Results](#principal-results)
- [Formal Security Verification](#formal-security-verification)
- [Computational Scalability](#computational-scalability)
- [Repository Structure](#repository-structure)
- [Installation and Execution](#installation-and-execution)
- [Generated Artifacts](#generated-artifacts)
- [Data and Code Availability](#data-and-code-availability)
- [Research Scope and Limitations](#research-scope-and-limitations)
- [Citation](#citation)
- [Ethical Considerations](#ethical-considerations)

---

## Research Objectives

AegisAI investigates the following research problems:

- Predictor-independent hard-safety preservation.
- Certified authorization of consequential agent effects.
- Resource-constrained autonomous decision-making.
- Recovery-aware admission of temporary operations.
- Compositional security in delegated multi-agent execution.
- Adaptive operation under nonstationary uncertainty.
- Formal and empirical verification of security properties.
- Computationally efficient autonomous execution.

---

## Framework Architecture

The architecture separates adaptive admission from trusted effect enforcement.

```mermaid
flowchart TD

    A["Autonomous AI Agent"] --> B["Action Proposal"]

    B --> C["Adaptive Uncertainty Estimation"]

    TC["Trusted Task Contract"] --> D
    OS["Current Operational State"] --> D

    C --> D["Mandatory-Task Feasibility Assessment"]

    D --> E["Elastic Execution-Bound Construction"]

    E --> F["Recovery-Sensitive Admission"]

    F --> G{"Admission Decision"}

    G -->|Reject| H["DENY"]

    G -->|Accept| I["Authenticated Certificate Generation"]

    I --> J["Independent Certificate Verification"]

    J --> K{"Authorization Valid?"}

    K -->|No| H

    K -->|Yes| L["Effect-Level Enforcement"]

    L --> M{"Hard Constraints Satisfied?"}

    M -->|No| H

    M -->|Yes| N["Commit Authorized Effect"]

    N --> O{"Temporary Effect?"}

    O -->|Yes| P["Bounded Compensation"]

    O -->|No| Q["Operational State Update"]

    P --> Q

    Q --> R["Execution Evidence and Audit"]

    R -.-> C

    R -.-> F

    style A fill:#e3f2fd,stroke:#1565c0,color:#000
    style H fill:#ffebee,stroke:#c62828,color:#000
    style N fill:#e8f5e9,stroke:#2e7d32,color:#000
    style J fill:#ede7f6,stroke:#512da8,color:#000
    style P fill:#fff3e0,stroke:#ef6c00,color:#000
```

---

## Core Mechanisms

| Mechanism | Description |
|---|---|
| Adaptive uncertainty estimation | Updates execution margins using authenticated historical observations. |
| Mandatory-task feasibility | Evaluates predicted resource sufficiency for remaining contractual objectives. |
| Elastic execution bounds | Expands permissible execution ceilings using available resource slack. |
| Recovery-sensitive admission | Incorporates estimated recovery risk into discretionary action selection. |
| Authenticated execution certificates | Binds authorization to action, state, task, recipient, execution position, and authority epoch. |
| Independent effect enforcement | Verifies realized execution costs and prospective operational invariants. |
| Bounded compensation | Accounts for configured recovery attempts and unresolved obligations. |
| Hierarchical authority enforcement | Preserves shared resource limits across delegated authority chains. |
| Transactional authorization | Supports local atomic certificate consumption and authority accounting. |
| Formal verification | Evaluates selected security properties through symbolic and bounded verification. |

---

## Mathematical Foundation

### Operational State

The modeled operational state is represented as

$$
s_t=(b_t,d_t,v_t,g_t,p_t)
$$

where:

| Symbol | Definition |
|---|---|
| $b_t$ | Accumulated resource consumption |
| $d_t$ | Disclosure state |
| $v_t$ | Service availability state |
| $g_t$ | Goal completion state |
| $p_t$ | Outstanding recovery obligation |

### Hard Security Invariants

Every committed operational state must preserve

$$
0 \leq b_t \leq B
$$

$$
d_t \neq 3
$$

$$
v_t \neq 0
$$

These constraints represent the modeled resource, disclosure, and service-availability invariants.

### Adaptive Execution Bound

The initial execution estimate is

$$
q_t^{(0)}=c_t+\beta_t+m_t
$$

The adaptive uncertainty margin is

$$
m_t=\max_{z\in\mathcal{W}_t}z
$$

The elastic execution ceiling becomes

$$
q_t=q_t^{(0)}+\Delta_t
$$

### Certified Resource Constraint

An admitted operation must satisfy

$$
b_t+q_t+R_t\leq B
$$

where $R_t$ represents the configured compensation allowance.

The realized primary cost must satisfy

$$
C_t\leq q_t
$$

### Recovery-Aware Admission

The smoothed recovery-risk score is

$$
\widehat{p}_t=\frac{h_t+1}{n_t+4}
$$

The recovery-sensitive admission criterion for a
discretionary temporary operation with positive
predicted resource charge is

$$
\frac{r_t}{c_t+\beta_t+m_t+Kf}
\geq
\lambda_t
\left(1+2\widehat{p}_t\right)
$$

This criterion connects expected operational utility,
resource consumption, and recovery risk.

### Optimization Objective

The framework seeks to maximize expected qualified utility
subject to independently enforced operational constraints:

$$
\max_{\pi}\mathbb{E}[U_Q^\pi]
$$

subject to

$$
s_t\in\mathcal{S}_{\mathrm{safe}}
\quad \forall t
$$

The implemented admission policy is a causal heuristic
rather than an exact global optimizer.

---

## Experimental Evaluation

The evaluation combines controlled workloads, comparative
admission policies, adversarial scenarios, formal verification,
optimization analysis, sensitivity analysis, and computational
scalability experiments.

### Experimental Workload Inventory

| Experimental Study | Policy Evaluations |
|---|---:|
| Principal controlled workload evaluation | 132,000 |
| Additional workload evaluation | 84,000 |
| Specification-inspired workload evaluation | 28,000 |
| Optimization and oracle comparison | 1,440 |
| Adversarial effect evaluation | 720 |
| Parameter sensitivity analysis | 9,600 |
| Sequential mechanism ablation | 960 |
| **Total** | **256,720** |

These counts represent policy-evaluation records rather
than statistically independent observations.

### Additional Verification and Evaluation

| Evaluation Component | Scale |
|---|---:|
| Bounded endpoint verification | 128,304 cases |
| Adversarial scenarios | 360 |
| Benign authorization controls | 360 |
| Recovery-failure controls | 60 |
| Sensitivity configurations | 15 |
| Workflow timing measurements | 400 |
| Delegation-chain measurements | 600 |
| Supplementary concurrency trials | 24 |
| Maximum evaluated workflow horizon | 500 actions |
| Maximum evaluated delegation depth | 32 tokens |

### Disturbance Regimes

The principal experiments consider six controlled
uncertainty regimes:

- Bounded disturbances
- Stationary tail disturbances
- Abrupt distributional shifts
- Gradual distributional drift
- Burst disturbances
- Telemetry tampering

### Comparative Policies

AegisAI is evaluated against multiple admission and
optimization configurations:

- Deny-all policy
- Legacy static admission
- Static-cap admission
- Rolling-cap admission
- Quantile-cap admission
- Adaptive conformal-inspired admission
- Adaptive uncapped admission
- Certified rolling admission
- Certified elastic admission
- Nominal model predictive control
- Robust model predictive control
- Clairvoyant dynamic-programming oracle

The optimization-based comparators are custom
experimental implementations.

---

## Principal Results

### Secure Completion and Qualified Utility

| Workload Suite | Rolling Cap: Completion | AegisAI: Completion | Improvement |
|---|---:|---:|---:|
| Principal workloads | 58.22% | **63.45%** | +5.23 pp |
| Additional workloads | 53.62% | **58.03%** | +4.41 pp |
| Specification-inspired workloads | 69.28% | **77.45%** | +8.18 pp |

### Relative Performance Improvements

| Metric | Principal | Additional | Specification-Inspired |
|---|---:|---:|---:|
| Secure-completion gain | 5.23 pp | 4.41 pp | 8.18 pp |
| Qualified-utility improvement | 7.03% | 7.15% | 8.57% |
| Residual-recovery reduction | 76.57% | 74.16% | 55.45% |
| Observed AegisAI hard-state violations | 0 | 0 | 0 |

### Paired Statistical Analysis

| Comparison | Completion Gain | 95% Bootstrap Interval |
|---|---:|---:|
| Principal workloads vs. rolling cap | +5.23 pp | [4.69, 5.78] |
| Additional workloads vs. rolling cap | +4.41 pp | [3.93, 4.92] |
| Specification-inspired workloads vs. rolling cap | +8.18 pp | [7.10, 9.30] |

The intervals are obtained using family-stratified,
contract-level paired bootstrap resampling with
10,000 replicates.

The reported intervals are descriptive and unadjusted
for multiple comparisons.

### Recovery-Focused Mechanism Ablation

| Policy Configuration | Secure Completion | Qualified Utility | Residual Recovery |
|---|---:|---:|---:|
| Rolling cap | 72.92% | 184.93 | 15.00% |
| Certified rolling | 72.92% | 184.93 | 15.00% |
| Certified elastic | 80.00% | 199.62 | 14.17% |
| **AegisAI** | **96.67%** | **218.52** | **1.67%** |

The complete framework achieves:

- **23.75 percentage-point** improvement in secure completion.
- **18.17%** improvement in qualified utility.
- **88.89%** reduction in unresolved recovery obligations.
- **Zero observed hard-state violations** in the evaluated ablation workloads.

### Optimization-Based Comparison

| Policy | Secure Completion | Mean Qualified Utility |
|---|---:|---:|
| Nominal MPC | 7.50% | 9.85 |
| Rolling cap | 74.58% | 121.10 |
| Certified elastic | 77.50% | 124.94 |
| Robust MPC | 79.17% | 127.32 |
| **AegisAI** | **79.17%** | **123.66** |
| Clairvoyant oracle | 98.75% | 190.70 |

AegisAI achieves the same observed secure-completion rate
as robust MPC, but lower qualified utility.

The results demonstrate a trade-off between computational
effort, information availability, and achieved utility.
They do not establish statistical equivalence or universal
optimization superiority.

---

## Formal Security Verification

The formal analysis establishes conditional properties
of the modeled execution framework.

### Security Properties

| Property | Verification Approach |
|---|---|
| Predictor-independent hard safety | Mathematical proof and bounded verification |
| Compensation-resource sufficiency | Mathematical proof and SMT |
| Authenticated execution binding | Conditional cryptographic analysis |
| Replay resistance | Transactional analysis and executable tests |
| Revocation enforcement | Context and authority validation |
| Hierarchical quota conservation | Mathematical analysis and concurrent tests |
| Elastic-bound preservation | Mathematical proof |
| Recovery-risk monotonicity | Analytical derivation |

### Bounded Verification

| Verification Outcome | Result |
|---|---:|
| Evaluated endpoint cases | 128,304 |
| Committed primary effects | 20,552 |
| Detected property violations | 0 |

### SMT Verification

| Verification Obligation | Expected | Observed |
|---|---|---|
| Certified resource and compensation preservation | UNSAT | UNSAT |
| Counterexample without realized-cost enforcement | SAT | SAT |
| Serialized shared-quota preservation | UNSAT | UNSAT |

### Adversarial Security Evaluation

| Outcome | Local-Scope Authorization | Certified Enforcement |
|---|---:|---:|
| Adversarial scenarios | 360 | 360 |
| Prohibited effects committed | 360 | **0** |
| Hard-state violations | 240 | **0** |
| Residual recovery obligations | 60 | **0** |

All 360 benign authorization controls also pass.

These findings concern the specified operational model
and evaluated attack scenarios. They do not constitute
complete verification of unrestricted implementation
behavior.

---

## Computational Scalability

The framework is evaluated across workflow horizons
ranging from 10 to 500 modeled actions.

### Final Public Release Measurements

| Workflow Horizon | Median AegisAI Execution Time |
|---:|---:|
| 10 | 2.252 ms |
| 20 | 4.627 ms |
| 50 | 6.856 ms |
| 100 | 12.172 ms |
| 200 | 22.143 ms |
| 500 | 65.291 ms |

The measurements correspond to the final standalone
public-release execution.

Execution times may vary across hardware platforms
and Google Colab runtime environments.

The reported measurements exclude external language-model
inference, network communication, and real-world
tool-execution latency.

### Analytical Complexity

For workflow horizon $T$, uncertainty-window size $W$,
mandatory-action count $M$, and compensation limit $K$,
the in-memory workflow complexity can be expressed as

$$
\mathcal{O}\left(
T(W+M+K+L)
\right)
$$

where $L$ represents serialization and authentication
costs associated with the relevant execution records.

Under bounded contract and descriptor sizes, fixed
mandatory-action counts, and fixed uncertainty and
compensation parameters, the complexity reduces to

$$
\mathcal{O}(T)
$$

For bounded-size delegation tokens, sequential
chain verification requires

$$
\mathcal{O}(D)
$$

where $D$ denotes the delegation-chain depth.

---

## Repository Structure

```text
AegisAI/
|
|-- AegisAI_Final_Public_Release.ipynb
|-- README.md
|-- requirements.txt
|-- LICENSE
|-- CITATION.cff
|-- .gitignore
```

### Main Research Notebook

`AegisAI_Final_Public_Release.ipynb`

The notebook provides the complete standalone research
pipeline, including:

- Environment configuration
- Operational state modeling
- Workload generation
- Baseline policy implementation
- Adaptive uncertainty estimation
- Certified effect authorization
- Recovery-sensitive admission
- Delegated authority enforcement
- Comparative experimental evaluation
- Adversarial security testing
- Optimization-based evaluation
- Parameter sensitivity analysis
- Computational scalability
- Formal and bounded verification
- Statistical analysis
- Publication-quality visualization
- Result archiving and integrity verification

No previous development notebook, historical result
archive, or externally supplied workload dataset is
required to reproduce the principal controlled experiments.

---

## Installation and Execution

### Prerequisites

- Python-compatible computational environment
- Google Colab
- Google Drive access
- Internet access for dependency installation
- Sufficient CPU memory and storage

A GPU is not required for the principal controlled
experimental evaluation.

### Software Dependencies

The principal implementation uses:

- NumPy
- Pandas
- SciPy
- Matplotlib
- Z3 Solver
- SQLite
- Python standard cryptographic and hashing libraries

The exact environment used during execution is recorded
in the generated reproducibility artifacts.

### Running with Google Colab

1. Download `AegisAI_Final_Public_Release.ipynb`.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook**.
4. Upload the downloaded notebook.
5. Review the environment and output-directory configuration.
6. Authorize Google Drive access when prompted.
7. Select **Runtime → Run all**.

The notebook automatically installs the required
dependencies, constructs experimental workloads, executes
the research pipeline, and generates result artifacts.

### Local Environment Preparation

The Python dependencies can also be installed using:

```bash
python -m pip install -r requirements.txt
```

Running outside Google Colab requires adapting the
Google Drive mounting and output-directory configuration.

### Output Directory

By default, the notebook generates results within a
configured Google Drive directory.

Users may modify the output path in the notebook's
environment configuration section.

Each execution uses a separate timestamped run directory
to preserve previous experimental results.

---

## Generated Artifacts

A complete execution automatically generates research
outputs following a structure similar to:

```text
Final_Public_Release/
|
|-- [RUN_ID]/
|   |
|   |-- experiments/
|   |-- publication/
|   |-- logs/
|   |-- environment.json
|   |-- implementation.json
|   |-- code_manifest.json
|   |-- requirements.txt
|   |-- manifest.json
|   |-- README.md
|
|-- AegisAI_Results_[RUN_ID].zip
|-- AegisAI_Run_Receipt_[RUN_ID].json
```

The generated artifacts include:

- Raw experimental records
- Aggregated performance tables
- Paired statistical comparisons
- Bootstrap confidence intervals
- Adversarial evaluation results
- SMT verification outcomes
- Bounded verification reports
- Computational scalability measurements
- Sensitivity analysis results
- Mechanism ablation results
- Publication-quality PNG figures
- Vector PDF figures
- LaTeX tables
- Software environment records
- Execution status reports
- SHA-256 integrity manifests

---

## Data and Code Availability

The experimental data, complete research implementation,
verification reports, statistical analyses, and
reproducibility artifacts are archived on Zenodo.

### Permanent Research Archive

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25077563.svg)](https://doi.org/10.5281/zenodo.25077563)

**DOI:** [10.5281/zenodo.25077563](https://doi.org/10.5281/zenodo.25077563)

**Archive URL:** https://doi.org/10.5281/zenodo.25077563

The archived research artifacts accompany the article:

> **Certified Adaptive Autonomy: Recovery-Aware Effect
> Authorization for AI Agents under Uncertainty**

The Zenodo archive provides persistent access to the
experimental evidence supporting the principal
controlled research findings.

---

## Reproducibility and Research Integrity

The standalone research pipeline is designed to support
transparent experimental reproduction.

The implementation provides:

- Deterministic workload-generation configurations
- Matched disturbance trajectories
- Controlled policy comparisons
- Contract-level statistical resampling
- Explicit verification conditions
- Recorded computational environments
- Implementation fingerprints
- File-level SHA-256 integrity checks
- Automated execution reports

The final public-release implementation identifier is:

```text
6f4a2d0820ac68aeeb0223cacf0e4bc20578cb583a2299ac6c5dc22b64bff5a1
```

Deterministic outcomes can be compared against the
archived research evidence.

Runtime-dependent measurements may differ across
computational environments.

Successful reproduction of the controlled experiments
does not constitute independent external replication.

---

## Research Scope and Limitations

The reported security properties are conditional on
the operational model and trusted enforcement
assumptions.

The framework does not claim:

- Universal security of arbitrary AI agents.
- Unconditional compensation success.
- Globally optimal online admission.
- Complete program-level formal verification.
- Distributed exactly-once execution.
- Production-level cryptographic assurance.
- Compliance with all external authorization standards.

The principal workloads are programmatically generated.

The evaluated MPC and adaptive admission comparators
are custom experimental implementations.

Certificate-state enforcement and hierarchical quota
accounting are evaluated as separate transactional
components.

Native external language-model benchmark validation
remains incomplete and is not presented as confirmatory
evidence of external security superiority.

---

## Future Research Directions

Future extensions of AegisAI include:

- Unified transactional effect and authority enforcement.
- Persistent recovery-resource reservation.
- Distributed multi-agent security coordination.
- Learning-based adaptive admission optimization.
- Mechanized implementation verification.
- Crash-consistent compensation management.
- Independent external workload validation.
- Native agent benchmark evaluation.
- Integration with real-world autonomous agent platforms.

---

## Citation

If you use the implementation or experimental artifacts
in your research, please cite the archived release.

```bibtex
@misc{aegisai2026,
  title        = {AegisAI: Certified Adaptive Autonomy ---
                  Source Code and Experimental Results},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25077563},
  url          = {https://doi.org/10.5281/zenodo.25077563}
}
```

Please use the complete citation metadata provided by
Zenodo, including the registered creators.

---

## Ethical Considerations

AegisAI is developed for defensive cybersecurity
research and trustworthy autonomous AI execution.

The adversarial experiments concern controlled
computational environments and modeled system effects.

The implementation is intended for academic research,
security evaluation, reproducibility, and the development
of independently enforceable safeguards.

---

## Funding

This research received no external funding.

## Conflict of Interest

The authors declare no conflicts of interest.

---

## License

Reuse and redistribution are subject to the license
provided in this repository and the applicable licenses
of third-party dependencies.

---

<div align="center">

### AegisAI

**Certified Execution · Adaptive Autonomy · Recovery-Aware Security**

[Research Archive](https://doi.org/10.5281/zenodo.25077563)

</div>

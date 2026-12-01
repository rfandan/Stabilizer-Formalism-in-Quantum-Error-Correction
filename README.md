# Stabilizers in Quantum Error Correction: Interactive Google Colab Curriculum

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An open-source, hands-on computational companion to the comprehensive treatise on the **Stabilizer Formalism in Quantum Error Correction**.

This repository bridges the gap between abstract group theory, symplectic geometry, and real-world fault-tolerant quantum hardware architectures. Each notebook runs **100% independently in Google Colab** with interactive parameter sliders (`ipywidgets`), native circuit diagrams, graph visualizations, and step-by-step commented code designed for beginners and researchers alike.

---

## 🛠️ The Modern QEC Stack

Every notebook runs independently with self-contained dependency installation:
- **`stim`**: High-speed Clifford simulation ($>10^6$ shots/sec) & space-time detector error models.
- **`pymatching`**: Minimum-Weight Perfect Matching (MWPM / Blossom V) decoding for topological surface codes.
- **`ldpc`**: Belief Propagation with Ordered Statistics Decoding (BP-OSD) for quantum LDPC codes.
- **`qutip`**: Continuous-variable Fock space dynamics and Wigner quasiprobability distributions for bosonic codes.
- **`qiskit` / `cirq`**: Gate-level circuit generation, unitary analysis, and small-code statevector manipulation.
- **`networkx` & `matplotlib`**: Tanner graphs, 2D/3D lattices, and interactive Bloch sphere projections.
- **`galois` & `scipy`**: Finite field $\mathbb{F}_2$ symplectic linear algebra and nullspace computations.

## 📖 Master Textbook
This computational repository accompanies the 14-chapter textbook:
- **[Download Complete Textbook (main.pdf)](main.pdf)** (3.0 MB, formatted with theorems, circuit figures, and solved problems)
- **[LaTeX Source (main.tex)](main.tex)**

---
---

## 📚 Complete Curriculum Roadmap (70 Interactive Notebooks)

The curriculum is structured into 4 progressive phases spanning all 14 chapters, with **5 dedicated interactive notebooks per chapter**:

### Phase I: Foundations, Group Algebra & Symplectic Phase Space

#### Chapter 1: Foundations, Noise & The Pauli Group
* [NB 1.1: The Pauli Group, Eigenvalues & Projective Measurements](notebooks/01_foundations/NB01_01_Pauli_Algebra_and_Projectors.ipynb) — Pauli matrices, spectral decomposition, interactive Bloch sphere widget, even anti-commutation law.
* **NB 1.2: The 3-Qubit Bit-Flip Repetition Code** — Encoding circuits, single bit-flip correction, syndrome lookup table.
* **NB 1.3: The 3-Qubit Phase-Flip Repetition Code** — Basis duality via Hadamard gates, phase-flip to bit-flip mapping.
* **NB 1.4: Continuous Error Discretization & Phase-Kickback** — Continuous $R_x(\theta)$ rotations, non-destructive parity measurement, and superposition preservation.
* **NB 1.5: Quantum Noise Channels & Dynamic Bloch Trajectories** — Depolarizing, dephasing, and amplitude damping Kraus channels with interactive $T_1/T_2$ decay plots.

#### Chapter 2: The Core Stabilizer Formalism & Engineering Stabilizers
* **NB 2.1: Vector Subspaces & Commuting Subgroup Projectors** — Formal definition of stabilizer codes, code space projector $\Pi = \frac{1}{2^k}\prod(I+S_i)$.
* **NB 2.2: Stabilizer State Synthesis from Scratch** — Algorithm generating Clifford preparation circuits from arbitrary commuting generators.
* **NB 2.3: Centralizer, Normalizer & Logical Operators** — Searching for $\bar{X}, \bar{Z} \in \mathcal{C}(\mathcal{S})\setminus\mathcal{S}$, anti-commutation relations.
* **NB 2.4: Transpiling Stabilizers into Hardware Unitaries** — Clifford group transpilation into physical gate primitives.
* **NB 2.5: Physical 2D Hardware Grid Mapping** — Planar qubit layouts, nearest-neighbor coupling graphs, and SWAP overhead.

#### Chapter 3: Quantum Error Detection, Syndromes, Knill-Laflamme & Code Bounds
* **NB 3.1: Non-Destructive Syndrome Extraction Cycles** — Ancilla-assisted parity circuits, data state non-disturbance proofs.
* **NB 3.2: The Knill-Laflamme Conditions Laboratory** — Exhaustive numerical test bench of $P E_a^\dagger E_b P = C_{ab} P$ across trial codes.
* **NB 3.3: Degenerate vs. Non-Degenerate Stabilizer Codes** — Syndrome collision physics and stabilizer-equivalent error classes.
* **NB 3.4: Quantum Code Bounds Explorer** — Interactive numerical tool for Singleton, Hamming, and Gilbert-Varshamov bounds.
* **NB 3.5: Classical vs. Quantum Syndrome Decoding Tables** — Coset leader identification and minimum-weight Pauli recovery.

#### Chapter 4: The Binary Symplectic Representation & Symplectic Algorithms
* **NB 4.1: Phase Space Mapping: Pauli Strings to $\mathbb{F}_2^{2n}$** — Binary vectorization $(x|z)$ and symplectic check matrices $H = [H_X \mid H_Z]$.
* **NB 4.2: The Symplectic Inner Product & Commutation Duality** — Matrix form of $\Lambda$, orthogonality over $\mathbb{F}_2$, and generator independence.
* **NB 4.3: Symplectic Gram-Schmidt Orthogonalization from Scratch** — Complete Python implementation of standard symplectic basis reduction.
* **NB 4.4: Canonical Form Reduction $[I \ A \ B \mid 0 \ C \ D]$** — Algorithmic transformation to canonical stabilizer tableau representation.
* **NB 4.5: Binary Linear Algebra with Galois Fields** — Fast rank, kernel, and dual space computations using `galois`.

---

### Phase II: Canonical Codes, Clifford Dynamics & Simulation

#### Chapter 5: Canonical Stabilizer Codes & The CSS Construction
* **NB 5.1: The Shor 9-Qubit Code Deep Dive** — Concatenation of bit- and phase-flip codes, correcting simultaneous $X$ and $Z$ errors.
* **NB 5.2: The CSS Construction Engine** — Classical Hamming dual pairs $C_1, C_2^\perp$ satisfying $H_X H_Z^T = 0 \pmod 2$.
* **NB 5.3: The Steane $[[7, 1, 3]]$ Color Code** — Fano plane geometry, weight-4 checks, and transversal Clifford gates.
* **NB 5.4: The Perfect 5-Qubit Non-CSS Code $[[5, 1, 3]]$** — Cyclic check generators, maximum distance in minimal qubit footprint.
* **NB 5.5: Weight-3 vs. Weight-4 Check Topologies** — Hyperbolic color code projections and triangular tile schedules.

#### Chapter 6: Stabilizer Dynamics, Clifford Circuits & The Gottesman-Knill Theorem
* **NB 6.1: Aaronson-Gottesman Stabilizer Tableau Simulator** — $2n \times (2n+1)$ tableau engine written in pure NumPy.
* **NB 6.2: Clifford Transformations ($H, S, \text{CNOT}$) & Row Operations** — Matrix conjugate actions and phase bit tracking.
* **NB 6.3: High-Speed Simulation with Stim** — Transitioning to Stim, million-shot benchmarking, and Pauli frame tracking.
* **NB 6.4: The Hook Error Hazard** — Simulating ancilla backaction spreading single faults into multi-qubit data errors.
* **NB 6.5: Fault-Tolerant Syndrome Extraction** — Shor verification cat states vs. 1-flag qubit circuits.

---

### Phase III: Topological Codes, Surface Codes & Lattice Surgery

#### Chapter 7: Topological Order, Star & Plaquette Hamiltonians & The Toric Code
* **NB 7.1: The Toric Code Periodic Lattice** — Building 2D torus manifolds with NetworkX and dual lattices.
* **NB 7.2: Star ($A_v$) and Plaquette ($B_p$) Stabilizers** — Commutation by 2-edge geometric overlap and vertex/face duality.
* **NB 7.3: 4-Fold Topological Ground State Degeneracy** — Homology cycles, non-contractible loops, and 2 encoded logical qubits ($k=2$).
* **NB 7.4: Anyon Strings, Defect Creation & Propagation** — Simulating electric ($e$) and magnetic ($m$) quasiparticle chains.
* **NB 7.5: Topological Anyon Braiding** — Computing the semionic $-1$ phase by winding an $e$-particle around an $m$-particle.

#### Chapter 8: Planar & Rotated Surface Codes on Hardware Grids
* **NB 8.1: Planar Unrotated Surface Codes** — Rough $Z$-boundaries and smooth $X$-boundaries as anyon condensing mirrors.
* **NB 8.2: Rotated Surface-17 ($d=3$) and Surface-49 ($d=5$)** — Qubit footprint optimization saving 50% physical qubits.
* **NB 8.3: The Synchronized NWES CNOT Hardware Schedule** — North-West-East-South order and avoiding diagonal hook errors.
* **NB 8.4: The XZZX Surface Code under Biased Noise** — Tailoring check orientations for asymmetric dephasing channels.
* **NB 8.5: Coupler Crosstalk & Transmon Unit Cell Modeling** — Residual $ZZ$-coupling and parasitic measurement crosstalk.

#### Chapter 9: Surface Code Lattice Surgery, Patch Merging & Gate Teleportation
* **NB 9.1: Setting up Multi-Patch Planar Layouts** — Independent distance-$d$ data patches and ancilla routing corridors.
* **NB 9.2: The $Z$-Merge and $Z$-Split Protocol** — Boundary stabilizer activation and joint $\bar{Z}_1 \bar{Z}_2$ parity readout.
* **NB 9.3: The $X$-Merge and $X$-Split Protocol** — Dual boundary merging for joint $\bar{X}_1 \bar{X}_2$ measurements.
* **NB 9.4: Fault-Tolerant Logical CNOT via Teleportation** — Full multi-cycle lattice surgery compilation for non-local gates.
* **NB 9.5: Topological Twist Defects & Dislocation Lines** — Encoding logical qubits in Majorana-like lattice dislocations.

---

### Phase IV: Decoders, Fault Tolerance & Modern Frontiers

#### Chapter 10: Fault-Tolerant Quantum Computation & Magic State Distillation
* **NB 10.1: The Eastin-Knill Theorem in Action** — Numerical demonstration of non-universality of transversal gates.
* **NB 10.2: Transversal Gates Across Code Families** — 2D CSS transversal Clifford vs. 3D Reed-Muller transversal $T$.
* **NB 10.3: Bravyi-Kitaev 15-to-1 Magic State Distillation** — Transforming 15 noisy raw states into an ultra-pure magic state with $\mathcal{O}(\epsilon^3)$ error.
* **NB 10.4: Magic State Injection & Non-Clifford Gate Teleportation** — Synthesizing fault-tolerant $T$-gates and Toffoli gates.
* **NB 10.5: Gauge Fixing & Code Switching** — Dynamic gauge switching between 2D and 3D Color codes.

#### Chapter 11: Space-Time Detector Graphs, Modern Decoders & Threshold Scaling
* **NB 11.1: Space-Time Detector Error Models (DEM)** — Extracting 3D fault graphs from multi-round noisy syndrome circuits in Stim.
* **NB 11.2: Minimum-Weight Perfect Matching (MWPM) with PyMatching** — Decoding 3D defect volumes using Blossom V.
* **NB 11.3: The Union-Find (UF) Decoder** — Cluster-growth, Disjoint-Set Union (DSU) merging, and forest peeling algorithms.
* **NB 11.4: Comparative Decoder Benchmarking** — Runtime scaling ($\mathcal{O}(n^3)$ vs $\mathcal{O}(n\alpha(n))$) vs. logical error suppression.
* **NB 11.5: Monte Carlo Threshold Scaling with Sinter** — Simulating and plotting the $\sim 1\%$ physical error threshold crossing.

#### Chapter 12: Subsystem Stabilizer Codes & Floquet Honeycomb Codes
* **NB 12.1: The Bacon-Shor Subsystem Code** — Weight-2 gauge checks $X_i X_j$ and $Z_i Z_j$ reconstructing 4-body stabilizers.
* **NB 12.2: Gauge Fixing & Backaction Shock Absorbers** — Freezing gauge degrees of freedom into active stabilizers.
* **NB 12.3: 3D Gauge Color Code on a Tetrahedron** — Exploiting gauge fixing for single-shot transversal $T$-gates.
* **NB 12.4: The Hastings-Haah Floquet Honeycomb Code** — Hexagonal lattice with 3-round dynamic 2-body measurement schedules.
* **NB 12.5: Instantaneous Stabilizer Groups (ISG) & Boundary Floquet Geometries** — Tracking dynamical state evolution without static stabilizers.

#### Chapter 13: Quantum LDPC Codes: Tanner Graphs, Bivariate Bicycles & BP-OSD
* **NB 13.1: Tanner Graphs, Graph Girth & The BPT Bound** — Bipartite graph representations, 4-cycle avoidance, and 2D spatial limits.
* **NB 13.2: Lifted Product Codes Architecture** — Constructing high-rate quantum codes from classical seed Tanner graphs.
* **NB 13.3: Gross Bivariate Bicycle $[[144, 12, 12]]$ Code** — Group ring algebra over $\mathbb{C}_{12} \times \mathbb{C}_6$ and check matrix generation.
* **NB 13.4: Belief Propagation + Ordered Statistics Decoding (BP-OSD)** — Decoding qLDPC codes in Python with `ldpc`.
* **NB 13.5: 3D Packaging & Routing Architecture** — Through-Silicon Vias (TSVs) and Indium bump interconnects for non-local wiring.

#### Chapter 14: Continuous-Variable Bosonic Codes & Hardware Platforms
* **NB 14.1: Infinite-Dimensional Fock Spaces & Phase Space in QuTiP** — Harmonic oscillator states, annihilation operators, and quadrature displacement.
* **NB 14.2: Schrödinger Cat Codes & Wigner Distributions** — Even/odd cat superposition states, photon-number parity, and quantum interference.
* **NB 14.3: Driven-Dissipative Kerr-Cat Qubits** — Kerr non-linear Hamiltonian simulation, exponential bit-flip suppression, and biased noise.
* **NB 14.4: Gottesman-Kitaev-Preskill (GKP) Grid States** — Modular phase-space displacement stabilizers $S_q, S_p$ and Voronoi cells.
* **NB 14.5: GKP Error Recovery Simulation** — Correcting continuous Gaussian displacement drift and cavity loss.

---

## 🚀 How to Run in Google Colab

1. Click on any notebook link in the catalog above.
2. In Google Colab, click the **"Open In Colab"** badge at the top of the notebook.
3. Run the first cell to automatically install required dependencies:
   ```python
   !pip install -q stim pymatching sinter ldpc qutip galois qiskit networkx matplotlib ipywidgets
   ```
4. Step through the markdown explanations, adjust the interactive parameter sliders, and complete the hands-on verification challenges!

---

## 📜 Standard Notebook Architecture

Every notebook follows a 6-part pedagogical structure:
1. **Title & Colab Launch Badge:** Quick one-click execution in Google Cloud.
2. **First-Principles Theory & Equations:** LaTeX mathematical definitions, analogies, and geometric intuition.
3. **Annotated Reference Implementation:** Clean, beginner-friendly Python code with line-by-line comments.
4. **Interactive Parameter Explorer:** Dynamic sliders (`ipywidgets`) for real-time visualization of probabilities, noise rates, and state trajectories.
5. **Circuit & Graph Visualizations:** Native circuit renderings, Tanner graphs, or 3D phase-space plots.
6. **Active-Learning Challenges with Verification:** Self-contained exercises with automated test assertions.

---

## 🤝 Contributing & License
Contributions, issue reports, and pull requests are welcome!  
This project is licensed under the [MIT License](LICENSE).

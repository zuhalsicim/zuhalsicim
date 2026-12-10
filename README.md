<p align="center">
  <a href="https://zuhalsicimkaradavut.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
      <img alt="Zuhal Karadavut: Scientific Computing, Numerical Solvers, Formal Verification" src="./assets/hero-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://zuhalsicimkaradavut.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/site-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/site-light.svg"><img alt="zuhalsicimkaradavut.com" src="./assets/links/site-light.svg" height="25"></picture></a>
  <a href="https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/cv-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/cv-light.svg"><img alt="CV (EN)" src="./assets/links/cv-light.svg" height="25"></picture></a>
  <a href="https://huggingface.co/ZuhalSicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/hf-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/hf-light.svg"><img alt="Hugging Face" src="./assets/links/hf-light.svg" height="25"></picture></a>
  <a href="https://x.com/zuhalsicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/x-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/x-light.svg"><img alt="@zuhalsicim on X" src="./assets/links/x-light.svg" height="25"></picture></a>
  <a href="https://bsky.app/profile/zuhalsicimkaradavut.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/bluesky-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/bluesky-light.svg"><img alt="Bluesky" src="./assets/links/bluesky-light.svg" height="25"></picture></a>
  <a href="https://www.linkedin.com/in/zuhal-sicim-70908b167"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/linkedin-light.svg"><img alt="LinkedIn" src="./assets/links/linkedin-light.svg" height="25"></picture></a>
  <a href="https://orcid.org/0009-0008-0228-3282"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/orcid-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/orcid-light.svg"><img alt="ORCID" src="./assets/links/orcid-light.svg" height="25"></picture></a>
  <a href="https://pypi.org/user/zuhalsicim/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/pypi-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/pypi-light.svg"><img alt="PyPI" src="./assets/links/pypi-light.svg" height="25"></picture></a>
  <a href="https://github.com/marketplace/actions/sciml-precision-audit-gate"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/marketplace-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/marketplace-light.svg"><img alt="GitHub Marketplace" src="./assets/links/marketplace-light.svg" height="25"></picture></a>
</p>

> I am a computer scientist and software engineer in Germany. I like problems with elegant solutions, and I have always liked physics, science, and formal reasoning. I want my work to actually matter for people. When I am not working, I spend time with cinema, art, and good deduction puzzles. I care a lot about working with kind, thoughtful people who respect good ideas and take the work seriously.

<table>
<tr>
<td valign="top" width="56%">

#### AI for Science & Numerical Reliability

- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** ([DOI](https://doi.org/10.5281/zenodo.24893080)) · **[WebGPU wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/)**<br>
  Built a 2D lattice-Boltzmann fluid solver on NVIDIA Warp and WebGPU, validated against the Schaefer and Turek cylinder benchmark, to score aerodynamic shape generation and measure sub-cell grid discretization effects.
- **[mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils)** ([DOI](https://doi.org/10.5281/zenodo.24948705)) · **[warp-mixed-precision](https://github.com/zuhalsicim/warp-mixed-precision)**<br>
  Isolated a floating-point failure mode in a climate stencil where float32 precision silently dropped most small state updates, and restored float64 accuracy with fixed-step iterative refinement in NVIDIA Warp Krylov solves.
- **[cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate)** ([DOI](https://doi.org/10.5281/zenodo.24948715)) · **[dynamics-release-gate](https://github.com/zuhalsicim/dynamics-release-gate)** (v1.1.0) · **[inverse-uq-bench](https://github.com/zuhalsicim/inverse-uq-bench)**<br>
  Built a neural thermal surrogate with a physics gate that catches quantized models breaking conservation laws after standard error metrics pass, a symplectic vs RK4 energy-drift diagnostic and browser power-grid simulator, and a C++20 2D FEM, Zernike wavefront, and conformal uncertainty bench.
- **[sciml-precision-audit](https://github.com/zuhalsicim/sciml-precision-audit)** ([DOI](https://doi.org/10.5281/zenodo.24952426)) · **[5-domain preprint](https://doi.org/10.5281/zenodo.24952062)** · **[SciML Precision Workbench](https://huggingface.co/spaces/ZuhalSicim/sciml-precision-workbench)**<br>
  PyTorch numerical invariant auditing, layer-group quantization attribution, and selective fp32 guards across five scientific ML domains.

#### Formal-Grounding & Database Soundness

- **[Scientia Finita](https://scientia-finita.github.io)** ([DOI](https://doi.org/10.5281/zenodo.24733979)) · **[GitHub org](https://github.com/Scientia-finita)**<br>
  Paired constructive Lean 4 proofs with a bit-parallel Rust engine and WebGPU renderer for a discrete dynamical system.
- **[prob-consistency-guard](https://github.com/zuhalsicim/prob-consistency-guard)** · **[clawvm-lean4-audit](https://github.com/zuhalsicim/clawvm-lean4-audit)** ([mpi-dsg/clawvm#1](https://github.com/mpi-dsg/clawvm/pull/1))<br>
  Paired a constructive Lean 4 proof kernel with a zero-unsafe 128-bit exact rational Rust propagator to verify modular probabilistic consistency without floating-point drift, and formalized ClawVM's three-phase writeback and Phase-2 selector invariants in 10 constructive Lean 4 theorems alongside 2,400 differential trials.
- **[when-tests-pass](https://github.com/zuhalsicim/when-tests-pass)** · **[Interactive WASM Mysteries](https://zuhalsicimkaradavut.com/when-tests-pass/)**<br>
  Eight interactive deduction mysteries in safe Rust + WebAssembly from real scientific solvers, query engines, medical-imaging pipelines, and multi-tenant databases where CI stayed green while core invariants broke.
- **[sql-rewrite-scorecard](https://github.com/zuhalsicim/sql-rewrite-scorecard)** ([DOI](https://doi.org/10.5281/zenodo.24952532)) · **[lean4-sql-rewrite-guard](https://github.com/zuhalsicim/lean4-sql-rewrite-guard)** · **[dist-sciml-lab](https://github.com/zuhalsicim/dist-sciml-lab)**<br>
  Machine-checked SQL rewrite rules in Lean 4 under Kleene three-valued logic with a schema-grounded validator, alongside 2-rank PyTorch DDP, 4-device JAX SPMD sharding, Dask, MLflow, a race-checked Go worker pool, and validated Terraform IaC.

#### Computational Biology, Imaging & Security-by-Design

- **[mol-equivariant-pipeline](https://github.com/zuhalsicim/mol-equivariant-pipeline)** · **[esm2-precision-audit](https://github.com/zuhalsicim/esm2-precision-audit)** (v1.1.0, [DOI](https://doi.org/10.5281/zenodo.24952003)) · **[verified-bio-ledger](https://github.com/zuhalsicim/verified-bio-ledger)** · **[Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL)**<br>
  72 RDKit 3D conformers with an E(3)-equivariant GNN and AnnData/Snakemake single-cell QC, Meta ESM-2 precision audit with a protein geometry audit gate, Kani-verified Rust + Z3 SMT + Biopython/gRPC/Parquet/DuckDB pipeline, and a B.Sc. thesis on clinical queries over MIMIC-IV.
- **[geo-med-vision](https://github.com/zuhalsicim/geo-med-vision)** · **[differentiable-optics](https://github.com/zuhalsicim/differentiable-optics)** ([DOI](https://doi.org/10.5281/zenodo.24948713)) · **[sparse-tomography-lab](https://github.com/zuhalsicim/sparse-tomography-lab)** (v1.1.0, [DOI](https://doi.org/10.5281/zenodo.24948707)) · **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** (v1.1.0)<br>
  Bit-exact DICOM/NIfTI/SimpleITK 3D registration, OpenCV calibration, sparse LM bundle adjustment, and ICP; JAX wave-optics and sparse-angle tomography with a forward-model sinogram residual gate and thin-SVD null-space audit; dual-layer PostgreSQL row-level security isolation with a Postgres RLS migration guard and Keycloak JWKS rotation.

</td>
<td valign="top" width="44%">

#### Upstream Open Source (9 Merged, 2 Approved, 42 Open)

- [scipy/scipy#26906](https://github.com/scipy/scipy/pull/26906) *(merged)*<br>
  Fixed a long-standing `odeint` integrator crash when `t` is empty and `full_output=True`.
- [tum-pbs/PhiFlow#219](https://github.com/tum-pbs/PhiFlow/pull/219) *(merged)*<br>
  Fixed an RK4 stage-4 bug in `fluid.incompressible_rk4` to restore 4th-order temporal convergence.
- [proximafusion/raytrax#110](https://github.com/proximafusion/raytrax/pull/110) *(merged)*<br>
  Prevented Bessel power-series blowup in `jv_jax` and `jv_series_q` at large plasma ray-tracing arguments.
- [ecmwf/earthkit-data#1247](https://github.com/ecmwf/earthkit-data/pull/1247) *(merged)*<br>
  Mapped Mercator true-scale latitude keyword arguments cleanly for Cartopy projections.
- [instadeepai/e3j#14](https://github.com/instadeepai/e3j/pull/14) *(merged)*<br>
  Added arbitrary batch-dimension support in spherical `Harmonics`/JVP and fixed `safe_norm`/`safe_abs` edge cases.
- [inducer/pyopencl#947](https://github.com/inducer/pyopencl/pull/947) *(merged)*<br>
  Added exact token-matched `Platform.has_extension` and `Device.has_extension` helpers to avoid substring collisions.
- [solver-benchmark#691](https://github.com/open-energy-transition/solver-benchmark/pull/691) *(merged)*<br>
  Filtered legacy reference rows that leaked into solver variability checks.
- [ClickHouse/mcp-clickhouse#275](https://github.com/ClickHouse/mcp-clickhouse/pull/275) *(merged)*<br>
  Added FastMCP Keycloak OAuth environment loading with regression tests.
- [SonarSource/sonar-scanner-cargo#83](https://github.com/SonarSource/sonar-scanner-cargo/pull/83) *(approved)*<br>
  Hardened archive extraction against leaf-symlink overwrites and entry-order symlink escape chains.
- *Active in review:* [slint-ui/slint#15457](https://github.com/slint-ui/slint/pull/15457), [brightbandtech/ExtremeWeatherBench#448](https://github.com/brightbandtech/ExtremeWeatherBench/pull/448), [scipy/scipy#27114](https://github.com/scipy/scipy/pull/27114), [rerun-io/rerun#13068](https://github.com/rerun-io/rerun/pull/13068), [mpi-dsg/clawvm#1](https://github.com/mpi-dsg/clawvm/pull/1) *(invited)*, [apache/datafusion#28195](https://github.com/apache/datafusion/pull/28195), [Project-MONAI/MONAI#9369](https://github.com/Project-MONAI/MONAI/pull/9369), [proximafusion/raytrax#118](https://github.com/proximafusion/raytrax/pull/118), [ismrmrd/ismrmrd-python#102](https://github.com/ismrmrd/ismrmrd-python/pull/102), [python/cpython#163371](https://github.com/python/cpython/pull/163371), [Qiskit/qiskit#17750](https://github.com/Qiskit/qiskit/pull/17750) & [#17753](https://github.com/Qiskit/qiskit/pull/17753), [jax-ml/jax#43265](https://github.com/jax-ml/jax/pull/43265), [NVIDIA/warp#2485](https://github.com/NVIDIA/warp/pull/2485)/[#2504](https://github.com/NVIDIA/warp/pull/2504)/[#2527](https://github.com/NVIDIA/warp/pull/2527), [patrick-kidger/diffrax#811](https://github.com/patrick-kidger/diffrax/pull/811), and [leanprover-community/mathlib4#47065](https://github.com/leanprover-community/mathlib4/pull/47065).

#### Reusable Tools (PyPI, MCP Registry & GitHub Marketplace)

**GitHub Marketplace Actions (7 live)**
- [SciML Precision Audit Gate](https://github.com/marketplace/actions/sciml-precision-audit-gate): Checks quantized scientific ML surrogates against physical invariants.
- [SQL 3VL Rewrite Guard](https://github.com/marketplace/actions/sql-3vl-rewrite-guard): Guards SQL rewrites with Lean 4 three-valued logic proofs and schema checks.
- [Float Underflow Audit Gate](https://github.com/marketplace/actions/float-underflow-audit-gate): Flags float32 rounding loss when small updates sit on a large background offset.
- [Release Gate for Model Evals](https://github.com/marketplace/actions/release-gate-for-model-evals): Runs calibrated three-state release gates using exact paired sign tests.
- [Physics Conservation Audit Gate](https://github.com/marketplace/actions/physics-conservation-audit-gate): Blocks quantized thermal surrogates that pass error thresholds while violating physical conservation laws.
- [Protein Geometry Audit Gate](https://github.com/marketplace/actions/protein-geometry-audit-gate): Checks protein language model precision regimes against long-range contact maps and mutation rankings.
- [Postgres RLS Migration Guard](https://github.com/marketplace/actions/postgres-rls-migration-guard): Audits PostgreSQL migration SQL to verify row-level security policies and tenant isolation.

**PyPI Packages ([5 live](https://pypi.org/user/zuhalsicim/))**
- [`sciml-precision-audit`](https://pypi.org/project/sciml-precision-audit/): Numerical invariant auditing, layer-group attribution, and selective fp32 guards.
- [`sim-tools-mcp`](https://pypi.org/project/sim-tools-mcp/): Physics-gated MCP server for a thermal solver and surrogate ([MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=sim-tools-mcp)).
- [`how-many-questions`](https://pypi.org/project/how-many-questions/): Exact sign-test sample-size and power calculator for paired evaluations.
- [`table-aware-chunking`](https://pypi.org/project/table-aware-chunking/): Structure-preserving document chunker that keeps tables whole in retrieval pipelines.
- [`resumable-eval`](https://pypi.org/project/resumable-eval/): Fault-tolerant Temporal evaluation workflow with retries, fallback routing, and strict budgets.

#### Interactive Labs & Writing

- [When Tests Pass](https://zuhalsicimkaradavut.com/when-tests-pass/) · [Skills & Proof Atlas](https://zuhalsicimkaradavut.com/skills/) · [SciML Precision Workbench](https://huggingface.co/spaces/ZuhalSicim/sciml-precision-workbench) · [Tunnel-Taught WebGPU](https://zuhalsicimkaradavut.com/tunnel-taught/) · [Dynamics Release Gate (RK4)](https://zuhalsicimkaradavut.com/dynamics-release-gate/) · [Float32 Microscope](https://zuhalsicimkaradavut.com/float32/) · [SQL 3VL Sandbox](https://zuhalsicimkaradavut.com/sql-null/) · [Sparse Tomography Lab](https://huggingface.co/spaces/ZuhalSicim/sparse-tomography-lab)
- Full write-ups and provenance links at [zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com) · [DEV.to](https://dev.to/zuhalsicim) · [Medium](https://medium.com/@sicimzuhal)

</td>
</tr>
</table>

### Technical Stack & Proofs

Interactive index with 72 technologies linking every technical skill directly to merged PRs, Zenodo DOIs, live simulators, and production systems: **[zuhalsicimkaradavut.com/skills](https://zuhalsicimkaradavut.com/skills/)**

<p>
  <b>Languages:</b><br>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="SQL" src="https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Rust / Kani" src="https://img.shields.io/badge/Rust%20%2F%20Kani-000000?style=flat&logo=rust&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="C++20 / CMake" src="https://img.shields.io/badge/C%2B%2B20%20%2F%20CMake-00599C?style=flat&logo=cplusplus&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Lean 4 / Z3" src="https://img.shields.io/badge/Lean%204%20%2F%20Z3-4F46E5?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="CUDA" src="https://img.shields.io/badge/CUDA-76B900?style=flat&logo=nvidia&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Java" src="https://img.shields.io/badge/Java-EA580C?style=flat&logo=openjdk&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Linux / Bash" src="https://img.shields.io/badge/Linux%20%2F%20Bash-475569?style=flat&logo=linux&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="MATLAB" src="https://img.shields.io/badge/MATLAB-D97706?style=flat&logoColor=white"></a>
</p>

<p>
  <b>AI for Science, Simulation &amp; Computational Biology:</b><br>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="SciPy" src="https://img.shields.io/badge/SciPy-0C55A5?style=flat&logo=scipy&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="PyTorch / PINN" src="https://img.shields.io/badge/PyTorch%20%2F%20PINN-EE4C2C?style=flat&logo=pytorch&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="JAX" src="https://img.shields.io/badge/JAX-5E97F6?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="scikit-learn / UQ" src="https://img.shields.io/badge/scikit--learn%20%2F%20UQ-F7931E?style=flat&logo=scikitlearn&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="ONNX Runtime" src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat&logo=onnx&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="FEM / Zernike" src="https://img.shields.io/badge/FEM%20%2F%20Zernike-2563EB?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenMP / Slurm" src="https://img.shields.io/badge/OpenMP%20%2F%20Slurm-0D9488?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="NVIDIA Warp" src="https://img.shields.io/badge/NVIDIA%20Warp-76B900?style=flat&logo=nvidia&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="WebGPU" src="https://img.shields.io/badge/WebGPU-005A9C?style=flat&logo=webgpu&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenCL" src="https://img.shields.io/badge/OpenCL-005A9C?style=flat&logo=opencl&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="xarray / NetCDF4 / Zarr / HDF5" src="https://img.shields.io/badge/xarray%20%2F%20NetCDF4%20%2F%20Zarr-0284C7?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Biopython / FASTA" src="https://img.shields.io/badge/Biopython%20%2F%20FASTA-059669?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="RDKit / EGNN" src="https://img.shields.io/badge/RDKit%20%2F%20EGNN-059669?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Snakemake / AnnData" src="https://img.shields.io/badge/Snakemake%20%2F%20AnnData-16A34A?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="DICOM / NIfTI / SimpleITK" src="https://img.shields.io/badge/DICOM%20%2F%20NIfTI%20%2F%20ITK-0284C7?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenCV / 3D Vision" src="https://img.shields.io/badge/OpenCV%20%2F%203D%20Vision-5C3EE8?style=flat&logo=opencv&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Dask / DDP" src="https://img.shields.io/badge/Dask%20%2F%20DDP-D97706?style=flat&logo=dask&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Pandas" src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Signal Processing / FFT" src="https://img.shields.io/badge/Signal%20Processing%20%2F%20FFT-0284C7?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="RL / GRPO" src="https://img.shields.io/badge/RL%20%2F%20GRPO-16A34A?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Qiskit" src="https://img.shields.io/badge/Qiskit-6929C4?style=flat&logo=qiskit&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="PennyLane" src="https://img.shields.io/badge/PennyLane-6929C4?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="MIMIC-IV Clinical" src="https://img.shields.io/badge/MIMIC--IV%20Clinical-0891B2?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="LaTeX / Zenodo" src="https://img.shields.io/badge/LaTeX%20%2F%20Zenodo-008080?style=flat&logo=latex&logoColor=white"></a>
</p>

<p>
  <b>Databases, Formal Grounding &amp; Backend:</b><br>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="PostgreSQL + RLS" src="https://img.shields.io/badge/PostgreSQL%20%2B%20RLS-336791?style=flat&logo=postgresql&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="DuckDB" src="https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Parquet / Arrow" src="https://img.shields.io/badge/Parquet%20%2F%20Arrow-0284C7?style=flat&logo=apacheparquet&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-FFCC01?style=flat&logo=clickhouse&logoColor=black"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenSearch" src="https://img.shields.io/badge/OpenSearch-005EB8?style=flat&logo=opensearch&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="gRPC / Protobuf" src="https://img.shields.io/badge/gRPC%20%2F%20Protobuf-0F766E?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Pydantic" src="https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Data Pipelines / ETL" src="https://img.shields.io/badge/Data%20Pipelines%20%2F%20ETL-0891B2?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Model Context Protocol" src="https://img.shields.io/badge/MCP-0F766E?style=flat&logoColor=white"></a>
</p>

<p>
  <b>Cloud, Containers, Security &amp; Web:</b><br>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenShift" src="https://img.shields.io/badge/OpenShift-EE0000?style=flat&logo=redhatopenshift&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Helm" src="https://img.shields.io/badge/Helm-0F1689?style=flat&logo=helm&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Temporal" src="https://img.shields.io/badge/Temporal-6366F1?style=flat&logo=temporal&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Airflow" src="https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="MLflow" src="https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="OpenTelemetry / Prometheus" src="https://img.shields.io/badge/OpenTelemetry%20%2F%20Prometheus-425CC7?style=flat&logo=opentelemetry&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Keycloak / OIDC" src="https://img.shields.io/badge/Keycloak%20%2F%20OIDC-B91C1C?style=flat&logo=keycloak&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Static Analysis / AST" src="https://img.shields.io/badge/Static%20Analysis%20%2F%20AST-7C3AED?style=flat&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="React 19" src="https://img.shields.io/badge/React%2019-087EA4?style=flat&logo=react&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white"></a>
  <a href="https://zuhalsicimkaradavut.com/skills/"><img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white"></a>
</p>

<details>
<summary><b>Open upstream PRs in review (42 open, 2 approved) &amp; full repository archive</b></summary>

#### Open upstream PRs
- [slint-ui/slint#15457](https://github.com/slint-ui/slint/pull/15457): remove unused embedded assets during Slint LLR optimization and remap surviving `EmbeddedResourcesIdx` references across Rust, C++, and interpreter resources
- [brightbandtech/ExtremeWeatherBench#448](https://github.com/brightbandtech/ExtremeWeatherBench/pull/448): fix Bolton (1980) dewpoint temperature derivation from relative humidity in `CravenBrooksSignificantSevere` and prioritize `specific_humidity` over `relative_humidity`
- [scipy/scipy#27114](https://github.com/scipy/scipy/pull/27114): preserve double-precision convergence in `optimize.minimize(method='trust-constr')` near minima with nonzero objective values
- [rerun-io/rerun#13068](https://github.com/rerun-io/rerun/pull/13068): avoid retaining already-superseded static chunks in Rust `ChunkStore`
- [mpi-dsg/clawvm#1](https://github.com/mpi-dsg/clawvm/pull/1): invited PR fixing four runtime boundary invariants in `clawvm_runtime` (commit-time version/policy re-validation, pin/dirty-bit handling, and Phase-2 frontier selection)
- [apache/datafusion#28195](https://github.com/apache/datafusion/pull/28195): prevent Rust `TopK` dynamic filter from dropping signed-zero float rows across batches
- [Project-MONAI/MONAI#9369](https://github.com/Project-MONAI/MONAI/pull/9369): guard low-variance windows in `LocalNormalizedCrossCorrelationLoss` against float32 cancellation on offset CT backgrounds
- [proximafusion/raytrax#118](https://github.com/proximafusion/raytrax/pull/118): keep Shkarofsky plasma dispersion functions and JAX gradients finite at `alpha_s = 0`
- [ismrmrd/ismrmrd-python#102](https://github.com/ismrmrd/ismrmrd-python/pull/102): fix `ProtocolDeserializer` short reads on chunked streams and 0D ndarray deserialization
- [python/cpython#163371](https://github.com/python/cpython/pull/163371): prevent `OverflowError` on far-from-data inputs in `statistics.kde` `logistic` and `sigmoid` kernels and eliminate left-tail catastrophic cancellation in the `logistic` CDF
- [NVIDIA/warp#2485](https://github.com/NVIDIA/warp/pull/2485), [#2504](https://github.com/NVIDIA/warp/pull/2504) & [#2527](https://github.com/NVIDIA/warp/pull/2527): CUDA graph-capturable fixed-step iterative refinement in `KrylovSolve`, direct `u`-suffixed `wp::uint32` literal codegen, and CUDA APIC capture recording for `Mesh.refit()` / `Mesh.points` / `Mesh.velocities`
- [jax-ml/jax#43265](https://github.com/jax-ml/jax/pull/43265): fix `jax.scipy.special.sph_harm_y` cancellation and pole gradients
- [patrick-kidger/diffrax#811](https://github.com/patrick-kidger/diffrax/pull/811): snap `ClipStepSizeController` steps ending within a few ULP of `step_ts` or `prevbefore(jump_ts)` onto the target to prevent sliver steps
- [Qiskit/qiskit#17750](https://github.com/Qiskit/qiskit/pull/17750) & [#17753](https://github.com/Qiskit/qiskit/pull/17753): run `InverseCancellation` in level 2 and 3 optimization loops and before `generate_unroll_3q` in `DefaultInitPassManager`
- [tum-pbs/PhiFlow#222](https://github.com/tum-pbs/PhiFlow/pull/222) & [#223](https://github.com/tum-pbs/PhiFlow/pull/223): physical grid spacing `field.dx` in `diffuse.fourier`, and fixing order-6 implicit finite differences (`laplace` and `spatial_gradient`)
- [tum-pbs/AeroTransformer#1](https://github.com/tum-pbs/AeroTransformer/pull/1): fix ADflow `min_totalRes` column index, `cal_loss` channel-axis slicing, and missing `folder` prefix in `surface_output=False` paths
- [leanprover-community/mathlib4#47065](https://github.com/leanprover-community/mathlib4/pull/47065): generalize `Differentiable*.div` and `div_const` in `Analysis/Calculus`
- [instadeepai/winnow#318](https://github.com/instadeepai/winnow/pull/318): verify precursor m/z agreement after joining mzTab PSMs to spectra so regenerated or reordered MGF files cannot silently corrupt scores
- [juannat7/tipbox#26](https://github.com/juannat7/tipbox/pull/26) & [kausable/CausalDynamics#7](https://github.com/kausable/CausalDynamics/pull/7): Ritchie 2023 3-bus power-grid rate-induced tipping model and `solve_random_systems` model-selection fix
- [mistralai/mistral-common#529](https://github.com/mistralai/mistral-common/pull/529): preserve source soundfile encoding subtype on `Audio` and OpenAI audio converters so `PCM_24` WAVs are not silently truncated to `PCM_16`
- [bmw-software-engineering/trlc#322](https://github.com/bmw-software-engineering/trlc/pull/322): add `non_optional_recursion` linter check
- [tutao/oxmsg#11](https://github.com/tutao/oxmsg/pull/11): add `.createdOn()` and `.modifiedOn()` setters on `Email` and omit `PR_CLIENT_SUBMIT_TIME` on `MSGFLAG_UNSENT` drafts
- [SonarSource/sonar-scanner-cargo#83](https://github.com/SonarSource/sonar-scanner-cargo/pull/83): harden archive extraction against leaf-symlink overwrites and entry-order symlink escape chains (approved)
- [daisytuner/docc#1314](https://github.com/daisytuner/docc/pull/1314): pass DOCC compiler plugin options with `--pass-plugin-arg` on LLVM 24+
- [ggml-org/llama.cpp#33624](https://github.com/ggml-org/llama.cpp/pull/33624): circular `GGML_OP_PAD` `wrap_around` non-negative modulo index fix across CUDA, CPU, Vulkan, Metal and WebGPU (Vulkan approved)
- [huggingface/transformers#51462](https://github.com/huggingface/transformers/pull/51462): bit-exact MXFP4 GGUF block dequantizer so `MXFP4_MOE` files load in Transformers
- [vllm-project/vllm#70680](https://github.com/vllm-project/vllm/pull/70680): compute fused-collective speedups against the fastest measured baseline
- [PrimeIntellect-ai/verifiers#3331](https://github.com/PrimeIntellect-ai/verifiers/pull/3331): validate `routed_experts` shape and router bounds atomically before mutating `trace.nodes`
- [supabase/mcp#676](https://github.com/supabase/mcp/pull/676): avoid double JSON-encoding `execute_sql` results in `mcp-server-supabase`
- [PrunaAI/pruna#805](https://github.com/PrunaAI/pruna/pull/805) & [#807](https://github.com/PrunaAI/pruna/pull/807): `set_to_eval` on `llama.cpp` models and diffusers generator drift across A/A passes
- [langfuse/langfuse-python#2175](https://github.com/langfuse/langfuse-python/pull/2175) & [#2176](https://github.com/langfuse/langfuse-python/pull/2176): child span exception handling and deterministic metric ordering in `ExperimentResult.format()`
- [restatedev/sdk-python#327](https://github.com/restatedev/sdk-python/pull/327), [prefix-dev/parselmouth#105](https://github.com/prefix-dev/parselmouth/pull/105), [unikraft/kraftkit#2993](https://github.com/unikraft/kraftkit/pull/2993), [punkpeye/awesome-mcp-servers#21572](https://github.com/punkpeye/awesome-mcp-servers/pull/21572)

#### Additional merged PR & repository archive
- **Merged:** [ggml-org/llama.cpp#33312](https://github.com/ggml-org/llama.cpp/pull/33312) (GGUF converter warning on per-channel FP8 dequantization)
- **Scientific computing & imaging:** [geo-med-vision](https://github.com/zuhalsicim/geo-med-vision), [dist-sciml-lab](https://github.com/zuhalsicim/dist-sciml-lab), [dynamics-release-gate](https://github.com/zuhalsicim/dynamics-release-gate), [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical), [cancel-before-synthesis](https://github.com/zuhalsicim/cancel-before-synthesis), [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer)
- **Evaluation, retrieval & workflows:** [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression) ([DOI](https://doi.org/10.5281/zenodo.24711638)), [release-gate](https://github.com/zuhalsicim/release-gate), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [mailbox-env](https://github.com/zuhalsicim/mailbox-env)
- **Earlier GPU & systems studies:** [spec-decode-under-load](https://github.com/zuhalsicim/spec-decode-under-load), [int4-gemv-cuda](https://github.com/zuhalsicim/int4-gemv-cuda), [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling)

</details>

*[Zuhal Karadavut](https://zuhalsicimkaradavut.com/): full-time software engineer building production Python, FastAPI, PostgreSQL, and Kubernetes services in Germany. [Google Scholar](https://scholar.google.com/citations?user=pVUq4UUAAAAJ) · [ORCID 0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282) · [CV (EN)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf) · [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf)*

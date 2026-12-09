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
  <a href="https://github.com/marketplace/actions/release-gate-for-model-evals"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/marketplace-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/marketplace-light.svg"><img alt="GitHub Action" src="./assets/links/marketplace-light.svg" height="25"></picture></a>
</p>

> I am a computer scientist and software engineer in Germany. I like problems with elegant solutions, and I have always liked physics, science, and formal reasoning. I want my work to actually matter for people. When I am not working, I spend time with cinema, art, and good deduction puzzles. I care a lot about working with kind, thoughtful people who respect good ideas and take the work seriously.

<table>
<tr>
<td valign="top" width="55%">

#### Selected work

- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** ([DOI](https://doi.org/10.5281/zenodo.24893080)) · **[live browser wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/)** · **[trained model](https://huggingface.co/ZuhalSicim/tunnel-taught-lfm3-designer)** · **[try the designer](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-designer-demo)** · **[open leaderboard](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-board)**<br>
  A GPU wind tunnel (lattice Boltzmann on NVIDIA Warp and WebGPU, compared with the Schaefer and Turek benchmark) that grades AI models on a drag design exam. I trained LFM3-1.7B with SFT and GRPO on the simulated drag alone: median drag 1.103 over 10 attempts, the lowest of 32 AI designers on the board (best frontier model 1.105, bare cargo 1.509), for USD 5.82 of paid compute.
- **[Scientia Finita](https://scientia-finita.github.io)** ([DOI](https://doi.org/10.5281/zenodo.24733980)) · **[GitHub org](https://github.com/Scientia-finita)**<br>
  Paired constructive Lean 4 proofs with a bit-parallel Rust engine and WebGPU renderer for a discrete dynamical system.
- **[mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils)** ([DOI](https://doi.org/10.5281/zenodo.24948705)) · **[warp-mixed-precision](https://github.com/zuhalsicim/warp-mixed-precision)**<br>
  Isolated a floating-point failure mode in a diffusion stencil on a 288 K background where float32 precision silently dropped most small state updates, and implemented fixed-step iterative refinement for NVIDIA Warp Krylov solves.
- **[cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate)** ([DOI](https://doi.org/10.5281/zenodo.24948715)) · **[sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp)**<br>
  Built a neural thermal surrogate with a physics gate that catches quantized models failing physics checks after standard error metrics pass.
- **[differentiable-optics](https://github.com/zuhalsicim/differentiable-optics)** ([DOI](https://doi.org/10.5281/zenodo.24948713)) · **[sparse-tomography-lab](https://github.com/zuhalsicim/sparse-tomography-lab)** ([DOI](https://doi.org/10.5281/zenodo.24948707)) · **[live Space](https://huggingface.co/spaces/ZuhalSicim/sparse-tomography-lab)**<br>
  Built a JAX wave-optics simulator optimizing phase masks with exact gradients, and a sparse-angle 2D tomography lab showing a measurement-consistency gate catching defect erasure in a learned reconstructor.
- **[lean4-sql-rewrite-guard](https://github.com/zuhalsicim/lean4-sql-rewrite-guard)** ([DOI](https://doi.org/10.5281/zenodo.24948711)) · **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** · **[Text-2-SQL](https://github.com/zuhalsicim/Text-2-SQL)**<br>
  Machine-checked Lean 4 proofs and a SQLite schema gate for SQL three-valued logic rewrites and PostgreSQL row-level security isolation, alongside a B.Sc. thesis on clinical text-to-SQL over MIMIC-IV.
- **[inverse-uq-bench](https://github.com/zuhalsicim/inverse-uq-bench)** · **[verified-bio-ledger](https://github.com/zuhalsicim/verified-bio-ledger)**<br>
  C++20/OpenMP/nanobind 2D FEM + Zernike Levenberg-Marquardt wavefront solver with PINN/ONNX parity, Split Conformal UQ (recovering coarse-to-fine coverage from 8.3% to 96.7%), GP Bayesian Optimization, CF-1.8 NetCDF4/Zarr/HDF5 archives, plus Kani Rust proofs, Z3 SMT verification, gRPC/Protobuf, Biopython, and DuckDB analytics.

</td>
<td valign="top" width="45%">

#### Merged upstream fixes

- [scipy/scipy#26906](https://github.com/scipy/scipy/pull/26906)<br>
  Fixed a long-standing `odeint` crash when `t` is empty and `full_output=True`.
- [tum-pbs/PhiFlow#219](https://github.com/tum-pbs/PhiFlow/pull/219)<br>
  Fixed an RK4 stage-4 bug in `fluid.incompressible_rk4` that dropped 4th-order temporal convergence to 3rd order.
- [proximafusion/raytrax#110](https://github.com/proximafusion/raytrax/pull/110)<br>
  Prevented power-series cancellation blowup in `jv_jax` and `jv_series_q` at large arguments for plasma ray-tracing Bessel evaluations.
- [inducer/pyopencl#947](https://github.com/inducer/pyopencl/pull/947)<br>
  Added exact token-matched `Platform.has_extension` and `Device.has_extension` helpers to avoid substring collisions on extension names.
- [solver-benchmark#691](https://github.com/open-energy-transition/solver-benchmark/pull/691)<br>
  Filtered legacy reference rows that leaked into solver variability checks.
- [ClickHouse/mcp-clickhouse#275](https://github.com/ClickHouse/mcp-clickhouse/pull/275)<br>
  Added FastMCP Keycloak OAuth environment loading with regression tests.
- [ggml-org/llama.cpp#33312](https://github.com/ggml-org/llama.cpp/pull/33312)<br>
  Added a warning when the GGUF converter dequantizes per-channel FP8 weights.

#### Interactive labs & writing

- [Skills & Proof Atlas](https://zuhalsicimkaradavut.com/skills/) · [Tunnel-Taught WebGPU](https://zuhalsicimkaradavut.com/tunnel-taught/) · [Dynamics Release Gate (RK4)](https://zuhalsicimkaradavut.com/dynamics-release-gate/) · [Sparse Tomography Lab](https://huggingface.co/spaces/ZuhalSicim/sparse-tomography-lab) · [Float32 Microscope](https://zuhalsicimkaradavut.com/float32/) · [SQL 3VL Sandbox](https://zuhalsicimkaradavut.com/sql-null/) · [Five Judge Bugs](https://zuhalsicimkaradavut.com/five-judge-bugs/)
- [Tunnel-Taught official desk](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught-desk) · [Scientia Finita WebGPU](https://scientia-finita.github.io) · [Cooling Surrogate](https://huggingface.co/spaces/ZuhalSicim/cooling-surrogate)
- Full write-ups and provenance links at [zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com)
- Writing on [DEV.to](https://dev.to/zuhalsicim) · [Medium](https://medium.com/@sicimzuhal) · [Bluesky](https://bsky.app/profile/zuhalsicimkaradavut.com)

</td>
</tr>
</table>

### Technical Stack & Proofs

Interactive index with 64 technologies and 113 direct proof links (merged PRs, Zenodo DOIs, live simulators, and production systems): **[zuhalsicimkaradavut.com/skills](https://zuhalsicimkaradavut.com/skills/)**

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
<summary><b>Open upstream PRs in review (31) &amp; full project index</b></summary>

#### Open upstream PRs
- [NVIDIA/warp#2485](https://github.com/NVIDIA/warp/pull/2485), [#2504](https://github.com/NVIDIA/warp/pull/2504) & [#2527](https://github.com/NVIDIA/warp/pull/2527): CUDA graph-capturable fixed-step iterative refinement in `KrylovSolve`, direct `u`-suffixed `wp::uint32` literal codegen, and CUDA APIC capture recording for `Mesh.refit()` / `Mesh.points` / `Mesh.velocities`
- [jax-ml/jax#43265](https://github.com/jax-ml/jax/pull/43265): fix `jax.scipy.special.sph_harm_y` cancellation and pole gradients
- [patrick-kidger/diffrax#811](https://github.com/patrick-kidger/diffrax/pull/811): snap `ClipStepSizeController` steps ending within a few ULP of `step_ts` or `prevbefore(jump_ts)` onto the target to prevent sliver steps
- [Qiskit/qiskit#17750](https://github.com/Qiskit/qiskit/pull/17750): run `InverseCancellation` in level 2 and 3 optimization loops so newly adjacent multi-qubit inverse pairs cancel
- [tum-pbs/PhiFlow#222](https://github.com/tum-pbs/PhiFlow/pull/222) & [#223](https://github.com/tum-pbs/PhiFlow/pull/223): physical grid spacing `field.dx` in `diffuse.fourier`, and fixing order-6 implicit finite differences (`laplace` and `spatial_gradient`)
- [tum-pbs/AeroTransformer#1](https://github.com/tum-pbs/AeroTransformer/pull/1): fix ADflow `min_totalRes` column index, `cal_loss` channel-axis slicing, and missing `folder` prefix in `surface_output=False` paths
- [ecmwf/earthkit-data#1247](https://github.com/ecmwf/earthkit-data/pull/1247): map Mercator true-scale latitude kwargs for Cartopy projections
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
- [restatedev/sdk-python#327](https://github.com/restatedev/sdk-python/pull/327), [prefix-dev/parselmouth#105](https://github.com/prefix-dev/parselmouth/pull/105), [unikraft/kraftkit#2993](https://github.com/unikraft/kraftkit/pull/2993)

#### More repositories
- **GPU & systems:** [spec-decode-under-load](https://github.com/zuhalsicim/spec-decode-under-load) (A100 vLLM speculative-decoding study, [write-up](https://huggingface.co/blog/ZuhalSicim/speculative-decoding-under-load-a100)), [int4-gemv-cuda](https://github.com/zuhalsicim/int4-gemv-cuda) (custom CUDA 4-bit GEMV kernel on Blackwell and T4), [gpu-fleet-scheduling](https://github.com/zuhalsicim/gpu-fleet-scheduling) (Alibaba GPU trace replay and speed calibration), [GPU Inference Lab](https://huggingface.co/spaces/ZuhalSicim/gpu-inference-lab)
- **Evaluation, retrieval & agents:** [sql-under-compression](https://github.com/zuhalsicim/sql-under-compression) ([DOI](https://doi.org/10.5281/zenodo.24711638), [explorer](https://huggingface.co/spaces/ZuhalSicim/sql-under-compression-explorer)), [release-gate](https://github.com/zuhalsicim/release-gate) (`zuhalsicim/release-gate@v1`, [app](https://huggingface.co/spaces/ZuhalSicim/release-gate)), [how-many-questions](https://github.com/zuhalsicim/how-many-questions) ([DOI](https://doi.org/10.5281/zenodo.24711636), [write-up](https://huggingface.co/blog/ZuhalSicim/4-bit-loss-200-questions-could-not-see)), [table-aware-chunking](https://github.com/zuhalsicim/table-aware-chunking), [resumable-eval](https://github.com/zuhalsicim/resumable-eval), [retrieval-model-choice](https://github.com/zuhalsicim/retrieval-model-choice), [masking-roundtrip](https://github.com/zuhalsicim/masking-roundtrip), [mailbox-env](https://github.com/zuhalsicim/mailbox-env)
- **Physics & quantum:** [quantum-vs-classical](https://github.com/zuhalsicim/quantum-vs-classical), [cancel-before-synthesis](https://github.com/zuhalsicim/cancel-before-synthesis), [battery-fade-explorer](https://github.com/zuhalsicim/battery-fade-explorer)

</details>

*Full-time software engineer building production Python, FastAPI, PostgreSQL, and Kubernetes services in Germany. [CV (EN)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf) · [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf)*

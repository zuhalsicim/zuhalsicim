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
  <a href="https://www.linkedin.com/in/zuhal-sicim-70908b167/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/linkedin-light.svg"><img alt="LinkedIn" src="./assets/links/linkedin-light.svg" height="25"></picture></a>
  <a href="https://orcid.org/0009-0008-0228-3282"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/orcid-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/orcid-light.svg"><img alt="ORCID" src="./assets/links/orcid-light.svg" height="25"></picture></a>
  <a href="https://huggingface.co/ZuhalSicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/hf-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/hf-light.svg"><img alt="Hugging Face" src="./assets/links/hf-light.svg" height="25"></picture></a>
</p>

> I am a computer scientist and software engineer in Germany. I like problems with elegant solutions, and I have always liked physics, science, and formal reasoning. I want my work to actually matter for people. When I am not working, I spend time with cinema, art, and good deduction puzzles. I care a lot about working with kind, thoughtful people who respect good ideas and take the work seriously.

**Focus:** Scientific computing, numerical reliability, constructive formal verification (Lean 4 and safe Rust), and security-by-design systems.<br>
**Production baseline:** Full-time software engineer in Germany building async Python, FastAPI, and PostgreSQL services on Docker, Kubernetes, and Red Hat OpenShift.

### Closed-Loop Verification & Simulation Stack (`v1.2.0`)

- **[vericore](https://github.com/zuhalsicim/vericore)** (`v1.2.0`) · [Live 0-install WebAssembly kernel](https://zuhalsicimkaradavut.com/vericore/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/vericore) · [Releases](https://github.com/zuhalsicim/vericore/releases)<br>
  **Zero-dependency formal verification kernel for Rust, C11/C++20, and Lean 4 CI.** Pairs 861 constructive Lean 4.36.0 theorems (zero `sorry`, zero `Classical.choice`, zero kernel-bypass attributes) across 10 domains with a 13-crate `forbid(unsafe_code)` standard-library-only Rust workspace, a pointer-free C11/C++20 header (`include/vericore.h`), and a SARIF 2.1.0 proof-tree certifier. Verifies constant-time secret comparisons, Vulkan `4 KB` `bufferImageGranularity` page separation, `L4virtio` rings and `usbvfiod` MMIO register bounds, exact rational Frechet-Boole probability intervals, `ClawVM` and `Steno` crash recovery, three-valued SQL `NULL` rewrites, reversible cellular automata and dihedral grid-program pruning, quantum self-inverse gate cancellation, delegated MCP capability-attenuation taint flow with archive symlink escape hardening, and exact rational `L D L^T` Lyapunov plus Whitney contact-jamming shields.
- **[invaria](https://github.com/zuhalsicim/invaria)** (`v1.2.0`) · [Live 0-install Python + NumPy browser runner](https://zuhalsicimkaradavut.com/invaria/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/invaria) · [Releases](https://github.com/zuhalsicim/invaria/releases)<br>
  **Deterministic invariant gates and content-addressed simulation DAGs catching numerical, physical, biomolecular, statistical, and SQL failures that survive passing aggregate error metrics.** Packages 22 typed Python and NumPy checks (`mypy --strict`, zero-copy Python Array API and Apache Arrow `RecordBatch` coercion, and 10 duck-typed ecosystem adapters), a content-addressed `SimulationDAG` runner with per-node gate blocking, exact IEEE-754 TF32 cliff audits, SARIF 2.1.0 reports, and GPU verification studies (including 3D `D3Q19` `delta-f` LBM removing low-Mach `float32` stagnation).
- **[physdeck](https://github.com/zuhalsicim/physdeck)** (`v1.2.0`) · [Live 0-install 7-simulation browser lab](https://zuhalsicimkaradavut.com/physdeck/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/physdeck) · [Releases](https://github.com/zuhalsicim/physdeck/releases)<br>
  **Interactive WebGPU and deterministic CPU browser lab for seeing numerical, physical, and GPU-memory failure traces step by step.** Steps seven paired WGSL and bit-exact CPU simulations alongside a drag-and-drop `#trace=` replay inspector for `invaria`, `vericore`, and raw BeamNG `.jbeam` traces: a 2D lattice-Boltzmann wind tunnel, time-reversible HPP lattice gas and Rule 30 automaton, `2000 Hz` soft-body suspension with `>35 Hz` force-feedback spectra, a `16 MB` Vulkan page-granularity allocator, sparse-angle Radon tomography with Fraunhofer wave optics, shifted-origin `float32` stencils beside an 8-GPU backfill queue, and side-by-side candidate versus repaired fallback replay.
- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** · [Paper (arXiv:2612.35076)](https://arxiv.org/abs/2612.35076) · [Play the 0-install WebGPU wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught) · [Releases](https://github.com/zuhalsicim/tunnel-taught/releases) · [Kaggle Notebook](https://www.kaggle.com/code/zuhalsicim/tunnel-taught-42-ai-wind-tunnel-5-82-grpo)<br>
  **Validated 2D/3D lattice-Boltzmann wind tunnel showing how sub-cell grid discretization flips aerodynamic drag rankings.** Built on NVIDIA Warp (`12,644.8 MLUPS` on NVIDIA RTX PRO 6000 Blackwell `sm_120`, bit-identical drag across batches 1/16/64) and WebGPU, validated against the Schaefer and Turek 2D and 3D-1Z cylinder benchmarks, and used as a verifiable-reward fluid environment for aerodynamic shape optimization and benchmark-discretization audits (featured in Liquid AI's official [`Liquid4All/cookbook`](https://github.com/Liquid4All/cookbook/pull/162)).
  <a href="https://zuhalsicimkaradavut.com/tunnel-taught/"><img alt="One run in the browser tunnel: an outline is drawn around the cargo and the drag falls from about 1.5 to 1.119" src="https://raw.githubusercontent.com/zuhalsicim/tunnel-taught/main/docs/play.gif" width="480"></a>

### Companion Verification & Scientific Computing Projects

- **[volumetric-dose-audit](https://github.com/zuhalsicim/volumetric-dose-audit)** · **[causal-tipping-audit](https://github.com/zuhalsicim/causal-tipping-audit)** · **[qec-lindblad-audit](https://github.com/zuhalsicim/qec-lindblad-audit)** · **[federated-clinical-audit](https://github.com/zuhalsicim/federated-clinical-audit)** · **[ecmwf-s2s-quest](https://github.com/zuhalsicim/ecmwf-s2s-quest)**<br>
  Five Blackwell `sm_120` verified scientific audits: 2D CPU and 3D `128^3` volumetric light-sheet adjoint optics (`73 ms` IEEE `fp32` vs `bf16` silent micro-channel overcure), rate-induced tipping (`10,100`-traj ensemble), Kelvin CSD AUROC, and ULP-asymmetry causal reversal (`F(Y->X) = 353.3` in raw `bf16` Kelvin vs `1.41` centered), 6-qubit Rydberg Lindblad positivity (`Euler` keeps `Tr(rho)=1` to `4.4e-16` while `lambda_min = -2,620.6`) plus `200,000`-shot erasure QEC (`105x` suppression), multi-hospital non-IID federated clinical risk collapse and DP-SGD `bf16` clipping sensitivity violations (`30.04%` exceeding `C`), and a causal 21-winter LOYO ECMWF AI Weather Quest model (`6/6` positive RPSS).
- **[when-tests-pass](https://github.com/zuhalsicim/when-tests-pass)** · [Interactive WASM bench](https://zuhalsicimkaradavut.com/when-tests-pass/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/when-tests-pass) · [Releases](https://github.com/zuhalsicim/when-tests-pass/releases)<br>
  Eight interactive green-CI invariant mysteries and a safe Rust-to-WebAssembly counterexample prober covering RK4 order drops, `float32` offset absorption, Arrow signed-zero TopK pruning, Kleene three-valued SQL rewrites, CT window cancellation, and PostgreSQL `FORCE ROW LEVEL SECURITY` (DOI [`10.5281/zenodo.25073926`](https://doi.org/10.5281/zenodo.25073926)).
- **[sciml-precision-audit](https://github.com/zuhalsicim/sciml-precision-audit)** · [mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils) · [Float32 Microscope](https://zuhalsicimkaradavut.com/float32/)<br>
  Empirical floating-point precision audits across scientific operators and a radiative-diffusion climate stencil where `float32` precision silently dropped small state updates (DOI [`10.5281/zenodo.24952426`](https://doi.org/10.5281/zenodo.24952426)).
- **[cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate)** · [dynamics-release-gate](https://github.com/zuhalsicim/dynamics-release-gate) · [sim-tools-mcp](https://github.com/zuhalsicim/sim-tools-mcp)<br>
  Neural thermal surrogate paired with a finite-volume conservation gate catching reduced-precision models that break energy balance after aggregate error metrics pass (DOI [`10.5281/zenodo.24948715`](https://doi.org/10.5281/zenodo.24948715)), dynamical rollout regression checks, and physics-gated MCP simulation tools (`0` untrusted surrogate answers across `694` adversarial calls).
- **[Scientia Finita](https://github.com/Scientia-finita)** · [proofs](https://github.com/Scientia-finita/proofs)<br>
  55 constructive Lean 4 proofs (zero `sorry`, zero `Classical.choice`) paired with a bit-parallel safe Rust Rule 30 engine and WebGPU packed-bitplane renderer (DOI [`10.5281/zenodo.24733979`](https://doi.org/10.5281/zenodo.24733979)).
- **[sql-rewrite-scorecard](https://github.com/zuhalsicim/sql-rewrite-scorecard)** · [Interactive 3VL lab](https://zuhalsicimkaradavut.com/sql-rewrite-scorecard/) · [NullWitness](https://github.com/zuhalsicim/nullwitness) · [ProofGate Desk](https://github.com/zuhalsicim/proofgate-desk) · [tenant-guard](https://github.com/zuhalsicim/tenant-guard) · [how-many-questions](https://github.com/zuhalsicim/how-many-questions)<br>
  Formal SQL three-valued logic verification against SQLite and DuckDB (DOI [`10.5281/zenodo.24952532`](https://doi.org/10.5281/zenodo.24952532)), PostgreSQL Row-Level Security multi-tenant isolation with Keycloak OIDC and a 252-case adversarial leakage harness, and exact paired trinomial sign-test sample-size planning (DOI [`10.5281/zenodo.24711636`](https://doi.org/10.5281/zenodo.24711636)).

### Upstream Open Source

**Selected Merged Upstream Pull Requests**
- [`ggml-org/llama.cpp#33624`](https://github.com/ggml-org/llama.cpp/pull/33624): corrected index wrapping in circular `GGML_OP_PAD` when the padding is larger than the tensor, across the CPU, CUDA, Metal, Vulkan, and WebGPU backends; CPU and CUDA used to read out of bounds.
- [`ggml-org/llama.cpp#33312`](https://github.com/ggml-org/llama.cpp/pull/33312): made the GGUF converter warn when it dequantizes per-channel FP8 weights, which used to happen silently.
- [`scipy/scipy#26906`](https://github.com/scipy/scipy/pull/26906): fixed an `integrate.odeint` crash on empty `t` arrays when `full_output=True`.
- [`Qiskit/qiskit#17753`](https://github.com/Qiskit/qiskit/pull/17753): ran `InverseCancellation` before 3-qubit gate unrolling across both the Python `DefaultInitPassManager` and Rust `init_stage` transpiler pipelines.
- [`tum-pbs/PhiFlow#219`](https://github.com/tum-pbs/PhiFlow/pull/219): used `rhs3` in stage 4 of `fluid.incompressible_rk4`, restoring 4th-order temporal convergence.
- [`tum-pbs/PhiFlow#222`](https://github.com/tum-pbs/PhiFlow/pull/222): scaled the frequencies of `diffuse.fourier` by the grid spacing, so the diffusion is right on grids of any cell size.
- [`tum-pbs/PhiFlow#223`](https://github.com/tum-pbs/PhiFlow/pull/223): repaired the implicit finite differences, whose sixth-order `laplace` and `spatial_gradient` still passed an argument that no longer exists.
- [`proximafusion/raytrax#110`](https://github.com/proximafusion/raytrax/pull/110): prevented Bessel power-series blowup in `jv_jax` and `jv_series_q` at large arguments in JAX.
- [`proximafusion/vmecpp#1116`](https://github.com/proximafusion/vmecpp/pull/1116): made `simsopt` an optional runtime dependency in Proxima Fusion's C++/Python stellarator MHD equilibrium solver.
- [`slint-ui/slint#15457`](https://github.com/slint-ui/slint/pull/15457): pruned unreferenced embedded resources in the Slint Rust LLR compiler and remapped surviving `EmbeddedResourcesIdx` indices across Rust, C++, and interpreter backends.
- [`inducer/pyopencl#947`](https://github.com/inducer/pyopencl/pull/947): added exact token-matched `Platform.has_extension` and `Device.has_extension` helpers.
- [`prefix-dev/parselmouth#105`](https://github.com/prefix-dev/parselmouth/pull/105): matched free-threaded (`cp314t`/`cp315t`) and Python 3.15 Windows `site-packages` layouts in `prefix.dev`'s Conda-to-PyPI mapper so those builds do not receive null PyPI mappings.
- [`ecmwf/earthkit-data#1247`](https://github.com/ecmwf/earthkit-data/pull/1247): mapped Mercator true-scale latitude arguments for Cartopy projections.
- [`instadeepai/e3j#14`](https://github.com/instadeepai/e3j/pull/14): supported arbitrary batch dimensions in spherical `Harmonics`/JVP and fixed `safe_norm`/`safe_abs` edge cases.
- [`ClickHouse/mcp-clickhouse#275`](https://github.com/ClickHouse/mcp-clickhouse/pull/275): added Keycloak OAuth environment configuration in ClickHouse's Python MCP server.
- [`unikraft/kraftkit#2993`](https://github.com/unikraft/kraftkit/pull/2993): formatted `float32` and `float64` Kconfig values without scientific exponents so unquoted v0.7 Kraftfile numbers are not silently dropped.
- [`open-energy-transition/solver-benchmark#691`](https://github.com/open-energy-transition/solver-benchmark/pull/691): excluded legacy reference rows from solver variability checks.
- [`PrunaAI/pruna#807`](https://github.com/PrunaAI/pruna/pull/807): reset the diffusers generator before each evaluation pass, so repeated passes draw from the same seed.
- [`pasteurlabs/tesseract-jax#334`](https://github.com/pasteurlabs/tesseract-jax/pull/334): omitted symbolic `ad.Zero` tangents from forward-mode `jacobian_vector_product` and VJP-transpose binds.
- [`pyro-ppl/numpyro#2511`](https://github.com/pyro-ppl/numpyro/pull/2511): kept the gradients of `safe_normalize` finite at zero vectors and stopped `float32` underflow for very small ones.
- [`juannat7/tipbox#26`](https://github.com/juannat7/tipbox/pull/26): added the 3-bus power-grid model of rate-induced tipping from Ritchie et al. (2023), with tests.
- [`unitaryfoundation/synthesis-challenge#100`](https://github.com/unitaryfoundation/synthesis-challenge/pull/100): stopped the pull request diagnosis from crashing above 30 comments and an older, slower run from overwriting a newer comment.
- [`Beneficial-AI-Foundation/ai-formalization-news#45`](https://github.com/Beneficial-AI-Foundation/ai-formalization-news/pull/45): resumed fetching at the first skipped source after a timeout, so one slow source no longer starves the ones after it.
- [`pereq-dev/hax#2425`](https://github.com/pereq-dev/hax/pull/2425): generalized `forLoopWithInvariant_spec` across all 12 Rust integer scalar types in Lean 4 with zero `sorry`.
- [`cvc5/cvc5#13471`](https://github.com/cvc5/cvc5/pull/13471): ended SMT-LIB comments at a carriage return in the lexer, so CR-only files no longer swallow the next command.

**Approved & Selected Deeper PRs in Review**
- [`SonarSource/sonar-scanner-cargo#83`](https://github.com/SonarSource/sonar-scanner-cargo/pull/83) *(approved)*: archive symlink escape hardening in Rust.
- [`PrunaAI/pruna#805`](https://github.com/PrunaAI/pruna/pull/805) *(approved)*: skipping invalid `Llama.eval()` calls during `llama.cpp` model evaluation setup (all CI checks green).
- [`Z3Prover/z3#12293`](https://github.com/Z3Prover/z3/pull/12293) & [`Z3Prover/z3#12329`](https://github.com/Z3Prover/z3/pull/12329): quoting non-simple SMT-LIB 2 benchmark symbols and preventing user functions named `!partial_eq` from being treated as internal partial equalities.
- [`cvc5/cvc5#13496`](https://github.com/cvc5/cvc5/pull/13496): letting declared sorts take precedence over builtin parametric sorts in SMT-LIB parsing.
- [`proximafusion/raytrax#118`](https://github.com/proximafusion/raytrax/pull/118): keeping Shkarofsky plasma dispersion functions and forward/reverse JAX gradients finite at the exact Doppler-shifted cyclotron resonance boundary `alpha_s = 0`.
- [`mpi-dsg/clawvm#1`](https://github.com/mpi-dsg/clawvm/pull/1) *(invited)*: runtime writeback and Phase-2 invariant fixes verified against Lean 4 differential trials.
- [`oxidecomputer/steno#505`](https://github.com/oxidecomputer/steno/pull/505): adding `SecClient::saga_inject_hook` for deterministic async node interleaving in Oxide's Rust distributed saga coordinator.
- [`celabshq/libcrux#1716`](https://github.com/celabshq/libcrux/pull/1716): adding a constant-time `IsAllZero` trait for integer and secret slices in `libcrux-secrets`.
- [`cyberus-technology/usbvfiod#381`](https://github.com/cyberus-technology/usbvfiod/pull/381): validating full request ranges in `RegisterSet` to prevent out-of-bounds, straddling, and `u64`-wrapping MMIO and PCI configuration-space panics.
- [`pasqal-io/emulators#298`](https://github.com/pasqal-io/emulators/pull/298): returning `emu-sv` `Fidelity` and `Energy` observables on CPU across pure-state and Lindblad quantum simulation runs.
- [`rerun-io/rerun#13091`](https://github.com/rerun-io/rerun/pull/13091): restoring non-MSAA `fs_main_discard` cutouts for points, depth clouds, and lines in `re_renderer` without regressing Apple M5 TBDR 4x MSAA pipelines.
- [`AlignmentResearch/obfuscation-atlas#33`](https://github.com/AlignmentResearch/obfuscation-atlas/pull/33), [`lawzero-org/pyine#3`](https://github.com/lawzero-org/pyine/pull/3), [`Astera-org/warpcraft-engine#4`](https://github.com/Astera-org/warpcraft-engine/pull/4), [`openbraininstitute/entitycore#804`](https://github.com/openbraininstitute/entitycore/pull/804), and [`muni-works/phyz#142`](https://github.com/muni-works/phyz/pull/142): surgical fixes across probe attention padding, `pass@k` bounds, simulation liquid checks, schema metadata preservation, and Rust LBM boundary physics.
- [`jwohlwend/boltz#758`](https://github.com/jwohlwend/boltz/pull/758): validating constraint residue indices and atom names in `token_spec_to_ids` for the Boltz biomolecular model.
- [`NVIDIA/warp#2485`](https://github.com/NVIDIA/warp/pull/2485): CUDA graph-capturable fixed-step iterative refinement for `KrylovSolve`.
- [`scipy/scipy#27114`](https://github.com/scipy/scipy/pull/27114): preserving double-precision convergence in `trust-constr` near minima with nonzero objectives.
- [`apache/datafusion#28195`](https://github.com/apache/datafusion/pull/28195): preventing Rust `TopK` dynamic filters from dropping signed-zero float rows across batches.
- [`grafana/o11y-bench#84`](https://github.com/grafana/o11y-bench/pull/84): retrying incomplete or mismatched `criterion_id` responses in batched judge grading across multi-criterion observability tasks.

### Engineering Notes & Known Limits

- **Production debugging ([full postmortem](https://zuhalsicimkaradavut.com/notes/production-postmortems/)):** Full-time I build async Python, FastAPI, and PostgreSQL services deployed on Docker and Red Hat OpenShift. Two trade-offs I care about most in production are diagnosing memory leaks directly from live pod logs and metrics instead of bumping pod limits on OOMs, and placing fast deterministic verification checks on the critical path of scanned-document OCR pipelines so silent extraction regressions fail early.
- **Dead ends & rejected fixes ([full postmortem](https://zuhalsicimkaradavut.com/notes/dead-ends-and-rejected-fixes/)):** Why I held a PyPSA rolling-horizon PR (`PyPSA/PyPSA#2073`) after two counterexamples, caught a zero-row SQLite database during clinical Text-to-SQL re-scoring, and documented hard ceilings in `how-many-questions` (clustered Spider schemas) and `resumable-eval` (Temporal history cap and illustrative pricing).
- **Honest scope and limits:** Individual project READMEs record where assumptions break down: for example, `geo-med-vision` evaluates against synthetic CT phantoms (exact `int16` DICOM/NIfTI round-trip checks and `0.21 deg` registration error), and `inverse-uq-bench` verifies C++20 FEM against SciPy within `1e-11` numerical tolerance.
- **Note on DOIs:** Zenodo DOIs linked in individual repositories are **self-archived code and technical-note snapshots**, not peer-reviewed academic publications. The Tunnel-Taught paper is an arXiv preprint and not peer-reviewed yet.

### Stack

- **Daily production:** Python, FastAPI, PostgreSQL (including Row-Level Security), Linux, Docker, Kubernetes / Red Hat OpenShift, GitHub Actions.
- **Independent & upstream-verified:** Rust, Lean 4, SciPy, Qiskit, JAX, PyTorch, NVIDIA Warp, WebGPU, PyOpenCL, C++20.

*[zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com/) · [CV (EN)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf) · [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf) · [ORCID 0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282)*

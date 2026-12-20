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
  <a href="https://www.linkedin.com/in/zuhalsicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/linkedin-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/linkedin-light.svg"><img alt="LinkedIn" src="./assets/links/linkedin-light.svg" height="25"></picture></a>
  <a href="https://orcid.org/0009-0008-0228-3282"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/orcid-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/orcid-light.svg"><img alt="ORCID" src="./assets/links/orcid-light.svg" height="25"></picture></a>
  <a href="https://huggingface.co/ZuhalSicim"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/links/hf-dark.svg"><source media="(prefers-color-scheme: light)" srcset="./assets/links/hf-light.svg"><img alt="Hugging Face" src="./assets/links/hf-light.svg" height="25"></picture></a>
</p>

> I am a computer scientist and software engineer in Germany. I like problems with elegant solutions, and I have always liked physics, science, and formal reasoning. I want my work to actually matter for people. When I am not working, I spend time with cinema, art, and good deduction puzzles. I care a lot about working with kind, thoughtful people who respect good ideas and take the work seriously.

### Selected Flagship Projects

- **[vericore](https://github.com/zuhalsicim/vericore)** · [Interactive WebAssembly page](https://zuhalsicimkaradavut.com/vericore/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/vericore) · [Releases](https://github.com/zuhalsicim/vericore/releases)<br>
  436 constructive Lean 4.36.0 theorems (zero `sorry`, zero `Classical.choice`) paired with an `#![forbid(unsafe_code)]`, zero-dependency Rust workspace compiled to WebAssembly. Checks constant-time secret comparisons, Vulkan `bufferImageGranularity` page separation, `L4virtio` descriptor rings, rational probability bounds, `ClawVM` and `Steno` crash recovery, three-valued SQL `NULL` rewrites, reversible cellular automata, and quantum self-inverse gate cancellation.
- **[physdeck](https://github.com/zuhalsicim/physdeck)** · [Interactive 6-simulation browser lab](https://zuhalsicimkaradavut.com/physdeck/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/physdeck) · [Releases](https://github.com/zuhalsicim/physdeck/releases)<br>
  Six real-time browser simulations with WebGPU WGSL kernels and deterministic CPU parity: a 2D lattice-Boltzmann wind tunnel, a time-reversible HPP lattice gas and Rule 30 automaton, a 2000 Hz soft-body wheel suspension with a `>35 Hz` force-feedback FFT trace, a 16 MB Vulkan page-granularity allocator, sparse-angle Radon tomography, and shifted-origin `float32` stencils beside an 8-GPU backfill queue.
- **[invaria](https://github.com/zuhalsicim/invaria)** · [Interactive Python & NumPy browser runner](https://zuhalsicimkaradavut.com/invaria/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/invaria) · [Releases](https://github.com/zuhalsicim/invaria/releases)<br>
  Fifteen typed Python and NumPy checks (`mypy --strict`, 143 tests) for silent failures that survive passing error metrics: `float32` rounding loss, heat-conservation drift, 2000 Hz Verlet instability, inverted amino-acid chirality, underpowered paired benchmarks, and sandbox or SQL parity bugs. Runs in the browser via Pyodide WebAssembly, from the CLI, over MCP, or with a hash-chained PostgreSQL `FORCE ROW LEVEL SECURITY` log.
- **[tunnel-taught](https://github.com/zuhalsicim/tunnel-taught)** · [Play the WebGPU wind tunnel](https://zuhalsicimkaradavut.com/tunnel-taught/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/tunnel-taught) · [Releases](https://github.com/zuhalsicim/tunnel-taught/releases) · [Kaggle Notebook](https://www.kaggle.com/code/zuhalsicim/tunnel-taught-42-ai-wind-tunnel-5-82-grpo)<br>
  2D/3D lattice-Boltzmann fluid solver on NVIDIA Warp and WebGPU, validated against the Schaefer and Turek 2D and 3D-1Z cylinder benchmarks, used as a verifiable-reward wind tunnel to train a 1.7B model with GRPO and audit benchmark leakage (featured in Liquid AI's official [`Liquid4All/cookbook`](https://github.com/Liquid4All/cookbook/pull/162)).
  <a href="https://zuhalsicimkaradavut.com/tunnel-taught/"><img alt="One run in the browser tunnel: an outline is drawn around the cargo and the drag falls from about 1.5 to 1.119" src="https://raw.githubusercontent.com/zuhalsicim/tunnel-taught/main/docs/play.gif" width="480"></a>
- **[when-tests-pass](https://github.com/zuhalsicim/when-tests-pass)** · [Interactive WASM bench](https://zuhalsicimkaradavut.com/when-tests-pass/) · [HF Space](https://huggingface.co/spaces/ZuhalSicim/when-tests-pass) · [Releases](https://github.com/zuhalsicim/when-tests-pass/releases)<br>
  Eight interactive green-CI invariant mysteries and a safe Rust-to-WebAssembly counterexample prober covering RK4 order drops, float32 offset absorption, Arrow signed-zero TopK pruning, Kleene three-valued SQL rewrites, CT window cancellation, and PostgreSQL `FORCE ROW LEVEL SECURITY` (DOI [`10.5281/zenodo.25073926`](https://doi.org/10.5281/zenodo.25073926)).
- **[multifidelity-fno-cfd](https://github.com/zuhalsicim/multifidelity-fno-cfd)** · [v1.0.0](https://github.com/zuhalsicim/multifidelity-fno-cfd/releases/tag/v1.0.0)<br>
  Fixed-budget 2D incompressible CFD corpus design pairing Fourier Neural Operator last-layer spectral Laplace epistemic uncertainty with coarse PDE residuals (cutting budget-matched velocity error relative to uniform fine and random multi-fidelity sampling) alongside a divergence promotion gate for out-of-distribution Reynolds regimes.
- **[cad-peg-residual-rl](https://github.com/zuhalsicim/cad-peg-residual-rl)** · [v1.0.0](https://github.com/zuhalsicim/cad-peg-residual-rl/releases/tag/v1.0.0)<br>
  Parameterized CAD Code-as-Policy trajectory compiler paired with a domain-randomized PyTorch GRPO force-feedback residual RL policy for tight-clearance contact assembly and 110 constructive Lean 4.36.0 Whitney contact-jamming shield theorems (zero `sorry`, 520 differential binary checks).
- **[compositional-grid-synth](https://github.com/zuhalsicim/compositional-grid-synth)** · [lyapunov-lean4-certificate](https://github.com/zuhalsicim/lyapunov-lean4-certificate) · [delegated-mcp-ifc-lean4](https://github.com/zuhalsicim/delegated-mcp-ifc-lean4)<br>
  Python 2D-grid program synthesizer with dihedral canonicalization and 158 Lean 4.36.0 pruning-completeness proofs, counterexample-guided Python rational SOS Lyapunov synthesis checked in 93 Lean 4.36.0 theorems, and multi-agent MCP capability-attenuation information-flow control checked in 64 Lean 4.36.0 theorems.
- **[fusion-transport-tesseract](https://github.com/zuhalsicim/fusion-transport-tesseract)**<br>
  Differentiable 1D spherical radial JAX (`float64`) flux-limited thermal-transport solver exposing custom `jvp`/`vjp` rules verified against fourth-order finite differences and machine-precision spherical energy balance.
- **[mixed-precision-stencils](https://github.com/zuhalsicim/mixed-precision-stencils)** · [warp-mixed-precision](https://github.com/zuhalsicim/warp-mixed-precision)<br>
  Isolated a floating-point failure mode in a climate diffusion stencil where float32 precision silently dropped small state updates, and implemented fixed-step iterative refinement for NVIDIA Warp Krylov solves.
- **[cooling-surrogate](https://github.com/zuhalsicim/cooling-surrogate)**<br>
  Neural thermal surrogate paired with a physics conservation gate that catches quantized models violating conservation laws after standard aggregate error metrics pass.
- **[Scientia Finita](https://github.com/Scientia-finita)** · [proofs](https://github.com/Scientia-finita/proofs)<br>
  55 constructive Lean 4 proofs (zero `sorry`, zero `Classical.choice`) paired with a bit-parallel Rust Rule 30 engine and WebGPU renderer.
- **[prob-consistency-guard](https://github.com/zuhalsicim/prob-consistency-guard)** · [clawvm-lean4-audit](https://github.com/zuhalsicim/clawvm-lean4-audit)<br>
  71 constructive Lean 4 theorems paired with a zero-unsafe 128-bit exact rational Rust propagator, plus formal verification of `mpi-dsg/clawvm` writeback and selector invariants.
- **[libcrux-lean4-verify](https://github.com/zuhalsicim/libcrux-lean4-verify)**<br>
  75 constructive Lean 4.36.0 theorems (zero `sorry`, zero `Classical.choice`) verifying `libcrux-ml-kem` modular arithmetic bounds and `libcrux-secrets` primitives alongside a zero-unsafe exhaustive Rust oracle.
- **[gpu-suballoc-lean4](https://github.com/zuhalsicim/gpu-suballoc-lean4)**<br>
  57 constructive Lean 4.36.0 theorems and 16,000 zero-unsafe Rust stress operations verifying GPU sub-allocator alignment, Vulkan `bufferImageGranularity` separation, VRAM non-overlap, and free-list coalescing.
- **[l4virtio-ring-lean4](https://github.com/zuhalsicim/l4virtio-ring-lean4)**<br>
  32 constructive Lean 4.36.0 theorems and 6,000 adversarial zero-unsafe Rust trials verifying L4Re `l4virtio` split-virtqueue ring math, DMA containment, TOCTOU snapshotting, and cross-port non-interference.
- **[beamng-jbeam-stability-verifier](https://github.com/zuhalsicim/beamng-jbeam-stability-verifier)**<br>
  24 explicit 2000 Hz Verlet, Gershgorin, and 3D modal JBeam structural stability and sim-racing force-feedback telemetry verification checks.
- **[monty-diff-fuzz](https://github.com/zuhalsicim/monty-diff-fuzz)**<br>
  Deterministic differential fuzzer and delta minimizer comparing `pydantic-monty` against CPython across 2,000 seeds, surfacing 5 semantic divergences.
- **[boltz-invariants-gate](https://github.com/zuhalsicim/boltz-invariants-gate)**<br>
  5 deterministic Python and NumPy verification gates for Boltz-2 YAML constraints, paired MSA uniqueness, C-alpha L/D and sp3 chirality, template axis normalization, and batch seed reproducibility.
- **[tenant-guard](https://github.com/zuhalsicim/tenant-guard)** · [release-gate](https://github.com/zuhalsicim/release-gate)<br>
  PostgreSQL Row-Level Security multi-tenant isolation with Keycloak OIDC and an adversarial cross-tenant test suite, plus a strictly typed (`mypy --strict`) paired statistical release gate for model evaluations.

### Upstream Open Source

**Merged Upstream Code Fixes (15)**
- [`prefix-dev/parselmouth#105`](https://github.com/prefix-dev/parselmouth/pull/105): matched free-threaded (`cp314t`/`cp315t`) and Python 3.15 Windows `site-packages` layouts in `prefix.dev`'s Conda-to-PyPI mapper so those builds do not receive null PyPI mappings.
- [`Qiskit/qiskit#17753`](https://github.com/Qiskit/qiskit/pull/17753): ran `InverseCancellation` before 3-qubit gate unrolling across both the Python `DefaultInitPassManager` and Rust `init_stage` transpiler pipelines.
- [`proximafusion/vmecpp#1116`](https://github.com/proximafusion/vmecpp/pull/1116): made `simsopt` an optional runtime dependency in Proxima Fusion's C++/Python stellarator MHD equilibrium solver.
- [`unikraft/kraftkit#2993`](https://github.com/unikraft/kraftkit/pull/2993): formatted `float32` and `float64` Kconfig values without scientific exponents so unquoted v0.7 Kraftfile numbers are not silently dropped.
- [`slint-ui/slint#15457`](https://github.com/slint-ui/slint/pull/15457): pruned unreferenced embedded resources in the Slint Rust LLR compiler and remapped surviving `EmbeddedResourcesIdx` indices across Rust, C++, and interpreter backends.
- [`scipy/scipy#26906`](https://github.com/scipy/scipy/pull/26906): fixed an `integrate.odeint` crash on empty `t` with `full_output=True`.
- [`tum-pbs/PhiFlow#219`](https://github.com/tum-pbs/PhiFlow/pull/219): used `rhs3` in stage 4 of `fluid.incompressible_rk4`, restoring 4th-order temporal convergence.
- [`proximafusion/raytrax#110`](https://github.com/proximafusion/raytrax/pull/110): prevented Bessel power-series blowup in `jv_jax` and `jv_series_q` at large arguments.
- [`ecmwf/earthkit-data#1247`](https://github.com/ecmwf/earthkit-data/pull/1247): mapped Mercator true-scale latitude arguments for Cartopy projections.
- [`instadeepai/e3j#14`](https://github.com/instadeepai/e3j/pull/14): supported arbitrary batch dimensions in spherical `Harmonics`/JVP and fixed `safe_norm`/`safe_abs` edge cases.
- [`inducer/pyopencl#947`](https://github.com/inducer/pyopencl/pull/947): added exact token-matched `Platform.has_extension` and `Device.has_extension` helpers.
- [`open-energy-transition/solver-benchmark#691`](https://github.com/open-energy-transition/solver-benchmark/pull/691): excluded legacy reference rows from solver variability checks.
- [`ClickHouse/mcp-clickhouse#275`](https://github.com/ClickHouse/mcp-clickhouse/pull/275): added Keycloak OAuth environment configuration in ClickHouse's Python MCP server.
- [`ggml-org/llama.cpp#33624`](https://github.com/ggml-org/llama.cpp/pull/33624): fixed circular `GGML_OP_PAD` `wrap_around` coordinate wrapping when padding exceeds tensor dimensions across CPU, CUDA, Metal, Vulkan, and WebGPU shaders.
- [`ggml-org/llama.cpp#33312`](https://github.com/ggml-org/llama.cpp/pull/33312): warned when per-channel FP8 weights are dequantized during GGUF conversion.

**Approved & Selected Deeper PRs in Review**
- [`SonarSource/sonar-scanner-cargo#83`](https://github.com/SonarSource/sonar-scanner-cargo/pull/83) *(approved)*: archive symlink escape hardening in Rust.
- [`PrunaAI/pruna#805`](https://github.com/PrunaAI/pruna/pull/805) & [`#807`](https://github.com/PrunaAI/pruna/pull/807) *(approved)*: skipped invalid `Llama.eval()` calls during `llama.cpp` evaluation setup and reset diffuser RNG state before each evaluation pass.
- [`mpi-dsg/clawvm#1`](https://github.com/mpi-dsg/clawvm/pull/1) *(invited)*: four runtime writeback and Phase-2 selector invariant fixes verified against Lean 4 differential trials.
- [`rerun-io/rerun#13091`](https://github.com/rerun-io/rerun/pull/13091): restoring non-MSAA `fs_main_discard` cutouts for points, depth clouds, and lines in `re_renderer` without regressing Apple M5 TBDR 4x MSAA pipelines.
- [`pasteurlabs/tesseract-jax#334`](https://github.com/pasteurlabs/tesseract-jax/pull/334): pruning symbolic `ad.Zero` tangents from forward-mode `jacobian_vector_product` and VJP-transpose binds.
- [`pasqal-io/emulators#298`](https://github.com/pasqal-io/emulators/pull/298): returning `emu-sv` `Fidelity` and `Energy` observables on CPU across pure-state and Lindblad quantum simulation runs.
- [`EleutherAI/sparsify#158`](https://github.com/EleutherAI/sparsify/pull/158): passing explicit `other=0.0` defaults on masked Triton `tl.load` operations in `sparsify/xformers.py`.
- [`cyberus-technology/usbvfiod#381`](https://github.com/cyberus-technology/usbvfiod/pull/381): validating full request ranges in `RegisterSet` to prevent out-of-bounds, straddling, and `u64`-wrapping MMIO and PCI configuration-space panics.
- [`arcprize/arc-agi-3-benchmarking#69`](https://github.com/arcprize/arc-agi-3-benchmarking/pull/69) & [`Beneficial-AI-Foundation/ai-formalization-news#45`](https://github.com/Beneficial-AI-Foundation/ai-formalization-news/pull/45): forwarding normalized `arc_base_url` scorecard endpoints and resuming budget-capped formalization fetches without dropping config-order deduplication.
- [`grafana/o11y-bench#84`](https://github.com/grafana/o11y-bench/pull/84): retrying incomplete or mismatched `criterion_id` responses in batched LLM-judge grading across multi-criterion observability tasks.
- [`oxidecomputer/steno#505`](https://github.com/oxidecomputer/steno/pull/505): adding `SecClient::saga_inject_hook` for deterministic async node interleaving in Oxide's Rust distributed saga coordinator.
- [`pereq-dev/hax#2425`](https://github.com/pereq-dev/hax/pull/2425): generalizing `forLoopWithInvariant_spec` across all 12 Rust integer scalar types in Lean 4 with zero `sorry`.
- [`celabshq/libcrux#1716`](https://github.com/celabshq/libcrux/pull/1716): adding a constant-time `IsAllZero` trait for integer and secret slices in `libcrux-secrets`.
- [`jwohlwend/boltz#758`](https://github.com/jwohlwend/boltz/pull/758): validating constraint residue indices and atom names in `token_spec_to_ids` for the Boltz biomolecular model.
- [`Qiskit/qiskit#17750`](https://github.com/Qiskit/qiskit/pull/17750): running `InverseCancellation` inside level 2 and 3 optimization loops so newly adjacent multi-qubit inverse pairs cancel.
- [`NVIDIA/warp#2485`](https://github.com/NVIDIA/warp/pull/2485): CUDA graph-capturable fixed-step iterative refinement for `KrylovSolve`.
- [`scipy/scipy#27114`](https://github.com/scipy/scipy/pull/27114): preserving double-precision convergence in `trust-constr` near minima with nonzero objectives.
- [`apache/datafusion#28195`](https://github.com/apache/datafusion/pull/28195): preventing Rust `TopK` dynamic filters from dropping signed-zero float rows across batches.
- [`Project-MONAI/MONAI#9369`](https://github.com/Project-MONAI/MONAI/pull/9369): guarding low-variance CT/MRI windows in `LocalNormalizedCrossCorrelationLoss` against float32 cancellation.

### Engineering Notes & Known Limits

- **Production debugging ([full postmortem](https://zuhalsicimkaradavut.com/notes/production-postmortems/)):** Full-time I build async Python, FastAPI, and PostgreSQL services deployed on Docker and Red Hat OpenShift. Two trade-offs I care about most in production are diagnosing memory leaks directly from live pod logs and metrics instead of bumping pod limits on OOMs, and placing fast deterministic verification checks on the critical path of scanned-document OCR pipelines so silent extraction regressions fail early.
- **Dead ends & rejected fixes ([full postmortem](https://zuhalsicimkaradavut.com/notes/dead-ends-and-rejected-fixes/)):** Why I held a PyPSA rolling-horizon PR (`PyPSA/PyPSA#2073`) after two counterexamples, caught a zero-row SQLite database during clinical Text-to-SQL re-scoring, and documented hard ceilings in `how-many-questions` (clustered Spider schemas) and `resumable-eval` (Temporal history cap and illustrative pricing).
- **Honest scope and limits:** Individual project READMEs record where assumptions break down: for example, `geo-med-vision` evaluates against synthetic CT phantoms (exact `int16` DICOM/NIfTI round-trip checks and `0.21 deg` registration error), and `inverse-uq-bench` verifies C++20 FEM against SciPy within `1e-11` numerical tolerance.
- **Note on DOIs:** Zenodo DOIs linked in individual repositories are **self-archived code and technical-note snapshots**, not peer-reviewed academic publications.

### Stack

- **Daily production:** Python, FastAPI, PostgreSQL (including Row-Level Security), Linux, Docker, Kubernetes / Red Hat OpenShift, GitHub Actions.
- **Independent & upstream-verified:** Rust, Lean 4, SciPy, Qiskit, JAX, PyTorch, NVIDIA Warp, WebGPU, PyOpenCL, C++20.

*[zuhalsicimkaradavut.com](https://zuhalsicimkaradavut.com/) · [CV (EN)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_CV.pdf) · [Lebenslauf (DE)](https://zuhalsicimkaradavut.com/Zuhal_Karadavut_Lebenslauf.pdf) · [ORCID 0009-0008-0228-3282](https://orcid.org/0009-0008-0228-3282)*

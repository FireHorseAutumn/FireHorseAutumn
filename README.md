# Ian George

C++/CUDA systems engineer working on LLM inference, CPU/GPU numerical kernels,
and chip simulation. Current work includes exact multi-chip functional models,
QEMU user-mode host integration, and upstream vLLM and cwen contributions.
Independent oracles and reproducible win/loss evidence gate the claims.

## Selected upstream work

- **vLLM:** [Measured W4A16 wrong-output report
  #66437](https://github.com/vllm-project/vllm/issues/66437). Upstream
  resolution came in mgoin's [humming-kernels update
  #68007](https://github.com/vllm-project/vllm/pull/68007).
- **vLLM review:** [io_uring disk-offload PR
  #66464](https://github.com/vllm-project/vllm/pull/66464). I found the
  blocking shared-mapping invariant and [approved after verifying the
  fix](https://github.com/vllm-project/vllm/pull/66464#pullrequestreview-6176867288).
  The PR is open.
- **Open vLLM PRs:** [#68792](https://github.com/vllm-project/vllm/pull/68792) and
  [#68803](https://github.com/vllm-project/vllm/pull/68803) handle zero-token
  static FP8 RMSNorm and SwigluOAI activation.
- **Closed vLLM PRs:** [#66914](https://github.com/vllm-project/vllm/pull/66914),
  [#67794](https://github.com/vllm-project/vllm/pull/67794),
  [#67795](https://github.com/vllm-project/vllm/pull/67795), and
  [#67705](https://github.com/vllm-project/vllm/pull/67705) were closed without
  merging. Merged [#73517](https://github.com/vllm-project/vllm/pull/73517)
  removed `gptq_gemm` and `ExllamaLinearKernel`, superseding #67705.
- **cwen:** Merged AVX-512 Q6_K PRs [#1](https://github.com/maci0/cwen/pull/1)
  and [#2](https://github.com/maci0/cwen/pull/2) add single-column and B=2..8
  kernels. Open [#21](https://github.com/maci0/cwen/pull/21) covers every
  B=9..16 in `bench_spec` with independent GEMV checks; it does not change
  production kernels.

## Current public work

**Vadim:** Open vLLM [#75749](https://github.com/vllm-project/vllm/pull/75749)
adds reproducible correctness packets and independent read-only agent review.
Published validation includes a fixed FP8 workflow, 99 review-tool tests, and
a planted-defect run that reaches the intended assertion.

## Selected repositories

### [w4a16-dequant-gemm](https://github.com/FireHorseAutumn/w4a16-dequant-gemm)

Fused W4A16/MXFP4 GEMM and KV-cache attention with FP64 oracle gates. W4A16
SIMT reaches up to 8.25x at M=1 against two-pass dequantization plus cuBLAS;
the 0.44x M=64 loss stays published. Not Marlin-class SOTA.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/w4a16-dequant-gemm/blob/38795e35fb46ac3bd7f97e29a7f0789165d626c2/data/w4a16_fused_bench.json).

The repository also includes [A0 quantized dataflow and multi-chip models](https://github.com/FireHorseAutumn/w4a16-dequant-gemm/tree/3175f5cb01278eaa432b311639784b0b311d52a6/research/a0_dataflow):
exact one-/two-device MXFP4 execution, an independent rational oracle,
deterministic collectives, and QEMU user-mode host integration. Twenty-nine
focused tests pass. Arithmetic timing and hardware performance are outside the
model's claims.

### [nanosheet-cmg-bridge-public](https://github.com/FireHorseAutumn/nanosheet-cmg-bridge-public)

The first version of this comparison was wrong by 28%. I had mixed area
conventions and retained parasitic capacitance. The corrected regression puts
the matched CMG classical result within 0.31% of the Fermi-Dirac control at
0.7 V: 79 assertions, 366 converged Poisson-reference points, and the raw
ngspice evidence. C-V and Q-V only, not a production compact model.
[Findings and coverage limits](https://github.com/FireHorseAutumn/nanosheet-cmg-bridge-public/blob/main/FINDINGS.md).

### [itch50-add-order](https://github.com/FireHorseAutumn/itch50-add-order)

One 36-byte ITCH message, four implementations: C++23, System V x86-64
assembly, an independent Haskell specification, and synthesizable Hardcaml.
All nine CTest entries pass. Two 17,913-transaction replays cover 619,172
checks, and Yosys reports zero structural problems. Transport, order-book
state, and performance work are outside this stage.
[Interface, test contract, and reproduction commands](https://github.com/FireHorseAutumn/itch50-add-order/blob/main/README.md).

### [batched-eigensolver](https://github.com/FireHorseAutumn/batched-eigensolver)

Deterministic FP64 batched CUDA Hermitian eigensolver. The subspace path wins
all nine measured cells against cuSOLVER, 1.20x to 1.67x, after CPU-oracle
gates.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/batched-eigensolver/blob/01f78c4d82ff8c17939c328fefc570bbe48d7bb2/data/eig_gpu_bench.json).

### [gpu-bundle-adjustment](https://github.com/FireHorseAutumn/gpu-bundle-adjustment)

FP64 GPU bundle adjustment with Ceres/Eigen gates and sparse Schur. On the
published dense-path scaling run, the GPU reaches lower final cost on both
large BAL cases while Ceres wins wall time by 1.74x and 2.78x.
[Pinned scaling summary](https://github.com/FireHorseAutumn/gpu-bundle-adjustment/blob/bcf129f35d9b8cf2efd619197cdb1472e0c60064/data/scale_2026-11-07_summary.json).

### [kpm-tightbinding](https://github.com/FireHorseAutumn/kpm-tightbinding)

CUDA/C++ Kernel Polynomial Method tight-binding solver with
exact-diagonalization gates. FP64 GPU moments match CPU to 6.6e-14 at L=256.
The unstable large-size fusion result stays in the record.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/kpm-tightbinding/blob/566e08285a2472f26e675c10c9405dda2df741d1/data/kpm_gpu_bench.json).

## Evidence

Independent oracles gate the numerical claims: FP64, Eigen, exact
diagonalization, Ceres, Fermi-Dirac quadrature, or differential execution.
Benchmark repositories include raw repetitions and machine metadata where
available. Vendor wins, unstable cells, and rejected design levers stay
visible. A result without its boundary is not the whole result.

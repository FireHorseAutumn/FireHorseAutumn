# Ian George

CPU, GPU juicing, LLM inference, numerical kernels, and correctness and
performance validation.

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
- **Open vLLM PRs:** [#67705](https://github.com/vllm-project/vllm/pull/67705)
  avoids an unused GPTQ reconstruction workspace.
  [#68792](https://github.com/vllm-project/vllm/pull/68792) and
  [#68803](https://github.com/vllm-project/vllm/pull/68803) handle zero-token
  static FP8 RMSNorm and SwigluOAI activation.
- **cwen:** AVX-512 Q6_K PRs [#1](https://github.com/maci0/cwen/pull/1) and
  [#2](https://github.com/maci0/cwen/pull/2): single-column and B=2..8
  kernels. Both are merged upstream.

## Selected repositories

### [w4a16-dequant-gemm](https://github.com/FireHorseAutumn/w4a16-dequant-gemm)

Fused W4A16/MXFP4 GEMM and KV-cache attention with FP64 oracle gates. W4A16
SIMT reaches up to 8.25x at M=1 against two-pass dequantization plus cuBLAS;
the 0.44x M=64 loss stays published. Not Marlin-class SOTA.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/w4a16-dequant-gemm/blob/38795e35fb46ac3bd7f97e29a7f0789165d626c2/data/w4a16_fused_bench.json).

### [gpu-bundle-adjustment](https://github.com/FireHorseAutumn/gpu-bundle-adjustment)

FP64 GPU bundle adjustment with Ceres/Eigen gates and sparse Schur. On the
published dense-path scaling run, the GPU reaches lower final cost on both
large BAL cases while Ceres wins wall time by 1.74x and 2.78x.
[Pinned scaling summary](https://github.com/FireHorseAutumn/gpu-bundle-adjustment/blob/bcf129f35d9b8cf2efd619197cdb1472e0c60064/data/scale_2026-11-07_summary.json).

### [batched-eigensolver](https://github.com/FireHorseAutumn/batched-eigensolver)

Deterministic FP64 batched CUDA Hermitian eigensolver. The subspace path wins
all nine measured cells against cuSOLVER, 1.20x to 1.67x, after CPU-oracle
gates.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/batched-eigensolver/blob/01f78c4d82ff8c17939c328fefc570bbe48d7bb2/data/eig_gpu_bench.json).

### [kpm-tightbinding](https://github.com/FireHorseAutumn/kpm-tightbinding)

CUDA/C++ Kernel Polynomial Method tight-binding solver with
exact-diagonalization gates. FP64 GPU moments match CPU to 6.6e-14 at L=256.
The unstable large-size fusion result stays in the record.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/kpm-tightbinding/blob/566e08285a2472f26e675c10c9405dda2df741d1/data/kpm_gpu_bench.json).

### [batched-tiny-linalg](https://github.com/FireHorseAutumn/batched-tiny-linalg)

Register-resident CUDA Cholesky for tiny SPD batches, validated against Eigen.
It wins 58 of 60 configurations against cuSOLVER, with both losses in the
published table.
[Full sweep and validation record](https://github.com/FireHorseAutumn/batched-tiny-linalg/blob/490703b90dc713c61a0f67492ecd39ca5c290eda/docs/RUNGS.md).

### [fp8-tiny-gemm](https://github.com/FireHorseAutumn/fp8-tiny-gemm)

FP8 tiny GEMM with FP32 accumulation and FP64 gates. The n=16 win zone is
0.65x to 0.87x cuBLASLt time; n=32 and n=64 vendor losses and the large-batch
instability stay published.
[Raw timings and machine metadata](https://github.com/FireHorseAutumn/fp8-tiny-gemm/blob/08e4dc027b59c6f25b523b5e0bc4045ac19aac4b/data/fp8_bench.json).

## Evidence

Independent oracles gate the numerical claims: FP64, Eigen, exact
diagonalization, or Ceres. Benchmark repositories include raw repetitions and
machine metadata where available. Vendor wins, unstable cells, and rejected
design levers stay visible. A result without its boundary is not the whole
result.

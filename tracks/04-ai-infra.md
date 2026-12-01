# Track 4: Inference infrastructure

LLM inference infrastructure: GPU architecture, CUDA, transformer internals, serving engines, distributed inference, and the operational work around routing, caching, cost, and failure under load. The systems foundations carry over from trading work. The gap this sequence closes is **GPUs, model internals, and serving**.

The live week-by-week plan is [`ROADMAP.md`](../ROADMAP.md). Breadth weeks 2 to 5 are GPU and CUDA on one modest GPU. Weeks 6 to 8 are how transformers actually run. Weeks 9 to 11 are the serving stack. Week 12 is inference as a product you can measure. Week 13 is the specialization choice. Depth projects SI-04, SI-05, SI-09, SI-12, SI-13, and SI-14 remain after that choice. SI-15, SI-16, SI-17, and SI-18 start during breadth.

**Trading-systems overlap:** the inference request path is an order path. Gateway to queue to pinned scheduler to GPU worker is the same pipeline as a matching engine or an OMS gateway, with the same problems: tail latency, batching against latency, admission control, and allocation-free hot paths.

Keep ticking checkboxes here. Tick an item when the weekly entry has evidence, not when you have only read the paper.

---

## GPU access

See the [GPU access](../ROADMAP.md#gpu-access) note on the roadmap. Breadth assumes **one modest NVIDIA GPU**. A cloud rental, a Colab or Kaggle free tier, or a used consumer card are all valid. Record the device, driver, and CUDA version with every measurement. Compile locally if the GPU is elsewhere.

---

## Breadth: GPU architecture and CUDA (weeks 2 to 5)

- [ ] Execution model: SMs, warps, SIMT, divergence, occupancy, latency hiding
  - **Read:** [CUDA Programming Guide, 1.2 Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html), section 1.2.2 GPU Hardware Model (SMs, warps, SIMT). Occupancy as warps per SM versus the limiter (registers, shared memory, warp slots).
  - **Do (week 2, SI-15):** `cudaGetDeviceProperties`, copy bandwidth in three directions.
  - **Break:** launch a kernel with a tiny block size and watch occupancy drop.
  - **Know:** warp size, how many warps you launched, and whether occupancy was limited by resources or by the launch.

- [ ] Memory hierarchy: HBM, L2, shared memory / L1, registers; coalescing; bank conflicts
  - **Read:** CUDA best practices on coalesced global access and shared memory. Drepper on CPU caches in the same week so the two hierarchies sit together (roadmap week 4).
  - **Do (week 4, SI-15 and SI-02):** coalesced versus strided copy; a bank-conflict demo; CPU pointer-chase curve.
  - **Break:** a stride that splits a warp's load into many transactions.
  - **Know:** achieved bandwidth versus peak for coalesced and strided, and the CPU cache-step analog.

- [ ] Roofline: arithmetic intensity, ridge point, copy-bound versus compute-bound
  - **Read:** Horace He, *Making Deep Learning Go Brrrr*.
  - **Do (week 3):** place vector add on a roofline drawn from *this* GPU's peaks, not a published data-center part you did not run.
  - **Know:** where that kernel sits, and what would move it.

- [ ] Profiling: Nsight Systems (timeline) and Nsight Compute (roofline, stall reasons); CPU `perf` and flame graphs in the same week
  - **Read:** Nsight Systems user guide, Nsight Compute profiling guide, `perf-record(1)`, Brendan Gregg on flame graphs.
  - **Do (week 5):** one SI-15 kernel under Nsight; one CPU loop under `perf`.
  - **Know:** the largest slice of time from a profile, not from a guess.

- [ ] CUDA graphs for a small kernel, then later for decode
  - **Read:** CUDA programming guide, CUDA graphs.
  - **Do (week 10):** capture and replay the week 3 kernel, or a decode step if the engine exposes graphs.
  - **Know:** measured replay versus eager launch, and a case where graphs do not help.

- [ ] Triton: write one small kernel and compare with CUDA
  - **Read:** Triton tutorials.
  - **Do (week 8 or 10):** softmax or vector add.
  - **Know:** code size, time to write, and speed on the same size. Speed without a measurement is not a result.

Overlap with track 0: coalescing is cache-line-aware layout, shared memory is a software-managed L1, warp divergence is the branch mispredict of SIMT. The host branch-prediction lab still waits until after week 13.

## Breadth: transformer internals (weeks 6 to 8)

- [ ] Transformer forward pass: embeddings, RMSNorm, attention (MHA to GQA), RoPE, SwiGLU MLP, sampling
- [ ] Prefill versus decode: why prefill is often compute-bound and decode is often memory-bandwidth-bound, and what that means for batching
- [ ] KV cache size: `2 × layers × kv_heads × head_dim × bytes × tokens`, worked for a named model at two context lengths
- [ ] Attention IO: naive `S×S` versus FlashAttention's tiled pass; flash-decoding for long KV
- [ ] MoE routing: expert count, top-k, load imbalance, why expert parallel exists
- [ ] **Build (SI-16):** a decode loop in C++ with a KV cache, optional CUDA GEMM, greedy tokens checked against a reference

**Done when:** I can explain from memory why batch-1 decode is usually far below peak FLOPs on the GPU I actually ran.

## Breadth: serving stack (weeks 9 to 11)

- [ ] KV cache: contiguous, then **paged** (block tables, block allocator); memory and KV capacity planning
- [ ] Scheduling: static batch versus **continuous batching**; prefill/decode split; chunked prefill; admission when pages run out
- [ ] Weight-only quantization (INT8, then INT4 / AWQ-style) measured on one engine
- [ ] Speculative decoding (draft model or built-in method) measured or explicitly skipped
- [ ] Engine tour: vLLM, SGLang, llama.cpp; TensorRT-LLM at read level (compiler, graphs, in-flight batching)
- [ ] Collectives: all-reduce, all-gather, reduce-scatter; ring versus tree; NCCL and `nccl-tests`
- [ ] Parallelism for inference: tensor, pipeline, expert, data
- [ ] Interconnects: NVLink, PCIe, InfiniBand/RoCE, RDMA, GPUDirect (read and, if rented, measure)
- [ ] Disaggregated prefill/decode, KV-cache transfer between nodes (read level in breadth)

**Done when:** I have TTFT, TPOT, and a capacity number for one small model on one GPU, plus a communication-volume formula for TP=2 even if the second GPU was not rented.

## Breadth: inference operations (week 12)

- [ ] Prefix caching (radix tree, SGLang) and KV cache reuse
- [ ] Routing: prefix-cache affinity versus round-robin versus least-outstanding-tokens
- [ ] Open-loop load generation, coordinated omission, p50/p99 TTFT and TPOT under load
- [ ] Autoscaling signals: GPU utilization versus latency SLOs versus KV capacity
- [ ] Observability: GPU util, latency histogram, reject/timeout counters
- [ ] Cost per million tokens, with the rate taken from an invoice or a stated assumption
- [ ] Failure modes under load: KV exhaustion, replica kill, pause, retry storms
- [ ] **Build (SI-17, SI-18):** a benchmark harness and a small router/cache experiment. SI-17 ends in a write-up that could be published later.

**Done when:** one open-loop run has sample counts, TTFT/TPOT percentiles, tokens/s, and a named cost assumption, plus one injected failure.

---

## Depth after week 13 (if this specialization is chosen)

The old phase lengths were a depth-first layout. They remain the catalog for AI specialization, not a second weekly plan.

### Kernels

- [ ] Tensor cores: WMMA/MMA, then CUTLASS/CuTe concepts
- [ ] Async copies (`cp.async`, TMA on Hopper), pipelining, warp specialization
- [ ] → SI-04 SGEMM ladder, SI-05 fused kernels

**Done when:** SI-04 reaches a stated fraction of cuBLAS for FP32 SGEMM at a stated size on *this* GPU, and I can name the limiter from a Nsight Compute report. Do not copy a target from a different part.

### Engine

- [ ] Weight loading (safetensors, mmap), tokenizer integration
- [ ] OpenAI-compatible HTTP endpoint and load generator (reuse SI-01 and SI-17)
- [ ] → SI-09 spinfer
- [ ] Profile vLLM / SGLang / llama.cpp / TensorRT-LLM: GPU with Nsight Systems; CPU side (scheduler loop, detokenization, Python) with `py-spy`, `perf` and triangulator
- [ ] → SI-12 upstream perf PR

**Done when:** spinfer has a TTFT / TPOT / throughput / p99 table against at least one production engine on the same GPU, and one perf PR is merged upstream or the attempt is written up with the review outcome.

### Distributed serving

- [ ] → SI-13 tensor parallelism, SI-14 cache-aware router
- [ ] Scaling efficiency and `nccl-tests` on a rented multi-GPU node

**Done when:** measured scaling efficiency for SI-13, and SI-14 beats round-robin on a shared-prefix workload.

## Optional: Training infra

FSDP/ZeRO, activation checkpointing, Megatron-style 3D parallelism, checkpointing at scale, failure detection on large clusters. Only if a target role needs it.

---

## Resources

**Model internals**
- ★ Andrej Karpathy, [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) and [llm.c](https://github.com/karpathy/llm.c)
- Horace He, [Making Deep Learning Go Brrrr From First Principles](https://horace.io/brrr_intro.html)
- [How to Scale Your Model](https://jax-ml.github.io/scaling-book/)

**GPU and CUDA**
- ★ Hwu, Kirk, El Hajj, *Programming Massively Parallel Processors* (4th ed.)
- ★ Simon Boehm, [How to Optimize a CUDA Matmul Kernel](https://siboehm.com/articles/22/CUDA-MMM)
- ★ [GPU MODE lectures](https://github.com/gpu-mode/lectures)
- NVIDIA [CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html) and [Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html)
- [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html), [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html)
- [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html), [CUTLASS](https://github.com/NVIDIA/cutlass)

**Inference**
- ★ Orca, continuous batching (OSDI '22)
- ★ [FlashAttention](https://arxiv.org/abs/2205.14135), [FA-2](https://arxiv.org/abs/2307.08691), [FA-3](https://arxiv.org/abs/2407.08608)
- ★ [PagedAttention / vLLM](https://arxiv.org/abs/2309.06180)
- [SGLang / RadixAttention](https://arxiv.org/abs/2312.07104); AWQ and GPTQ papers
- TensorRT-LLM documentation (compiler path, overlap with graphs and quantization)
- Code: [llama.cpp](https://github.com/ggml-org/llama.cpp), [vLLM](https://github.com/vllm-project/vllm), [SGLang](https://github.com/sgl-project/sglang), and nano-scale engines (nano-vllm, mini-sglang)

**Distributed**
- ★ [Megatron-LM](https://arxiv.org/abs/1909.08053), [DistServe](https://arxiv.org/abs/2401.09670), Splitwise
- [nccl-tests](https://github.com/NVIDIA/nccl-tests); Mooncake; NVIDIA Dynamo and llm-d as production references
- Training: Hugging Face, [The Ultra-Scale Playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook)

## Hardware

- Breadth weeks 2 to 10 and 12: one NVIDIA GPU (a consumer RTX card is enough). A notebook free tier is enough for the first CUDA weeks if it exposes the device.
- Week 11 and production-like serving numbers: rent a GPU (or a multi-GPU node) by the hour for scripted sessions. Record the part name. Do not mix those numbers with a laptop iGPU or a CPU llama.cpp run without labeling them.
- Depth SI-13: rent a multi-GPU node for focused sessions.

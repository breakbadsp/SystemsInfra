# Roadmap

Spend 8 to 10 hours a week. Week 1 is measurement. From week 2 the plan builds toward AI inference infrastructure: GPU architecture and CUDA, transformer inference internals, the serving stack, then inference operations. CPU-side subjects that used to fill weeks 2 to 12 are folded into nearby GPU work or deferred until after the week 13 specialization choice. [Where the CPU-side weeks went](#where-the-cpu-side-weeks-went) lists each one.

Use weeks 1 to 12 to try the work. In week 13, choose a specialization and one depth project from the [project catalog](projects/README.md#specializations). Keep the other projects optional.

Rust is a light add-on, not its own week. You already write systems C++. When a lab has a natural pair (a host histogram, a tokenizer, a small ring), an optional Rust port is useful. Do not stall GPU work for a language block.

| Week | Monday | Subject |
|:--:|:--|:--|
| 1 | 2026-11-23 | Timers and latency histograms (unchanged) |
| 2 | 2026-11-30 | GPU architecture |
| 3 | 2026-12-07 | First CUDA kernels, bandwidth, and roofline |
| 4 | 2026-12-14 | GPU memory hierarchy, coalescing, and CPU caches |
| 5 | 2026-12-21 | Profiling with Nsight and CPU flame graphs |
| 6 | 2026-12-28 | Transformer inference internals |
| 7 | 2027-01-04 | Decode loop and KV cache |
| 8 | 2027-01-11 | Attention, FlashAttention, and MoE routing |
| 9 | 2027-01-18 | PagedAttention, continuous batching, and KV capacity |
| 10 | 2027-01-25 | Serving engines: quantization, speculative decoding, CUDA graphs, Triton |
| 11 | 2027-02-01 | Distributed inference and NCCL |
| 12 | 2027-02-08 | Inference operations: routing, cache reuse, cost, failure under load |
| 13 | 2027-02-15 | Review, write-up, and specialization |

The topic catalog is still in [`tracks/`](tracks/). Track 4 is the inference-infra catalog that this sequence follows.

## Weekly workflow

Read the assigned material, write a prediction, and run one lab. Record the run command, environment, evidence, and outcome in one [weekly entry](templates/weekly-report.md) at the end of the week. Apply the lesson to an order management system (OMS) if useful. Follow the [repository rules](README.md#rules) when you record that lesson.

Each lab has a pass condition. Record `passed`, `needs rework`, or `blocked`. If the lab cannot run, record the blocker and what would resolve it. Tick a [track](README.md#tracks) item when your evidence covers that item. Leave unfinished assessments open in the log.

Answer the two questions with your notes closed. Check your answers against the sources and results. For performance labs, keep the workload fixed, repeat a baseline and one controlled variant, and explain any difference or lack of a difference.

Every week names numbers to measure. Record the ones the hardware can produce. If a counter or GPU is missing, write that the claim is unverified. Do not invent a peak, a price, or a tokens/s figure.

## GPU access

The first CUDA weeks are written for **one modest GPU**: a single consumer NVIDIA card is enough. You do not need a data-center part until distributed work (week 11) or a publishable serving comparison (week 12), and even then a rental hour is enough.

A home Linux box may have no NVIDIA GPU. Pick one realistic option and write it in the week 2 entry:

- A cloud GPU rental (a single GPU instance for scripted sessions).
- A free-tier notebook host such as Google Colab or Kaggle, for compile-and-run labs that fit their runtime limits.
- A used consumer NVIDIA card in a machine you already have, if you choose to buy one later.

Do not treat a missing GPU as a skipped week. Compile the lab on the CPU machine, record what built, and run it on the first available GPU. If the week is blocked on execution, mark the entry `blocked` and say which option you will use next. Numbers from a notebook runtime and numbers from a rented card are not interchangeable; record the device name, driver, and CUDA version with every result.

## Week 1 · 2026-11-23 · Timers and latency histograms

**Read** [`clock_gettime(2)`](https://man7.org/linux/man-pages/man2/clock_gettime.2.html) and [How NOT to Measure Latency](https://www.youtube.com/watch?v=lJ8ydIuPFeU). The week's sources, in reading order, are in [`resources/week-01-timers-and-histograms.md`](resources/week-01-timers-and-histograms.md).

**Lab** Start [SI-01 benchkit](projects/README.md#si-01-benchkit) with a pinned `CLOCK_MONOTONIC` timing loop and percentile output. Measure the empty region and a short repeatable workload. Add a known delay to a small fraction of samples. Keep TSC calibration and a reusable histogram library for depth.

**Pass** Record the sample count, timer overhead, and baseline and delayed distributions. Explain which statistics show the injected delay.

**Recall** How does timer overhead affect a short measurement? How can a closed-loop driver hide the latency of requests that would have arrived during a stall?

## Week 2 · 2026-11-30 · GPU architecture

**Why it matters.** A GPU is thousands of simple lanes behind a memory system that feeds them. SMs (streaming multiprocessors) run the threads. Threads move in warps of 32 that execute one instruction together (SIMT). HBM is high-bandwidth memory with high latency. Most inference time and cost comes down to two questions: does the work keep the SMs busy, and can HBM feed them fast enough? You cannot reason about a kernel, a batch size or a KV cache until you can name these parts and know their numbers for your device. It is the same problem you already know from the OMS: work mapped onto cores and caches, and a tail when it does not fit.

**Where it is used.**
- AI inference: decode is usually limited by HBM bandwidth, because every token reads all the weights and the KV cache. Batching exists to reuse each byte read across more requests.
- AI training: large clusters lose real time to the hardware itself. Meta's Llama 3 paper reports 466 job interruptions in a 54-day pre-training window on up to 16K H100s. Of the 419 unexpected ones, faulty GPUs caused 30.1% and HBM3 memory caused 17.2%. Knowing the parts is also knowing what fails.
- Trading: GPUs are used for risk, options pricing and backtests, not the tick-to-trade path. The reason is the launch and PCIe copy latency you will measure this week.
- Your OMS: host-to-device copy cost is the same lesson as crossing a process or NIC boundary. Bulk transfers amortize the cost; small chatty transfers pay it on every call.

**Study** [CUDA Programming Guide, 1.2 Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html), section 1.2.2 GPU Hardware Model (SMs, warps, SIMT). About 60 min. NVIDIA restructured the guide (last updated Oct 31, 2026) and the old `#hardware-implementation` anchor now lands on the index page. [An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) for the launch model. Optional: [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783), section 3.3.4 Reliability, for real GPU and HBM failure rates at scale. About 15 min. Skim your CPU cache sizes with `lscpu -C` so week 4 has a host baseline. The week's sources, in reading order, are in [`resources/week-02-gpu-architecture.md`](resources/week-02-gpu-architecture.md).

**Prototype** Query the device (`cudaGetDeviceProperties` or `nvidia-smi -q`). Record SM count, clock, global memory, L2 size, and the advertised memory bus. Time `cudaMemcpy` HostToDevice, DeviceToHost, and DeviceToDevice at a few sizes. If you have no GPU this week, compile the query program and run it on Colab, Kaggle, or a rental. Start [SI-15](projects/README.md#si-15-cuda-kernel-lab) as the folder for these numbers.

**Assignments** Draw the path from a host buffer to HBM to an SM. Note warp size and what occupancy means in one paragraph. Optional: a ten-line Rust program that only prints host CPU info, not a GPU stack.

**Measure** Advertised peak memory bandwidth if the vendor lists it for that part; measured copy bandwidth for the three directions; ratio of measured DeviceToDevice bandwidth to that peak. Occupancy of a trivial empty kernel if the occupancy calculator or Nsight reports it.

**Pass** Device properties and copy timings sit in the weekly entry with the GPU name. If execution is blocked, the entry says which access option you will use and what compiled locally.

**Recall** What work shares a warp? Why can a kernel that looks busy still be waiting on HBM?

**Report** [weekly entry](templates/weekly-report.md).

## Week 3 · 2026-12-07 · First CUDA kernels, bandwidth, and roofline

**Why** Vector add is small enough to audit. The question that transfers to serving is whether time is in the kernel, in copies, or in launch overhead. That is the same split as compute versus syscalls on an OMS hot path.

**Study** The CUDA guide to [timing](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#timing). A short roofline note: [Horace He, Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html) (arithmetic intensity and the ridge point). Warp divergence is the SIMT analog of the CPU branch-prediction lab, which is otherwise deferred.

**Prototype** Continue SI-15. Write a vector-add kernel. Check the output against a CPU reference. Time the kernel with CUDA events. Time copy plus kernel with a host timer that waits for completion. Repeat at a second vector size. Add one divergent kernel (a branch that depends on thread index) and one branchless version of the same work.

**Assignments** Sketch a roofline with a compute roof and a memory roof using the peaks you recorded in week 2, not a published H100 figure unless that is the GPU you ran on. Place vector add on the sketch from measured FLOPs and bytes.

**Measure** Kernel time and copy time at both sizes. Achieved memory bandwidth versus the DeviceToDevice peak from week 2. Occupancy if reported. Event time versus host time, and what the host timer includes. Relative time of the divergent kernel versus the branchless one.

**Pass** Output matches the CPU reference. Both sizes have kernel and copy timings. The roofline sketch uses peaks from *this* device.

**Recall** Which work can the host timer miss without synchronization? When can copies dominate the total time? Why does thread-dependent branching hurt a warp?

**Report** [weekly entry](templates/weekly-report.md).

## Week 4 · 2026-12-14 · GPU memory hierarchy, coalescing, and CPU caches

**Why** Uncoalesced GPU loads waste HBM the way strided CPU loads miss cache. KV cache layout, weight layout, and batching are memory-layout problems. The CPU cache and TLB lab belongs here so the two hierarchies sit in one week.

**Study** Drepper on [caches](https://lwn.net/Articles/252125/). CUDA best practices on [coalesced access](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory) and [shared memory](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#shared-memory). Kernel guide to [transparent huge pages](https://docs.kernel.org/admin-guide/mm/transhuge.html#monitoring-usage) for the CPU half.

**Prototype** In SI-15, copy a buffer with a coalesced pattern and with a strided pattern. Time a shared-memory tiled copy or a reduction that hits bank conflicts, then a padded version. On the host, start [SI-02 memlab](projects/README.md#si-02-memlab) far enough to sweep a randomized pointer chase across working-set sizes that fit in cache and sizes that exceed it. At one large size, compare base pages and transparent huge pages where you can verify the mapping in `/proc/PID/smaps`.

**Assignments** Write the GPU analog of a cache line: warp, sector, and transaction. Optional: one paragraph on how a paged KV block should be laid out so decode reads coalesce.

**Measure** GPU: achieved bandwidth coalesced versus strided; shared-memory version versus global-only; occupancy. CPU: time per load by working-set size and access order; page-size comparison only if both backings are verified.

**Pass** GPU coalescing result and CPU working-set curve are in the entry, or the missing half is marked blocked with a reason. Relate GPU steps to HBM/L2/shared memory and CPU steps to L1/L2/L3/DRAM.

**Recall** Why does a randomized dependent chain limit prefetching? What is a coalesced load from a warp's point of view? What must you hold fixed to attribute a timing difference to page size?

**Report** [weekly entry](templates/weekly-report.md).

## Week 5 · 2026-12-21 · Profiling with Nsight and CPU flame graphs

**Why** Width on a flame graph and a stall reason in Nsight are the same habit: do not change code until the profile names the limiter. Trading tails and inference tails both hide in the wrong timer if you only look at averages.

**Study** [Nsight Systems](https://docs.nvidia.com/nsight-systems/UserGuide/index.html) for the timeline (copies, kernels, gaps). [Nsight Compute](https://docs.nvidia.com/nsight-compute/ProfilingGuide/index.html) for roofline and stall reasons. [`perf-record(1)`](https://man7.org/linux/man-pages/man1/perf-record.1.html) and [CPU flame graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html).

**Prototype** Profile one SI-15 kernel with Nsight Systems. Capture memcpy versus kernel versus idle. If Nsight Compute runs on this GPU, record the top stall reason and the kernel's place on the roofline. On the CPU, profile the benchkit empty loop or the SI-02 chase with `perf record`. Change one implementation detail and collect a second profile. Use a user-space sampler if `perf` is unavailable.

**Assignments** Save both GPU and CPU artifacts, or record why one tool is missing (no GPU, no perf permissions, notebook runtime without Nsight).

**Measure** Fraction of the GPU timeline spent in memcpy, kernel, and idle. Top Nsight Compute stall reason if available. CPU: sample share of the largest stack; elapsed time for the same work before and after the change.

**Pass** You can point to a profile, not a guess, for the largest slice of time on at least one side (GPU or CPU). The other side is measured or marked unverified.

**Recall** What does width represent on a flame graph? When can elapsed time rise without a matching rise in CPU samples? What does a memcpy-dominated Nsight timeline imply for a decode step that reuses weights already on device?

**Report** [weekly entry](templates/weekly-report.md).

## Week 6 · 2026-12-28 · Transformer inference internals

**Why** Prefill and decode use the same weights and different hardware. Prefill is usually compute-heavy; decode is usually HBM-heavy because each new token rereads the KV cache. You cannot tune a kernel or a scheduler without that split. In an OMS, a burst of new orders and a stream of amends are also different shapes on the same core.

**Study** Karpathy, [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) (GPT from scratch, enough to name the blocks). The introduction of [PagedAttention](https://arxiv.org/abs/2309.06180) for the KV size formula. Write the forward pass in order: embeddings, RMSNorm, attention (MHA or GQA), RoPE, MLP, sampling.

**Prototype** Pick a named small model whose config you can read (for example a tiny Llama-style checkpoint). Compute KV cache bytes from `2 × layers × kv_heads × head_dim × bytes × tokens` at two context lengths. Run a short generation with [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/README.md) on CPU if the GPU is busy, or with the CUDA build if it is not. Hold the model and decode settings fixed. Use a short prompt and a long prompt.

**Assignments** One page in `notes/` that explains prefill versus decode with the hardware bound for each, written from memory, then checked.

**Measure** KV bytes from the formula versus bytes the engine reports or `nvidia-smi` shows, if you can separate weights from cache. Prompt token count, output token count. Prefill tokens/s or time to first token (TTFT). Decode tokens/s or time per output token (TPOT / inter-token latency).

**Pass** The formula and the run use the same model config. Short versus long prompt is explained in terms of prefill work and KV size, not a vibe.

**Recall** Why do prefill and single-token decode use the hardware differently? How does a longer context affect the KV cache? What changes if you switch MHA to GQA?

**Report** [weekly entry](templates/weekly-report.md).

## Week 7 · 2027-01-04 · Decode loop and KV cache

**Why** Serving engines spend most of decode in a loop that appends one token and rereads KV. That loop is the prototype for [SI-16](projects/README.md#si-16-toy-decode-loop). Getting it correct on a tiny model is the check that later engine numbers mean something.

**Study** A small reference forward pass such as [llm.c](https://github.com/karpathy/llm.c) or a tiny Llama implementation. Sampling only needs greedy decode this week.

**Prototype** Start SI-16: a C++ decode loop that stores K and V per layer and reuses them. Use CUDA for GEMM if the week 3 environment is ready; otherwise a CPU matmul is a valid first milestone. Check greedy tokens against a PyTorch or llama.cpp reference for a few steps on a tiny model. Break it on purpose: corrupt one KV entry and confirm the output diverges.

**Assignments** Log per-layer time: QKV projection, attention, MLP. Optional Rust tokenizer wrapper only if tokenization is the messy part; do not rewrite the loop twice.

**Measure** Tokens/s for greedy decode at a fixed prompt. Time per layer broken into GEMM versus attention. KV bytes allocated versus the week 6 formula. GPU memory if CUDA is in use. TTFT for the prompt versus TPOT for the first 32 output tokens, or whatever length stays cheap.

**Pass** Reference tokens match for the checked steps. The KV reuse path is faster than recomputing K/V from scratch on the same prompt, or you explain why it is not (for example the model is too small and the overhead wins).

**Recall** What is stored in the KV cache, and what is recomputed each step? Which bound do you expect as sequence length grows with batch 1?

**Report** [weekly entry](templates/weekly-report.md).

## Week 8 · 2027-01-11 · Attention, FlashAttention, and MoE routing

**Why** Naive attention materializes an `S×S` matrix. FlashAttention tiles so HBM traffic stays linear in sequence length for the working set it keeps on-chip. MoE routing is dispatch: tokens choose experts, load imbalance wastes SMs, the same way an OMS router that pins all flow to one core wastes the rest.

**Study** [FlashAttention](https://arxiv.org/abs/2205.14135) enough to explain the IO argument. [FA-2](https://arxiv.org/abs/2307.08691) if time remains. A short MoE note: expert count, top-k routing, and why expert parallel exists. [SI-05](projects/README.md#si-05-fused-kernels) is the depth follow-on, not this week's build.

**Prototype** Time naive attention and a tiled or online-softmax version on modest sequence lengths that fit the modest GPU. Check against a CPU or PyTorch reference within a stated tolerance. For MoE, you do not need a full Mixtral: simulate token-to-expert assignment for a fixed expert count and plot tokens per expert for uniform versus skewed routing.

**Assignments** Estimate HBM bytes for naive attention versus a FlashAttention-style pass at one sequence length. Optional: one Triton softmax or attention tutorial kernel, compared with the CUDA version on the same size.

**Measure** Attention time versus sequence length for both implementations. Peak memory if you can measure it. Tokens per expert for the two routing distributions. Arithmetic intensity of the naive kernel if you place it on the week 3 roofline.

**Pass** Correctness check for the attention path you wrote. The IO estimate is written next to the measured times, and any gap is explained (launch overhead, not actually IO-bound, and so on).

**Recall** Why does naive attention grow faster in memory than FlashAttention's working set? What happens to throughput if one expert receives most tokens?

**Report** [weekly entry](templates/weekly-report.md).

## Week 9 · 2027-01-18 · PagedAttention, continuous batching, and KV capacity

**Why** Static batching waits for the slowest sequence. Continuous batching admits new prefill when a decode slot frees, which is admission control. Without paging, a short and a long request reserve the same slab. The OMS analog is a bounded queue with load shedding: a larger reservation raises tail latency. This week folds the old overload lab into the GPU.

**Study** Orca, [continuous batching](https://www.usenix.org/conference/osdi22/presentation/yu) (OSDI '22). [PagedAttention / vLLM](https://arxiv.org/abs/2309.06180) (block tables, allocator). [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart.html) or SGLang's equivalent. Google SRE on [queue management and load shedding](https://sre.google/sre-book/addressing-cascading-failures/) for the host-side analog.

**Prototype** Estimate max concurrent sequences from GPU memory: weights plus KV pages at a stated page size and max context. Run one engine (vLLM, SGLang, or llama.cpp) with mixed prompt lengths if the GPU can hold a small model. Drive it below capacity, above the KV budget, and below again. Compare a fixed max-batch setting with the engine's continuous batching if both are reachable. On CPU-only, run llama.cpp and still do the capacity arithmetic.

**Assignments** Build a tiny host queue in front of a fake GPU worker (fixed service time, fixed slot count) if the engine will not let you see rejects. Measure p99 accepted latency, peak depth, and rejects. That is the old bounded-queue lab, now named as a scheduler.

**Measure** GPU memory used versus the KV formula. Max concurrency before allocation fails. TTFT and TPOT versus concurrency. Rejects or waiting time when over capacity. p99 of accepted work for two queue or batch caps on the same arrival schedule.

**Pass** Capacity arithmetic is on the page. Overload produces explicit rejection, stall, or OOM that you recorded, not a silent hang you did not notice.

**Recall** Why can a larger queue or a larger reserved KV slab increase tail latency? What does a block table buy you that a contiguous per-sequence allocation does not?

**Report** [weekly entry](templates/weekly-report.md).

## Week 10 · 2027-01-25 · Serving engines: quantization, speculative decoding, CUDA graphs, Triton

**Why** Decode is often HBM-bound, so weight-only quantization cuts bytes per token. Speculative decoding spends extra compute to skip decode steps. CUDA graphs cut launch overhead, which is the GPU cousin of io_uring batching. Triton is how many engines write fused kernels without a full CUTLASS ladder. TensorRT-LLM is a compiled production path: read what it changes, run it only if the modest GPU and the week still have room.

**Study** Engine docs for quantization and speculative decoding in [vLLM](https://docs.vllm.ai/en/latest/) or [SGLang](https://docs.sglang.ai/). CUDA graphs in the [CUDA programming guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#cuda-graphs). [Triton tutorials](https://triton-lang.org/main/getting-started/tutorials/index.html). TensorRT-LLM at read level: what the compiler takes in and which knobs (quantization, graphs, in-flight batching) overlap this week.

**Prototype** Same small model, same prompts, same output length. Baseline run. One quantized run if the engine supports it on this GPU. Speculative decoding if a draft model or built-in method fits; otherwise skip and write why. Capture a CUDA graph for the week 3 vector-add or for one decode step if the engine exposes graphs. Optional: one Triton kernel versus the CUDA kernel from week 3 or a softmax from week 8.

**Assignments** Start [SI-17](projects/README.md#si-17-serving-bench) far enough that next week can reuse the command line: model, prompt set, and how you record TTFT and TPOT.

**Measure** Tokens/s, TTFT, TPOT, p50 and p99 of inter-token latency, for each engine setting that actually ran. Graph replay time versus eager launch for the tiny kernel. Triton versus CUDA for that kernel if both exist. GPU memory for baseline versus quantized.

**Pass** Baseline numbers exist. Every extra setting is either measured on the same workload or explicitly skipped. Do not copy a blog's tokens/s.

**Recall** Which bound does weight-only quantization change? When does a CUDA graph *not* help? What has to match for speculative decoding to accept a draft token?

**Report** [weekly entry](templates/weekly-report.md).

## Week 11 · 2027-02-01 · Distributed inference and NCCL

**Why** Tensor parallel splits GEMMs across GPUs and pays an all-reduce. Pipeline parallel splits layers and pays bubbles. Expert parallel sends tokens to experts. Collectives are the network. Trading already has fan-out and A/B feeds; the new piece is NCCL on NVLink or PCIe, not multicast UDP. Kernel-bypass receive stays in the trading catalog after week 13.

**Study** Megatron-style tensor parallel: [Megatron-LM](https://arxiv.org/abs/1909.08053) enough to name column-parallel and row-parallel linear layers. NCCL: [nccl-tests](https://github.com/NVIDIA/nccl-tests) README and the collective list (all-reduce, all-gather, reduce-scatter). DistServe or a short disaggregated prefill/decode note if time remains.

**Prototype** On one GPU, compute communication volume for tensor parallel size 2 on the week 6 model: bytes per decode step for the all-reduce on the residual stream. If you rent a multi-GPU hour, run `nccl-tests` all-reduce and record bus bandwidth. If you stay on one GPU, time a host or CUDA all-reduce of a shard-sized buffer as a lower bound that is *not* NCCL across devices. Do not treat that as NVLink.

**Assignments** Draw TP versus PP versus EP for one transformer block. Note where KV cache lives in each scheme.

**Measure** Bytes per decode step for TP=2 from the formula. If `nccl-tests` ran: reported bus bandwidth and time for the message size you chose. If not: mark interconnect bandwidth unverified. Estimated comm time versus compute only when both sides were measured on the same machine.

**Pass** The volume formula is on the page with the model config. Any bandwidth number has a command and a device count.

**Recall** Which collective sits after a row-parallel linear layer? Why can pipeline parallel leave an SM idle? Why is expert parallel sensitive to routing imbalance from week 8?

**Report** [weekly entry](templates/weekly-report.md).

## Week 12 · 2027-02-08 · Inference operations: routing, cache reuse, cost, failure under load

**Why** The product is tokens under a latency SLO at a cost you can defend. Prefix and KV reuse are sticky routing. Autoscaling on utilization without watching TTFT overloads the box. Failure under load is the OMS lesson again: timeouts, retries, and full queues. This week is [SI-17](projects/README.md#si-17-serving-bench) and a small [SI-18](projects/README.md#si-18-prefix-router) experiment, not a platform.

**Study** SGLang [RadixAttention](https://arxiv.org/abs/2312.07104) for prefix-cache affinity. Engine metrics for cache hit rate and GPU utilization. Open-loop load and coordinated omission from week 1 (Gil Tene). Observability: one GPU metric, one latency histogram, one reject counter.

**Prototype** Drive one engine with an **open-loop** generator. Reuse SI-01 ideas: scheduled arrivals, not a closed inner loop that hides stalls. Workload A: shared system prompt, many suffixes. Workload B: unique prompts. Compare round-robin versus prefix-sticky placement even if the second "replica" is a second process on the same GPU or a simulated cache. Raise offered load until p99 TTFT breaks or the engine rejects. Inject one fault: kill a replica, fill KV until admission fails, or pause the worker.

**Assignments** Cost per million output tokens: use the rate on the rental invoice, or a rate you write down as an assumption, never a guessed spot price presented as fact. SI-17's write-up should be able to stand alone later if you publish it. You are not publishing in this repository.

**Measure** TTFT p50 and p99. TPOT / ITL p50 and p99. Tokens/s. GPU utilization. Cache hit rate if the engine reports it. Rejects and timeouts. Cost per million tokens with the rate source named. Sample count for every percentile.

**Pass** Open-loop versus a closed-loop control run shows whether coordinated omission mattered. The fault run has a stated failure and a stated client-visible result. The write-up lists hardware, model, commands, and the cost assumption.

**Recall** Why does prefix affinity change TTFT on a shared-prompt workload? How can GPU utilization look healthy while p99 is already bad? What does an open-loop generator record that a closed loop omits?

**Report** [weekly entry](templates/weekly-report.md).

## Week 13 · 2027-02-15 · Review, write-up, and specialization

Rerun one SI-15 kernel (bandwidth or occupancy) and one SI-17 serving point. Compare the new evidence with the earlier result and explain meaningful differences.

Finish the SI-17 write-up draft: workload, environment, TTFT, TPOT, p99, tokens/s, cost per million tokens, and the failure case. Keep it in the project folder until you choose to publish it yourself.

Choose one specialization and one first project from the [project catalog](projects/README.md#specializations). Add the choice to the weekly entry. Define the first milestone with a target workload, a correctness property, and an observable pass condition. Record what evidence from the breadth labs led to the choice.

During depth work, use the same weekly entry for one project milestone at a time. Use the project's acceptance checks and `RESULTS.md` to close it.

If you pick low-latency trading or reliability, start the deferred CPU-side labs listed below rather than jumping into SI-09.

**Recall** Which bound limited your decode runs: compute, HBM, launch overhead, or the host scheduler? What would have to change for that bound to move?

**Report** [weekly entry](templates/weekly-report.md).

## Where the CPU-side weeks went

These subjects were weeks 2 to 12 on the previous plan. None of them is deleted. Track files still hold the full checklist.

| Old subject | Old week | Where it lives now |
|:--|:--:|:--|
| Pipeline, branches, branch prediction | 2 | Deferred after week 13 (track 0 CPU). Warp divergence in week 3 is the GPU analog, not a replacement for `perf` branch-misses on the host. |
| Caches, prefetching, TLB | 3 | Folded into week 4 with GPU coalescing and shared memory. Finish SI-02 in any specialization that still needs host curves. |
| Overload and bounded queues | 4 | Folded into week 9 (KV capacity, continuous batching, admission control) and week 12 (failure under load). |
| Coherence and false sharing | 5 | Deferred after week 13 (track 0 memory, SI-02). Host scheduler threads in serving can reuse it if two CPU workers share a line. |
| System calls and scheduling | 6 | Deferred after week 13 (track 0 OS). Week 1 already times `clock_gettime`. CUDA graphs in week 10 are the GPU analog of batching submissions. |
| `perf` and CPU flame graphs | 7 | Folded into week 5 with Nsight Systems and Nsight Compute. |
| Kernel bypass, Linux receive path, packet loss | 10 | Deferred after week 13 (track 3). Week 11 is NCCL and interconnects, not AF_XDP. SI-07 stays a trading depth project. |
| TLA+ on an order state machine | 11 | Deferred after week 13 (track 2). Do it in the reliability specialization, or earlier if an OMS bug needs a model. |
| Storage, `fsync`, `io_uring`, restart recovery | 12 | Deferred after week 13 (track 5). Optional when checkpoint or sequence-store durability matters. |

False sharing, syscalls, kernel bypass, TLA+, and storage are not required to finish the inference breadth sequence. Tick them when you run them.

# Week 2 · GPU architecture

## Why it matters and where it is used

**Why it matters.** A GPU is thousands of simple lanes behind a memory system that feeds them. SMs (streaming multiprocessors) run the threads. Threads move in warps of 32 that execute one instruction together (SIMT). HBM is high-bandwidth memory with high latency. Most inference time and cost comes down to two questions: does the work keep the SMs busy, and can HBM feed them fast enough? You cannot reason about a kernel, a batch size or a KV cache until you can name these parts and know their numbers for your device. It is the same problem you already know from the OMS: work mapped onto cores and caches, and a tail when it does not fit.

**Where it is used.**
- AI inference: decode is usually limited by HBM bandwidth, because every token reads all the weights and the KV cache. Batching exists to reuse each byte read across more requests.
- AI training: large clusters lose real time to the hardware itself. Meta's Llama 3 paper reports 466 job interruptions in a 54-day pre-training window on up to 16K H100s. Of the 419 unexpected ones, faulty GPUs caused 30.1% and HBM3 memory caused 17.2%. Knowing the parts is also knowing what fails.
- Trading: GPUs are used for risk, options pricing and backtests, not the tick-to-trade path. The reason is the launch and PCIe copy latency you will measure this week.
- Your OMS: host-to-device copy cost is the same lesson as crossing a process or NIC boundary. Bulk transfers amortize the cost; small chatty transfers pay it on every call.

### Pinned vs pageable host memory

Why it matters. The GPU's copy engine moves data with DMA. It reads physical memory directly and the OS is not involved. A normal `malloc` buffer is pageable: the kernel can swap a page out or move it at any time, so the device cannot safely DMA from it. For a pageable copy the driver first copies your data into its own pinned staging buffer, then DMAs from there. That is two copies and a CPU memcpy on the path. With pinned (page-locked) memory, the DMA engine reads your buffer directly. PCIe is already the narrowest link: roughly 16 GB/s per direction for Gen3 x16 and roughly 32 GB/s for Gen4 x16, against hundreds of GB/s or more for HBM. So whether the host buffer is pinned decides whether you get close to that link speed. Thursday's copy timings mean nothing unless you know which kind of buffer you used.

Where it is used.
- AI inference: vLLM allocates its CPU swap space for KV cache blocks in pinned memory when the platform supports it, so moving blocks between GPU and CPU runs at DMA speed.
- AI training: PyTorch `DataLoader(pin_memory=True)` plus `.to(device, non_blocking=True)` is the standard way to overlap batch copies with compute.
- Trading: kernel-bypass NIC stacks such as DPDK and ef_vi DMA into locked hugepage buffers for the same reason. The device needs memory the OS will not move.
- Your OMS: `mlockall` and prefaulting on the hot path avoid page faults. The trade-off is the same as with pinning: locked memory is taken away from the rest of the box, so you pin what you need, not everything.

## Sources (reading order)

Start with the CUDA Programming Guide.

1. [CUDA Programming Guide, section 1.2 Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html), section 1.2.2 GPU Hardware Model (SMs, warps, SIMT). NVIDIA restructured the guide (last updated Oct 31, 2026) and the old `#hardware-implementation` anchor now lands on the index page. About 60 min.

2. [An Even Easier Introduction to CUDA](https://developer.nvidia.com/blog/even-easier-introduction-cuda/) for the launch model.

3. Optional: [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783), section 3.3.4 Reliability, for real GPU and HBM failure rates at scale. About 15 min.

4. [How to Optimize Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-optimize-data-transfers-cuda-cc/) (Mark Harris, NVIDIA Technical Blog, Dec 2012). Why pageable host copies go through a pinned staging buffer, why pinned memory is faster, and why to batch small transfers. About 20 min.

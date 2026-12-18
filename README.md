## Hi, I'm Jiale

I'm an undergraduate in IoT Engineering at Hohai University (2024 – 2028). I work on storage and data movement for LLM inference, mainly how KV cache is stored and transferred.

### Open source

**[Mooncake](https://github.com/kvcache-ai/Mooncake)** | KV cache store and transfer engine

- Fixed how the storage benchmark reports multi-threaded throughput. At 16 threads it printed 315 MB/s for a run that moved about 4.4 GB/s. ([#6119](https://github.com/kvcache-ai/Mooncake/pull/6119), merged)

**[NIXL](https://github.com/ai-dynamo/nixl)** | NVIDIA's data transfer library for inference

- Split the POSIX backend's single locked I/O queue into several. In a lock-contention benchmark (16 threads, each re-reading one 4 KiB block with direct I/O), throughput went from 0.36 to 1.64 GB/s. ([#2945](https://github.com/ai-dynamo/nixl/pull/2945), in review)

**[UCX](https://github.com/openucx/ucx)** | communication framework used by NIXL and Open MPI

- When the module that reports GPU allocations fails to load, the memory-type cache now turns itself off and UCX asks the driver instead. Before, GPU buffers were taken for host memory and a send could crash. ([#12673](https://github.com/openucx/ucx/pull/12673), in review)

### Projects

- **[SLOServe](https://github.com/stars-spark/SLOServe)**: admission and scheduling in front of a real vLLM server, measured on one GPU. Capping long outputs cut mean queue wait from 2.78 s to 0.26 s, at the cost of 36% token throughput. 
- **[steel-ball-yolo-edge-benchmark](https://github.com/stars-spark/steel-ball-yolo-edge-benchmark)**: a detector taken from labeling to an edge NPU, 46.5 FPS on MaixCAM2 including capture and display.
- **[chinese-offensive-detection](https://github.com/stars-spark/chinese-offensive-detection)**: nine classifiers compared on Chinese offensive-language data, with tests on disguised words and anti-discrimination comments.

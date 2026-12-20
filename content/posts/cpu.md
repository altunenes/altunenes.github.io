+++
title = "GStreamer Parallel Video Processing: Worker Count vs Batch Size"
date = "2025-06-30"

[taxonomies]
tags = ["cpu", "gstreamer", "video", "rust", "experiment"]
+++

Throwing more worker threads at a video pipeline does not always make it faster. In this benchmark on an M3 MacBook Air, jumping from 4 workers to 6 actually made processing **slower** (7.4s to 8.8s), and 8 workers barely beat 4 (7.2s) while cutting efficiency in half.

This came out of an earlier [GStreamer Discourse thread](https://discourse.gstreamer.org/t/optimizing-video-frame-processing-with-gstreamer-gpu-acceleration-and-parallel-processing/4190) on parallel frame processing. Full code is on [GitHub](https://github.com/altunenes/gstreamer-parallelism-study).

## <span style="color:orange;">Test setup</span>

To measure pure CPU scaling without disk or decoder I/O getting in the way, the program runs in two phases:

1. **Decode:** GStreamer sequentially decodes a 60 second Big Buck Bunny clip (1440 frames, 1.26 GB total) into RAM.
2. **Process:** The main thread groups frames into fixed batches (4, 10, or 20 frames) and sends them over `crossbeam` channels to a `std::thread` pool. Each worker runs a heavy synthetic CPU load (matrix multiplication plus recursive Fibonacci).

I used `std::thread` with `crossbeam` instead of async/await because the load is purely CPU bound. Blocking threads inside an async runtime would just add scheduler noise to the numbers.

* **Hardware:** MacBook Air M3, 16 GB RAM (1.26 GB frame buffer fits with plenty of headroom)
* **Workload:** 1440 frames, batch sizes of 4 (360 batches), 10 (144 batches), and 20 (72 batches)

## <span style="color:orange;">Results</span>

### <span style="color:orange;">Worker count (at each count's best batch size)</span>

| Workers | Total Time | Avg Frame Time | Speedup | Efficiency | Best Batch | Contention |
|---------|------------|----------------|---------|------------|------------|------------|
| 1       | 21.8s      | 14.4ms         | 1.00x   | 100%       | N/A        | -          |
| 2       | 11.3s      | 15.1ms         | 1.94x   | 97%        | 10         | Low        |
| 4       | 7.4s       | 19.9ms         | 2.96x   | 74%        | 10         | Medium     |
| 6       | 8.8s       | 35.7ms         | 2.48x   | 41%        | 20         | Medium     |
| 8       | 7.2s       | 39.0ms         | 3.02x   | 38%        | 20         | Medium     |

### <span style="color:orange;">Total time by worker count and batch size</span>

| Workers | Batch 4 | Batch 10   | Batch 20  | Optimal |
|---------|---------|------------|-----------|---------|
| 1       | 22.02s  | 21.80s     | 21.99s    | Any     |
| 2       | 11.74s  | **11.25s** | 12.05s    | 10      |
| 4       | 9.71s   | **7.37s**  | 9.39s     | 10      |
| 6       | 9.22s   | 8.93s      | **8.77s** | 20      |
| 8       | 8.14s   | 7.22s      | **7.19s** | 20      |

## <span style="color:orange;">What happened</span>

* **4 workers is the sweet spot here:** Scaling holds up through 4 workers (7.4s, 74% efficiency, 19.9ms per frame). At 6 workers, average frame time jumps to 35.7ms and total time regresses to 8.8s as threads contend for cache and memory bandwidth. Going to 8 workers claws back the time (7.2s), but only by burning twice the threads for a 0.2s gain.
* **Batch size matters as much as thread count:** On 1 worker, batch size barely moves the needle (21.8s to 22.0s), proving the swings are purely parallel coordination overhead. On 4 workers, picking batch size 4 instead of 10 cost over 30% in total runtime (9.71s vs 7.37s).
* **More workers need bigger batches:** Pools of 2 to 4 workers peaked at batch size 10 (enough chunks for load balancing without excessive channel traffic). Pools of 6 to 8 workers needed batch size 20 to cut synchronization overhead and keep cache locality.

These exact numbers belong to an M3 Air and this synthetic workload, so real video filters will land on different sweet spots. The useful rule is that worker count and batch size interact enough to swing throughput by 30%+, so tuning one without the other leaves performance on the table.
+++
title = "Why a streaming speech model ran faster on CPU than on GPU"
date = "2026-10-20"

[taxonomies]
tags = ["rust", "audio", "gstreamer", "ml"]
+++

Back in March I wanted to clean noisy speech live from a microphone in Rust. NVIDIA has [Real-time RE-USE](https://huggingface.co/nvidia/Real-time_RE-USE), a streaming Mamba model that takes one 20 ms audio frame at a time.

I assumed it belonged on the GPU. Neural network, live audio, GPU. So I exported it to ONNX and ran it through [`ort`](https://github.com/pykeio/ort). After months of fighting it, the thing I ended up shipping, [reuse-rs](https://github.com/altunenes/re-use-rs), is plain Rust on the CPU, and it runs faster.

First, here is what it sounds like (clean original, noisy, and cleaned by reuse-rs, from [VoiceBank-DEMAND](https://huggingface.co/datasets/JacobLinCool/VoiceBank-DEMAND-16k)):

<div align="center">

| Original (clean) | Noisy | reuse-rs, 8 layers |
|:-:|:-:|:-:|
| <video width="100%" controls playsinline><source src="/videos/reuse/vb_original.mp4" type="video/mp4"></video> | <video width="100%" controls playsinline><source src="/videos/reuse/vb_noisy.mp4" type="video/mp4"></video> | <video width="100%" controls playsinline><source src="/videos/reuse/vb_8layers.mp4" type="video/mp4"></video> |

</div>

## <span style="color:orange;">ONNX road</span>

Mamba's core is a selective scan: a small state per channel that decays and updates every step. ONNX has no op for that. The closest match is `com.microsoft.LinearAttention`, a contrib op in ONNX Runtime, so I mapped the scans onto it and reported a couple of runtime bugs along the way ([onnxruntime#27796](https://github.com/microsoft/onnxruntime/issues/27796), [#27996](https://github.com/microsoft/onnxruntime/pull/27996)).

The numbers per 20 ms frame on my M3 Air:

* **WebGPU:** 16.9 ms with 4 layers, 20.6 ms with 8. Anything over 20 ms falls behind the microphone.
* **CPU (ONNX Runtime):** about 70 ms.
* **CoreML:** graph split, fell back to CPU, 168 to 198 ms.

I also tested NVIDIA's larger offline model (30 bidirectional layers): 0.19 to 0.33x real time on WebGPU and 3.3 to 3.9 GB of RAM. At one point I loaded several backends in one process to compare them and watched it eat 26 GB of RAM.

I never considered writing the model myself because the GPU and runtime felt like the "serious" path. Then I actually looked at the shape of the problem: every step is **one** frame, 321 frequency bins. You cannot batch the future from a live mic, and every frame depends on the previous state.

For each tiny frame, the GPU had to launch kernels, do a tiny burst of math, and sync back. The WebGPU numbers already gave it away: doubling from 4 to 8 layers only added 3.7 ms. Most of those ~17 ms were fixed frame overhead, not model compute.

So I rewrote it in plain Rust. Convolutions are im2col plus one matrix multiply (Accelerate on macOS, [`matrixmultiply`](https://crates.io/crates/matrixmultiply) elsewhere). Because RE-USE uses a fixed state size of 16 everywhere, the scan becomes `[f32; 16]` and three tight loops the compiler can vectorize:

```rust
fn scan16(s: &mut [f32; 16], a: &[f32; 16], delta: f32, dx: f32,
          b: &[f32; 16], c: &[f32; 16]) -> f32 {
    let mut decay = [0f32; 16];
    for n in 0..16 {
        decay[n] = fast_exp(delta * a[n]);
    }
    let mut out = [0f32; 16];
    for n in 0..16 {
        s[n] = decay[n] * s[n] + dx * b[n];
        out[n] = s[n] * c[n];
    }
    let mut acc = [0f32; 4];
    for n in 0..16 {
        acc[n % 4] += out[n];
    }
    (acc[0] + acc[1]) + (acc[2] + acc[3])
}
```

`fast_exp` is a polynomial `exp` (around 1 ulp) written so the loop stays vectorized, because calling `f32::exp` inside it blocks auto vectorization. Independent channels run in parallel with `rayon`.

Because a denoiser can "sound fine" while quietly drifting, I checked every output against a **float64** PyTorch reference:

| | Difference from float64 reference |
|---|---|
| reuse-rs | **1.5e-6** |
| ONNX export through `ort` | 2.4e-3 |

1.5e-6 is about as close as PyTorch's own float32 run gets.

## <span style="color:orange;">Benchmarks</span>

Same M3 (8 cores, 16 GB), idle, time per 20 ms frame:

| Layers | reuse-rs (CPU) | ONNX Runtime (WebGPU) |
|---|---|---|
| 4 | **8.4 ms** | 16.9 ms |
| 6 | **11.5 ms** | 17.4 ms |
| 8 | **14.7 ms** | 20.6 ms |

RAM dropped from ~420 MB to ~150 MB, and CPU time scales cleanly with layer count (+6.3 ms from 4 to 8 layers), meaning the cycles actually go into the model.

Without Accelerate (the `matrixmultiply` path), 8 layers take 21.4 ms on the same machine, so 4 to 6 layers is the safer default on other platforms. The CPU also needs headroom: frame times rose when I ran it alongside a game.

## <span style="color:orange;">Fewer layers</span>

The model was trained so you can exit after any of 3 to 12 layers, each with its own decoder. I could not hear a difference between 4 and 8 layers, so I measured SI-SDR on the clip above (higher is better):

| | SI-SDR |
|---|---|
| Noisy | 4.5 dB |
| 4 layers | 16.4 dB |
| 6 layers | 16.6 dB |
| 8 layers | 16.7 dB |

0.3 dB difference for 1.75x the speed. One clip, sure, but it matches my ears.

<div align="center">

| 4 layers | 6 layers |
|:-:|:-:|
| <video width="100%" controls playsinline><source src="/videos/reuse/vb_4layers.mp4" type="video/mp4"></video> | <video width="100%" controls playsinline><source src="/videos/reuse/vb_6layers.mp4" type="video/mp4"></video> |

</div>

## <span style="color:orange;">Using reuse-rs</span>

```rust
use reuse_rs::Denoiser;

let mut denoiser = Denoiser::load("realtime_reuse/model.safetensors", 4)?;
// 16 kHz mono samples, in whatever chunks they arrive.
let clean = denoiser.process(&noisy_chunk)?;
// At the end of the stream:
let rest = denoiser.flush()?;
```

Output latency is one frame (20 ms). Other sample rates (8 to 48 kHz) and lookahead (up to 2 future frames, 20 ms each) go through `Config`:

```rust
use reuse_rs::{Config, Denoiser};

let config = Config { layers: 4, sample_rate: 48000, look_ahead: 1 };
let mut denoiser = Denoiser::with_config("realtime_reuse/model.safetensors", config)?;
```

Lookahead only added ~0.1 dB SI-SDR on the clip above, so for a live mic I leave it at 0. I am also wrapping it as a `reusedenoise` GStreamer element so it drops straight into pipelines.

## <span style="color:orange;">Limits</span>

* **Background speech:** when the noise is other people talking, it struggles. From the model's point of view, that is speech too (more examples in the [README](https://github.com/altunenes/re-use-rs)). If you do not need live processing, NVIDIA's offline model handles it better, and [SpeechLens](https://github.com/faraday/SpeechLens) runs it on Apple Silicon.
* **Sample rate:** all timings above are at 16 kHz. At 48 kHz each frame is roughly 3x the work (~25 ms for 4 layers on M3, too slow for live audio), so resample to 16 kHz for live streams.
* **License:** the code is MIT/Apache-2.0, while NVIDIA's weights are **non-commercial**.

The GPU was not broken here, just the wrong shape for one stream of tiny sequential frames. The CPU was sitting right there the whole time.

* GitHub: [altunenes/re-use-rs](https://github.com/altunenes/re-use-rs)
* crates.io: [reuse-rs](https://crates.io/crates/reuse-rs)
+++
title = "Randomness: CPU & GPU"
date = "2025-08-09"

[taxonomies]
tags = ["gpu", "cpu", "randomness", "shaders"]
+++

Random number generators on CPUs usually keep an internal state and update it on every call. That breaks down on GPUs, where thousands of threads need numbers at the same time. Sharing and synchronizing one mutable state across all of them would erase the parallelism you wanted in the first place.

GPUs handle this by going stateless. Instead of mutating shared state, each thread hashes its own unique inputs (like pixel coordinates `gl_FragCoord.xy` and time `iTime` in ShaderToy) directly into a pseudorandom float:

```glsl
float hash(vec2 p, float t) {
    vec2 p_with_time = p + vec2(t);
    return fract(sin(dot(p_with_time, vec2(12.9898, 78.233))) * 43758.5453);
}

float randomValue = hash(gl_FragCoord.xy, iTime);
```

This `sin` hash is fine for quick visual noise, though `sin` precision varies across GPU hardware and starts showing artifacts at large inputs (integer hashes like PCG or xxHash are safer when quality matters). Production scientific libraries use the same stateless principle with stronger counter-based hashes to produce uncorrelated streams in parallel (Salmon et al., 2011).

## <span style="color:orange;">The real bottleneck</span>

Even with a parallel algorithm, the GPU is not automatically faster. Benchmarks show a crossover point around 10,000 numbers: below that, kernel launch overhead usually makes a modern CPU faster (Askar et al., 2021).

Above that point, the bottleneck shifts to memory transfer. If you generate random numbers on the GPU and copy them back to the CPU, the transfer often dominates the runtime. One study measured data movement taking an average of seven times longer than the generation itself (Gregg & Hazelwood, 2011). The rule is simple: generate your random numbers on the same device that consumes them.

## <span style="color:orange;">References</span>

Askar, T., Shukirgaliyev, B., Lukac, M., & Abdikamalov, E. (2021). Evaluation of Pseudo-Random Number Generation on GPU Cards. *Computation*, 9(12), 142.

Gregg, C., & Hazelwood, K. M. (2011). Where is the data? Why you cannot debate CPU vs. GPU performance without the answer. *IEEE ISPASS*, 134-144.

Salmon, J. K., Moraes, M. A., Dror, R. O., & Shaw, D. E. (2011). Parallel random numbers: As easy as 1, 2, 3. *SC '11*, 1-12.
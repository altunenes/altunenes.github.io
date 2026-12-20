+++
title = "Why Shaders Turn Black: negatives in pow() and sqrt()"
date = "2025-08-13"

[taxonomies]
tags = ["gpu", "math", "shaders", "glsl"]
+++

Random black pixels in a shader usually come down to a silent domain error in `sqrt()` or `pow()`.

In GLSL, `sqrt(x)` is undefined for `x < 0`, and `pow(x, y)` is undefined for any `x < 0` (even when `y` is an integer) or when `x == 0` and `y <= 0`. Most GPUs emit `NaN`, which poisons every calculation downstream and renders as black. Compilers rarely warn you.

## <span style="color:orange;">The error and the fix</span>

Left side (red) runs the math directly. Right side (green) wraps the input in `abs()`.

**1. `y = sqrt(sin(x))`** (gaps appear wherever `sin(x)` goes negative)

<div align="center">
<iframe width="640" height="360" frameborder="0" src="[https://www.shadertoy.com/embed/W3yXWc?gui=true&t=10&paused=true&muted=false](https://www.shadertoy.com/embed/W3yXWc?gui=true&t=10&paused=true&muted=false)" allowfullscreen></iframe>
</div>

**2. `y = pow(sin(x), 2.5)`**

<div align="center">
<iframe width="640" height="360" frameborder="0" src="[https://www.shadertoy.com/embed/33GSDc?gui=true&t=10&paused=true&muted=false](https://www.shadertoy.com/embed/33GSDc?gui=true&t=10&paused=true&muted=false)" allowfullscreen></iframe>
</div>

<small><em>Note: if a ShaderToy embed looks blank, try refreshing the page.</em></small>

Because the result is undefined, different GPUs fail in different ways. Desktop GPUs usually leave clean gaps. On an iPhone 6s, `sqrt()` silently hides the gap while `pow()` renders solid black columns across the frame:

<div align="center" style="display: flex; justify-content: center; gap: 10px; flex-wrap: wrap;">
    <img src="/images/iphone6s_1.jpg" width="48%" alt="iPhone 6s screenshot of sqrt shader without gaps">
    <img src="/images/iphone6s_2.jpg" width="48%" alt="iPhone 6s screenshot of pow shader with black columns">
</div>
<div align="center">
<small><em>iPhone 6s output: no visible gap on <code>sqrt</code>, vertical black columns on <code>pow</code>.</em></small>
</div>

## <span style="color:orange;">Why it breaks, and when abs() lies</span>

GPUs typically implement `pow(x, y)` as `exp2(y * log2(x))` [1, 2]. Pass a negative base into `log2(x)` and the hardware produces `NaN`, even if the exponent is an integer.

Slapping `abs()` on everything stops the black pixels, but it can introduce silent math bugs. Take `(-2)^3`:

* `pow(-2.0, 3.0)` is undefined under the `log2`/`exp2` path.
* `pow(abs(-2.0), 3.0)` returns `8.0` instead of `-8.0`, flipping lighting or procedural shapes.

When you need to preserve the sign for odd powers, keep it branchless:

```glsl
float result = pow(abs(x), y) * sign(x);
```

Avoid guarding with `if (x >= 0.0)` in hot paths, since branches cause thread divergence across GPU warps ([theorangeduck](https://theorangeduck.com/page/avoiding-shader-conditionals), [3]). In practice, three habits cover almost every case:

* Use `x * x` instead of `pow(x, 2.0)` for small integer powers. It is faster and skips `log2`/`exp2` completely [1, 2].
* Clamp inputs with `max(v, 0.0)` right after operations like `dot()` where floating point drift can dip below zero.
* Use `pow(abs(x), y) * sign(x)` whenever the sign matters.

## <span style="color:orange;">References</span>

[1] [Khronos Forums: "Pow(x, 2) different then x*x?"](https://community.khronos.org/t/pow-x-2-different-then-x-x/70839/3)

[2] [Register pressure in AMD CDNA2 GPUs](https://gpuopen.com/learn/amd-lab-notes/amd-lab-notes-register-pressure-readme/)

[3] [Advanced Shader Programming on GCN](https://gpuopen.com/download/GDC2017-Advanced-Shader-Programming-On-GCN.pdf)
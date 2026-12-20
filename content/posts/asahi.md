+++
title = "Asahi illusion on a fractal"
date = "2023-09-30"

[taxonomies]
tags = ["illusion", "asahi", "fractal", "vision", "shaders", "rust"]
+++

Stare at the center of the petals below. It looks brighter than the white background, even though the pixels are identical.

<div align="center">
<iframe width="640" height="360" frameborder="0" src="https://www.shadertoy.com/embed/DsfyRX?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

Bruno Laeng's work on the Asahi illusion showed that this is not just a subjective impression: your pupils actually constrict, as if you were looking into sunlight.

The response is not instant. There is a clear delay before the pupil contracts, and activity in primary visual cortex (V1) comes first, suggesting V1 helps drive the autonomic response through pathways that are still being mapped out ([paper](https://academic.oup.com/cercor/article/33/12/7952/7084649?login=false)).

## <span style="color:orange;">Two more variants</span>

<div align="center">
<iframe width="640" height="360" frameborder="0" src="https://www.shadertoy.com/embed/MX23Wz?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

<div align="center">
<iframe width="640" height="360" frameborder="0" src="https://www.shadertoy.com/embed/43SGDh?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

## <span style="color:orange;">Desktop downloads</span>

I also compiled interactive Rust builds with a GUI so you can tweak colors and parameters directly ([source code](https://github.com/altunenes/rusty_art)):

| Software Version | Operating System | Download Link                                                                                     |
|------------------|------------------|----------------------------------------------------------------------------------------------------|
| **Asahi**        | macOS            | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi-macos-latest.zip) |
|                  | Ubuntu           | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi-ubuntu-latest.zip)|
|                  | Windows          | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi-windows-latest.zip)|
| **Asahi2**       | macOS            | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi2-macos-latest.zip) |
|                  | Ubuntu           | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi2-ubuntu-latest.zip)|
|                  | Windows          | [Download](https://github.com/altunenes/rusty_art/releases/download/v1.0.4/asahi2-windows-latest.zip)|
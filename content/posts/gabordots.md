+++
title = "Illusory Movement of Dotted Lines, Gabor Version"
date = "2024-12-05"

[taxonomies]
tags = ["gabor", "shaders", "illusion", "vision"]
+++

I came across the "Dotted Line Motion Illusion" on [Michael Bach's site](https://michaelbach.de/ot/mot-dottedLines/index.html), but the standard checkerboard rectangle version barely worked for me. When I rebuilt it in ShaderToy, I noticed the rectangle scale and background color changed the strength of the illusion a lot.

## <span style="color:orange;">Plain version</span>

Hit play and follow the red dot. The checkered lines appear to drift (works best on a larger screen):

<div align="center">
<iframe width="640" height="450" frameborder="0" src="https://www.shadertoy.com/embed/XcKXRV?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

The standard explanation is that black/white contrast along the line is stronger than black/grey or white/grey contrast across it, biasing the vector sum of local motion signals. That made me wonder if swapping the rectangles for Gabor patches would make the effect stronger.

## <span style="color:orange;">Gabor version</span>

Track the red dot here instead. For me, this version works much better, even on a smaller screen:

<div align="center">
<iframe width="640" height="450" frameborder="0" src="https://www.shadertoy.com/embed/McKSRK?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

## <span style="color:orange;">Reverse effect</span>

Animating the phase offset produced a surprise: follow the red dot again, and the phase motion appears to stall at a certain point.

<div align="center">
<iframe width="640" height="450" frameborder="0" src="https://www.shadertoy.com/embed/4fyXz3?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

## <span style="color:orange;">Reference</span>

Ito, H., Anstis, S., & Cavanagh, P. (2009). Illusory Movement of Dotted Lines. *Perception*, 38(9), 1405-1409. [https://doi.org/10.1068/p6383](https://doi.org/10.1068/p6383)
+++
title = "Gabor Patches on a Face Texture"
date = "2023-10-16"

[taxonomies]
tags = ["gabor", "shaders", "face", "vision", "perception"]
+++

Watch the clip below and notice which Gabor orientation makes the face pop out more clearly: horizontal or vertical?

<div align="center">

<blockquote class="twitter-tweet" data-media-max-width="560"><p lang="en" dir="ltr">with different orientations of Gabors... Actually interesting, because this reminds me of research underscoring the important role of horizontal info in face perception, revealing its crucial impact on facial encoding/processing while vertical info often reduces these effects. 🙂 <a href="https://t.co/mUcCwJ4SBc">https://t.co/mUcCwJ4SBc</a> <a href="https://t.co/ghXyMWS7CO">pic.twitter.com/ghXyMWS7CO</a></p>&mdash; enes altun (@emportent) <a href="https://twitter.com/emportent/status/1713689728195690576?ref_src=twsrc%5Etfw">October 15, 2023</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

</div>

When the Gabor patches align horizontally, the face is much easier to read than when they run vertically.

This matches [Dakin and Watt (2009)](https://pubmed.ncbi.nlm.nih.gov/19757911/), who argued that human face recognition leans heavily on horizontal spatial structure. Eyes, eyebrows, nose shadow, and mouth stack into horizontal bands, which they compared to a "facial bar code." Disrupting those horizontal bands (or inverting the face) hurts recognition far more than losing vertical detail.

## <span style="color:orange;">Shader demo</span>

Note: this shader is heavy on the GPU, and small parameter changes can shift the output dramatically.

<div align="center">
<iframe width="420" height="360" frameborder="0" src="https://www.shadertoy.com/embed/Dd3fRB?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>
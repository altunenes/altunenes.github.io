+++
title = "Gaussian Splats with Simple Linear Iterative Clustering"
date = "2024-04-19"

[taxonomies]
tags = ["shaders", "image", "ml", "rust"]
+++

Some ShaderToy shaders recreate full photographs in pure GLSL with no external textures. I wanted a fast pipeline that turns any image into packed Gaussian splat data I can paste straight into a shader, without hand placing shapes.

The whole pipeline runs in about 15 seconds on a free CPU only Google Colab:

1. **Quantize colors with KMeans**, then cluster pixels by color and spatial proximity using [SLIC superpixels](https://www.epfl.ch/labs/ivrl/research/slic-superpixels/). Lower compactness gives longer, more brushlike splats.
2. **Fit orientation with PCA** on each segment's coordinates (`arctan2` on the first principal component) so every splat aligns with the shape it covers.
3. **Pack position, size, angle, and RGB** into three 32-bit `uint`s per splat and print a GLSL array.

Here is the result on a 512x512 Lena image (hit play for the animation):

<div align="center">
<iframe width="640" height="280" frameborder="0" src="https://www.shadertoy.com/embed/4cVGWt?gui=true&t=10&paused=true&muted=false" allowfullscreen></iframe>
</div>

If you want faster rendering with a GUI, I also wrote a [Rust renderer](https://github.com/altunenes/rusty_art/blob/master/src/gaussiansplat.rs) for the same packed format.

## <span style="color:orange;">Core Python pipeline</span>

```python
import numpy as np
from PIL import Image
from skimage.segmentation import slic
from sklearn.cluster import KMeans
from sklearn.decomposition import PCA

def clamp(value, max_value):
    return int(max(0, min(value, max_value)))

def pack_data(x, y, w, h, a, r, g, b):
    x, y = clamp(x, 511), clamp(y, 511)
    w, h, a = clamp(w, 255), clamp(h, 255), clamp(a, 255)
    r, g, b = clamp(r, 255), clamp(g, 255), clamp(b, 255)

    xy = (x << 23) | (y << 14)
    whag = (w << 24) | (h << 16) | (a << 8) | g
    rgb = (r << 16) | g | (b << 8)
    return (xy, whag, rgb)

img = np.array(Image.open("input.png").convert("RGB").resize((512, 512), Image.LANCZOS))

# Quantize colors, then cluster into superpixels
kmeans = KMeans(n_clusters=30).fit(img.reshape((-1, 3)))
quantized = kmeans.cluster_centers_[kmeans.labels_].reshape(img.shape)
segments = slic(quantized, n_segments=800, compactness=30, sigma=1)

data = []
for seg_id in np.unique(segments):
    mask = segments == seg_id
    coords = np.argwhere(mask)
    if len(coords) < 2:
        continue

    y, x = np.mean(coords, axis=0)
    h, w = np.ptp(coords[:, 0]), np.ptp(coords[:, 1])
    color = np.mean(img[mask], axis=0).astype(int)

    pca = PCA(n_components=2).fit(coords)
    angle = np.arctan2(pca.components_[0, 1], pca.components_[0, 0]) * (180 / np.pi)
    data.extend(pack_data(x, y, w, h, angle, *color))

print("const uint data[] = uint[](" + ",".join(f"0x{d:08x}u" for d in data) + ");")
```

Note: `pack_data` assumes a 512x512 input (9 bits for `x` and `y`). If you change the resolution, adjust the bit shifts to match your shader decoder.
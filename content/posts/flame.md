+++
title = "How to render fire as real geometry on the GPU"
date = "2026-07-28"

[taxonomies]
tags = ["rust", "bevy", "gamedev", "willcaster", "shaders"]
+++

Most game fire lives in pixels on a flat billboard quad. That's what ships on the braziers in [Willcaster](https://store.steampowered.com/app/4953880/Willcaster/), and it works fine.

This post is about a different approach I don't see often: growing the fire out of **real mesh**, on the GPU, at runtime. It looks different, happens to be cheaper to run, and the pipeline behind it is the real reason I built it.

<div align="center">

<video width="100%" controls loop playsinline aria-label="Side by side comparison of the same brazier in Willcaster. On the left, the shipped raymarch flame: soft, red, slightly transparent. On the right, the compute-generated mesh flame: brighter, sharper, made of extruded ribbons of geometry.">
  <source src="/videos/fire.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*Same brazier, both techniques. Left: the raymarch flame that ships in the game. Right: the same fire grown as real mesh on the GPU.*

</div>

## <span style="color:orange;">The normal way, and what it costs</span>

My brazier fire is a small raymarch. For every pixel the flame covers, the shader walks 8 steps up through an imaginary column of fire and samples noise at each step to decide how thick the flame is there.

Walk the camera closer so the fire fills more of the screen and it gets more expensive, even though nothing about the fire changed. You pay by the pixel, every frame. It's cheap enough for small braziers, so I never worried about it, until I built the grass pipeline and saw the contrast.

## <span style="color:orange;">Why I built this in the first place</span>

The grass in Willcaster grows on the GPU. A compute shader fills a buffer with one entry per blade, a vertex shader reads that buffer and builds the bent geometry for each one, and nothing touches the CPU after setup.

The bezier part isn't my idea. Back in the spring I wrote a small ShaderToy, [*Cubic Bezier Grass*](https://www.shadertoy.com/view/7fSSRc), messing with the math from Sucker Punch's [*Procedural Grass in Ghost of Tsushima*](https://www.youtube.com/watch?v=Ibe1JBF5i5Y) talk: each blade is a cubic bezier spine, you take the derivative for the tangent, and extrude a tapered width so it has volume and catches light. ShaderToy has no vertex stage, so I had to raymarch the geometry per pixel just to see it, which is wildly expensive and was only where I got the math right before moving it into Bevy.

Grass is just border decoration, though. Willcaster is a game about casting spells, and I don't want spells to be flat sprites stuck to the camera. I want real geometry sitting in the world: ice that catches a highlight, gold that looks like metal, fire that keeps its shape when you move around it. Because the result is ordinary mesh, it drops into the engine's normal PBR lighting, depth, and shadows for free. Grass was the cheapest thing to prove the pipeline on, fire is the second, and the spells are where it's headed.

In Bevy, a compute pass in the render graph fills a plain GPU buffer, and an ordinary material binds that same buffer as read only input for its vertex shader. No custom renderer, no custom draw calls, no extra crates. The whole trick is this one struct:

```rust
#[derive(Asset, TypePath, AsBindGroup, Clone)]
pub struct FlameMaterial {
    #[storage(0, read_only, visibility(vertex))]
    tongues: Handle<ShaderBuffer>,
}
```

That `visibility(vertex)` lets an ordinary material grow geometry from compute output without me writing any draw code at all.

## <span style="color:orange;">Flames as ribbons</span>

The compute pass does the same job as grass, except each entry is a "tongue" of flame instead of a blade:

```wgsl
struct Tongue {
    pos_height: vec4<f32>,  // where it sits on the base + how tall
    params: vec4<f32>,      // facing, curl, a flicker offset, a random seed
};

@compute @workgroup_size(64, 1, 1)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
    let i = id.x;
    if (i >= COUNT) { return; }

    // scatter the tongues in a disc, packed toward the middle
    let ang = hash1(i * 3u + 1u) * TAU;
    let rad = pow(hash1(i * 3u + 2u), 0.55) * DISC_RADIUS;
    let x = cos(ang) * rad;
    let z = sin(ang) * rad;

    // tallest in the centre, short around the rim -> a rounded flame shape
    let center_bias = 1.0 - rad / DISC_RADIUS;
    let height = 0.34 + center_bias * center_bias * 0.72 + hash1(i + 7u) * 0.22;

    tongues[i].pos_height = vec4<f32>(x, 0.0, z, height);
    tongues[i].params = vec4<f32>(facing, curl, phase, seed);
}
```

That's the entire "simulation". A few dozen tongues, placed once.

Then the vertex shader turns each tongue into a ribbon: a curve that starts at the base, rises, leans over, and lashes side to side at the tip:

```wgsl
// a curve up from the root that leans forward and whips at the top
let p0 = root;
let p1 = root + up * H * 0.33 + fwd * curl * ...;
let p2 = root + up * H * 0.66 + fwd * curl * ... + perp * sway;
let p3 = root + up * H        + fwd * curl * ... + perp * sway;
let center = bezier(p0, p1, p2, p3, t);

// widen it into a ribbon, wobble the edge with noise so it isn't a clean blade
out.local_pos = center + perp * (side * width);
```

The flicker, licking, and wobble are all just `time` fed into that curve. The tongues themselves never change after they're placed. The colour is a warm gradient, white hot at the base, cooling to orange and red as it climbs.

The shaders were the easy half. The hard half was the Rust holding them up: getting a buffer the GPU writes into to line up with a material the GPU reads from on Bevy's render graph, without the two disagreeing about when things exist. That took a few rewrites and one bug that only turned up on some frames, and I'll spare you the exact shape of it here. If you're building something similar and hit the same wall, come find me, I'm happy to compare notes.

Turn on wireframe and you can see the flame on the right in the clip up top is genuinely made of triangles.

## <span style="color:orange;">Back to the cost</span>

The compute pass that places the tongues runs for a handful of frames when the room loads, then switches itself off, because the tongues never move after that. From then on the fire is just a few dozen ribbons drawn like any other model, plus a cheap pixel shader. It doesn't care how close the camera gets.

So the raymarch, the "simpler looking" one, pays every frame per pixel. The mesh fire pays once and coasts.

What the mesh version loses is softness. Real geometry has hard edges, and no amount of noise fully hides that it's made of triangles, so it reads a bit more stylised. Willcaster isn't a stylised game, so the soft raymarch stays on the braziers. The mesh flame stays in the project as a toggle, and the same pipeline drives spells like a wall of fire where hard directional geometry is what you actually want.

<div align="center">

<video width="100%" controls loop playsinline aria-label="Flame wall in Willcaster made with the same compute gen mesh tech.">
  <source src="/videos/des.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*Flame wall in Willcaster made with the same compute mesh pipeline. THIS IS FINE.*

</div>

## <span style="color:orange;">Why bother</span>

The game didn't need any of this. The first flame was fine. Pointing the grass pipeline at fire just cost an afternoon and taught me more about where GPU time actually goes than reading about it would have.

**[Willcaster is on Steam](https://store.steampowered.com/app/4953880/Willcaster/)** if you want to see where all of this ends up. Wishlists genuinely help a small game like this a lot.
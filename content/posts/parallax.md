+++
title = "A hole that isn't there: faking infinite depth on a flat quad"
date = "2026-08-18"

[taxonomies]
tags = ["perception", "willcaster", "shaders", "graphics"]
+++

[celestialmaze](https://x.com/cmzw_/status/2082071045113299155) posted a Unity clip of a checkered plane with a sphere sunk into it. When the camera swung around to the side, the sphere vanished because the whole thing was just a flat quad. I rebuilt it in ShaderToy to see how little code it takes, then turned the sphere into an infinite tunnel.

The finished shader is [here](https://www.shadertoy.com/view/Ncy3W1). There is also a video walkthrough below, though I am not great at video editing or voiceovers so the written version is easier to scan.

<div align="center">

<iframe width="560" height="315" src="https://www.youtube.com/embed/RuKsBPs2FNM?si=yM8P_pof-YM3AfWR" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

</div>

The technique is interior mapping, normally used to fake rooms behind building windows on a single quad. Here it is pointed at a hole instead.

## <span style="color:orange;">The quad is a box</span>

The whole scene starts as one squashed box intersection:

```glsl
#define W vec3(1.3,1.3,.02)
```

Set Z from `.02` to `1.` and it turns back into a normal cube, making it clear nothing special is happening to the geometry.

The slab test packs into three lines, where `s` is the near hit and `h` is the far hit:

```glsl
    i=abs(1./d)*W, j=-o/d, q=j-i;
    s=max(max(q.x,q.y),q.z);
    h=min(min((j+i).x,(j+i).y),(j+i).z);
```

The face normal comes out of the same values without branching (whichever axis won `max` is the face we hit):

```glsl
    n=-sign(d)*step(q.yzx,q)*step(q.zxy,q);
```

## <span style="color:orange;">Punching the hole</span>

On the front face, mask out a circle using `dot(p.xy, p.xy)` instead of `length` to skip a square root:

```glsl
        if(n.z>.5&&dot(p.xy,p.xy)<r*r)
            c=vec3(0);
```

Right now that is just a black sticker on a quad. Everything else goes inside that `if`.

<div align="center">

| ![A checkered quad floating above a dark grid, with a solid black ellipse punched out of its middle.](/images/parallax_1.png)|
|:-:|
| *With nothing inside the `if`, it is just a flat black circle moving with the quad.*|

</div>

## <span style="color:orange;">Handing the ray off</span>

Instead of painting the circle black, use the hit point `p` as a new ray origin with the same ray direction `d`, and intersect it against an infinite cylinder in XY (since Z runs straight down the bore):

```glsl
            s=dot(d.xy,d.xy);
            h=dot(p.xy,d.xy);
            s=(-h+sqrt(abs(h*h+s*(r*r-dot(p.xy,p.xy)))))/max(s,1e-6);
            q=p+d*s;
            z=-s*d.z;
```

Because the ray starts inside the cylinder, one root of the quadratic is ahead and one is behind. Flipping `+sqrt` to `-sqrt` turns the tunnel inside out, which is a nice sanity check.

`z` is the depth down the tunnel. The `max(s, 1e-6)` guard stops a division by zero when a ray points straight down the center axis (`d.xy` near zero), avoiding a NaN pixel right at the vanishing point.

Mapping checkers by angle and depth gives working parallax:

```glsl
            c=mix(vec3(.06,.065,.08),vec3(.85,.88,.94),
                  ck(vec2(atan(q.y,q.x)/3.1416*8.,z*3.)));
```

## <span style="color:orange;">Aliasing and depth fade</span>

That raw version has two visual problems. First, procedural checkers have no mipmaps, so the center shimmers once cells get smaller than a pixel. Fading to flat grey past depth 5 removes the noise:

```glsl
                  mix(ck(vec2(atan(q.y,q.x)/3.1416*8.,z*3.)),.5,
                      smoothstep(1.,5.,z))
```

Second, uniform brightness makes the tunnel look flat. Dividing by `exp(z * .25)` adds depth falloff:

```glsl
             /exp(z*.25);
```

This is roughly the reciprocal of `col = col * r` in [IQ's classic tunnel](https://iquilezles.org/articles/tunnel).

<div align="center">

| ![The checkered quad seen at an angle, the disc filled with a checkered surface curving away from the viewer.](/images/parallax_2.png) | ![The same quad seen head-on, the disc now concentric checkered rings converging to a fine point at the centre.](/images/parallax_3.png) |
|:-:|:-:|
| *Off-axis, looking at the near wall of the bore.* | *Head-on, looking straight down it. Same code and quad, only the camera moved.* |

</div>

## <span style="color:orange;">Lighting from the opening</span>

A directional light splits a cylinder harshly down the middle. Placing a point light slightly off center at the mouth of the hole with a wrap term (`+.55`) keeps the shading soft and avoids pure black shadows:

```glsl
            n=-normalize(vec3(q.xy,0));
            i=vec3(.3,.45,.8)-q;
            h=length(i), i/=h;
```

```glsl
             *(.05+1.9*(X(n,i)+.55)/1.55/(1.+h*h*1.4))
```

## <span style="color:orange;">Using it in Willcaster</span>

On a normal 3D mesh, you transform the view ray into the surface's local frame and run the exact same intersection. Cost is one quadratic per pixel regardless of how deep the volume looks. Swapping the cylinder for a box and adding `refract()` before the intersection turns it into a [water tank](https://www.shadertoy.com/view/NfVSRy), with caustics derived from the refraction Jacobian.

<div align="center">

<video width="100%" controls loop playsinline aria-label="water pool: interior mapping">
  <source src="/videos/blue.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

</div>

I used this for the swamp pools in [Willcaster](https://store.steampowered.com/app/4953880/Willcaster/). The brick pit around each pool is real geometry (0.85 units deep), while the water surface is a single thin box per tile:

```rust
pit_water_mesh: meshes.add(Cuboid::new(1.0, 0.005, 1.0)),
```

Everything below the surface (the silt bed, stones, and submerged walls) comes from the slab test.

<div align="center">

| ![The pool from a low angle](/images/top.png)|
|:-:|
| *Only the brick above the waterline is modelled. The submerged walls and bed are the slab test.*|

</div>

Refracting the ray by the wave normal makes the bed shift as ripples pass over it. Because Willcaster uses a near top down camera, real refraction barely displaces anything, so I exaggerate the horizontal ray components before running the slab test:

```wgsl
const PARALLAX_GAIN: f32 = 4.0;
rd = normalize(vec3<f32>(rd.x * PARALLAX_GAIN, rd.y, rd.z * PARALLAX_GAIN));
```

The unexpected problem was non rectangular pools. Some swamp pools are L shaped, and every water tile runs its own slab test.

* **One bounding box for the whole pool:** misses the inner wall of the L, since that wall sits inside the bounding rectangle.
* **One box per tile:** fails because the shallow refracted ray hits walls wider than a single tile, turning edge tiles solid.
* **Per tile wall distances:** I tried walking the grid from each tile to store its four distances to stone along X and Z. That placed the banks accurately, but neighboring tiles intersected different boxes, creating visible depth and wall seams right across open water.

In the end I went back to one bounding box per pool for the raymarch, because the raised stone bank hides most of the missing inner corner and avoids open water seams. The four grid distances stayed useful anyway: they drive the shore gradient, shallow lip, and waterline foam.

<div align="center">

| ![Looking down into the pool](/images/direct.png)|
|:-:|
| *Straight down into the pool. Caustics, waves, and silt sit on top of the slab test depth.*|

</div>

Drop the camera down to the waterline and you can see how flat the actual mesh is:

<div align="center">

| ![The water plane seen almost edge on](/images/thin.png)|
|:-:|
| *Almost edge on. That thin plate is the entire water mesh.*|

</div>

The main limitations are standard for interior mapping: it only works on the mapped face, the depth is fake unless you write depth manually for occlusion, and the illusion collapses if the camera drops edge on. In Willcaster the camera stays locked overhead, so that edge case never shows up during play.

<div align="center">

<video width="100%" controls loop playsinline aria-label="Water surface in a grid game, rendered with the same interior mapping trick and viewed from a fixed overhead camera.">
  <source src="/videos/water.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>

*The pool from different angles.*

</div>

---

Source is on [ShaderToy](https://www.shadertoy.com/view/Ncy3W1). Original inspiration from a clip by [@cmzw_](https://x.com/cmzw_/status/2082071045113299155).
# FxDraw, FxColor, FxRenderTypes

----

Glowing geometry drawn without textures: rings, runes, spokes, rays, beams, spheres and rim-lit domes. Client only.

---

### FxColor

`int argb(int rgb, float alpha)` packs a colour with an alpha.

`int mix(int from, int to, float t)` blends two ARGB colours.

`float alpha(int argb)` reads the alpha back.

---

### FxDraw

All methods take a `VertexConsumer` and a `Matrix4f`; positions are local to that matrix.

`quad(consumer, matrix, a, b, c, d, colorA, colorB, colorC, colorD)`

`ring(consumer, matrix, center, axisU, axisV, innerRadius, outerRadius, segments, innerColor, outerColor, rotation)` and `flatRing(...)` on the ground plane

`runes(consumer, matrix, center, radius, count, size, color, rotation)`

`spokes(consumer, matrix, center, axisU, axisV, count, innerRadius, outerRadius, width, innerColor, outerColor, rotation)`

`rays(consumer, matrix, center, count, length, width, coreColor, seed, spin)`

`beam(consumer, matrix, from, to, radius, startColor, endColor)`

`sphere(consumer, matrix, center, radius, latitudeBands, longitudeBands, color, shimmer, upperHalfOnly)`

`rimDome(consumer, matrix, center, radius, bands, segments, eye, color, shimmer)`
* _note: the dome fades where it faces the camera and glows at its edge; pass the camera position local to the matrix as `eye`_

**Note: FxDraw is made for additive blending; quads are drawn double-sided**

---

### FxRenderTypes

`RenderType fxGlow()` is additive glow on the vanilla lightning shader, so shader packs treat it like lightning.

`RenderType fxTranslucent()` is normal transparency, for dark or saturated effects that additive blending would wash out.

`RenderType outline(ResourceLocation texture)` is the inverted-hull outline type used by OutlineLayer.

* _note: fxGlow and fxTranslucent switch to a depth-writing variant in Fabulous graphics, so effects stay visible in front of terrain_

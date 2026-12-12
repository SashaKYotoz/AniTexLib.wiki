# GlowingPartsLayer, OutlineLayer, TexturedBeam

----

Render layers and a textured beam for entity renderers. Client only.

---

### `GlowingPartsLayer(RenderLayerParent<T, M> parent, ResourceLocation texture, @Nullable AlphaFunction<T> alphaFunction)`

Draws the model again with an emissive texture, full-bright.

* _note: `AlphaFunction` is `(entity, partialTick, ageInTicks) -> alpha`; pass null or use the two-argument constructor for full alpha_

```java
this.addLayer(new GlowingPartsLayer<>(this, GLOW_TEXTURE, (entity, partialTick, age) -> 0.5F + 0.5F * Mth.sin(age * 0.1F)));
```

---

### `OutlineLayer(RenderLayerParent<T, M> parent, Predicate<T> shouldRender, ToIntFunction<T> color)`

Draws a flat-colour outline around the model (inverted hull). A longer constructor sets thickness (default 0.045) and the model pivot height (default 1.501, right for LivingEntityRenderer models).

`OutlineLayer.owned(parent, color)` outlines entities that have an owner (`TraceableEntity`).

---

### `TexturedBeam.render(PoseStack poseStack, MultiBufferSource buffer, RenderType type, Vec3 localStart, Vec3 worldStart, Vec3 worldEnd, float gameTime, int tickCount, int argb, float scale, BeamStyle style)`

Scrolling textured beam from `worldStart` to `worldEnd`, drawn from `localStart` in the current pose.

`BeamStyle.GUARDIAN` is two spinning planes and a flickering cap. `BeamStyle.TONGUE` is two fixed planes and no cap. `withRadii`, `withScroll`, `withSpinRate` adjust them.

`TexturedBeam.position(entity, yOffset, partialTick)` and `TexturedBeam.lookTarget(entity, sideOffset, range)` give the usual start and end points.

* _note: `scale` scales the whole beam, length included_
* _note: alpha comes from `argb`; 200 is the usual value_

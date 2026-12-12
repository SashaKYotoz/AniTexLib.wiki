# EntityFxRegistry, FxContext, FxEffects

----

Draws effects around entities every frame, without a mixin or a custom renderer. Client only.

---

### `void EntityFxRegistry.register(EntityType<T> type, EntityFxRenderer<? super T> renderer)`

### `void EntityFxRegistry.register(Class<T> type, EntityFxRenderer<? super T> renderer)`

Registers a renderer for every entity of that type or class. Overloads with `double maxDistance` change the default 160-block distance.

* _note: register from your client initialiser (Fabric `ClientModInitializer`, Forge `FMLClientSetupEvent`)_
* _note: entities are tracked when they load on the client and forgotten when they unload, on dimension change and on disconnect; invisible entities are skipped_

```java
EntityFxRegistry.register(MyBoss.class, (context, boss) -> {
    if (boss.isCharging()) {
        FxEffects.chargeOrb(context.consumer(), context.pose(), new Vec3(0, boss.getBbHeight() + 1, 0), boss.charge(context.partialTick()), context.time(), boss.getId(), ORB);
    }
});
```

---

### FxContext

Passed to every renderer, already translated to the entity's interpolated position.

`consumer()` writes fx_glow, `translucentConsumer()` writes fx_translucent, `pose()`, `camera()`, `base()`, `partialTick()`, `time()` (tick count plus partial tick)

`eye()` is the camera position local to the entity; `local(Vec3)` and `local(Entity)` turn world positions into local ones; `bodyForward(LivingEntity)` and `FxContext.left(Vec3)` give facing directions

* _note: do not change `pose()`; several renderers on one entity share it_

---

### FxEffects

Composite effects. Each takes a style record; build styles once as `static final` constants.

| Method | Style factory | Inputs |
|---|---|---|
| `shockwave` | `ShockwaveStyle.of(maxRadius, color)`, `ShockwaveStyle.expandingRing(distance, color)` | age in ticks |
| `deathRays` | `DeathRaysStyle.of(color, scale)` | progress 0-1, seed, time |
| `summoningCircle` | `SummoningCircleStyle.of(primary, secondary, highlight)` | alpha, time |
| `pillarFlash` | `PillarStyle.of(color, fadeColor)` | progress 0-1 |
| `chargeOrb` | `ChargeOrbStyle.orb(...)`, `.withBands(...)`, `.withRays(...)` | charge 0-1, time, seed |
| `layeredBeam` | `LayeredBeamStyle.of(corona, shade)` | origin, end, optional second end, time, seed |
| `ringTrain` | `RingTrainStyle.of(color, shade)` | elapsed ticks; `ringTrainRadius(...)` for gameplay checks |
| `landingTelegraph` | `TelegraphStyle.of(color, shade, radius)` | progress 0-1, time |
| `areaTelegraph` | `TelegraphStyle.of(color, shade, radius)` | charge 0-1, time |
| `shieldDome` | `new ShieldStyle(color, shade)` | radius, appear 0-1, time, eye |
| `tether` | `new TetherStyle(primary, secondary, highlight)` | from, to, time, phase |

* _note: `MathUtils.fadeInOut(ticks, duration, fadeIn, fadeOut)`, `MathUtils.pulse(...)` and `MathUtils.easeOutQuad(...)` help with the inputs_
* _note: the default styles reproduce Unseen World's bosses exactly_

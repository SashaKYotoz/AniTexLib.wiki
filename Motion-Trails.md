# EntityTrails, SwingArc, TrailStyle

----

Transparent coloured trails that show a weapon's motion, whether or not an animation mod is installed. Client only.

---

### `void EntityTrails.play(Entity entity, SwingArc arc, TrailStyle style)`

### `void EntityTrails.play(Entity entity, SwingArc arc, TrailStyle style, boolean mirrored, int delayTicks)`

Plays a swing arc around the entity. The arc keeps the direction the entity faced when it started and follows the entity as it moves. `mirrored` flips it for left-handed swings.

```java
if (player.level().isClientSide()) {
    EntityTrails.play(player, SwingArcs.SPIN_CCW, TrailStyle.tint(0xC8102E));
}
```

* _note: call from client code only; the class is client-side_
* _note: at most 8 arcs per entity, the oldest is dropped_

---

### SwingArc

`SwingArc(pivotRight, pivotUp, pivotForward, innerRadius, outerRadius, startAngle, sweep, tailAngle, pitch, roll, durationTicks, fadeTicks, easing, segmentsPerTurn)`

* _note: angles are degrees; 0 is the look direction and positive angles turn toward the entity's left, which is counterclockwise seen from above_
* _note: `sweep` above 360 spins several times; `sweep` 0 draws a thrust whose reach grows_
* _note: `roll` 90 makes a vertical swing; `withPivot`, `withRadii`, `withSweep`, `withTilt`, `withTiming` return changed copies_

`SwingArcs` presets: `HORIZONTAL`, `BACKHAND`, `CIRCULAR`, `SPIN_CCW`, `SPIN_CW`, `OVERHEAD`, `SOMERSAULT`, `THRUST`, `CYCLONE`

---

### TrailStyle

`TrailStyle.tint(int color)` is normal transparency (readable against the sky); `TrailStyle.glow(int color)` is additive.

`withColors(head, tail)`, `withAlpha(alpha)`, `withEdge(color, width, alpha)`, `withFirstPersonAlpha(alpha)`

* _note: your own trail is drawn at 0.6 alpha in first person by default, so it does not cover the view_

---

### `RibbonTrail EntityTrails.ribbon(Entity entity, ResourceLocation key, int samples, float lifetimeTicks, TrailStyle style)`

A trail that follows positions you feed it with `sample(base, tip, time)`, for projectiles and dashes.

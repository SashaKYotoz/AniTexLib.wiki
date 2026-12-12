# Developer commands

----

Client commands that exist only in a development environment (`Services.PLATFORM.isDevelopmentEnvironment()`), for previewing effects. They are never registered in a release jar.

---

### `/anitexlib fx <effect> [radius] [color]`

Plays an FxEffects composite once on the block you are looking at, with Unseen World's numbers and colours as defaults. `color` is hex RGB such as `9B4DFF`.

Effects: `shockwave`, `expanding_ring`, `death_rays`, `summoning_circle`, `pillar_flash`, `sudden_orb`, `sunburst_orb`, `hammer_orb`, `thrown_orb`, `layered_beam`, `split_beam`, `ring_train`, `landing_telegraph`, `area_telegraph`, `shield_dome`, `tether`

`/anitexlib fx stats` prints tracked entities and the glow / translucent vertices drawn last frame and at peak. `/anitexlib fx clear` removes playing effects and trails.

### `/anitexlib trail <preset> [color] [tint|glow]`

Plays a swing arc on your own player. Press F5 to watch it from outside.

### `/anitexlib particles <demo> [color]`

Spawns a particle shape or one of the new particles: `ring`, `vertical_ring`, `line`, `converge`, `burst`, `helix`, `column`, `dome`, `motes`, `ground_flash`, `vibration_like`, `vibration_rainbow`, `burst_like`, `burst_ring`

---

Also in development only: armor stands show a glowing ring and beam, zombies named `glow` or `outline` show the two render layers, and sneaking fades in a test screen overlay.

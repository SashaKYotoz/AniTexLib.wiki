# ScreenOverlays

----

Full-screen textures whose alpha follows game state. Client only.

---

### `void ScreenOverlays.register(ResourceLocation texture, OverlayAlpha alpha)`

`OverlayAlpha` is `(minecraft, partialTick) -> alpha`. Nothing is drawn while it returns 0 or less.

```java
ScreenOverlays.register(FROST_TEXTURE, (minecraft, partialTick) -> minecraft.player.getTicksFrozen() / 140.0F);
```

* _note: overlays are drawn above the whole HUD on both Forge and Fabric, stretched to the screen, and hidden with F1_

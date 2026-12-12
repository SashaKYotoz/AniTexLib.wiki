# AniTexLibRegs.Particles

----

AniTexLib adds 8 brand new ParticleType:
1. SPARK_LIKE_PARTICLE
2. WISP_LIKE_PARTICLE
3. WAVE_LIKE_PARTICLE
4. CIRCLE_LIKE_PARTICLE
5. CUBE_LIKE_PARTICLE
6. GROUND_FLASH_PARTICLE _(1.1.0)_
7. VIBRATION_LIKE_PARTICLE _(1.1.0)_
8. BURST_LIKE_PARTICLE _(1.1.0)_

Spark, wisp and cube particle types use ColorableParticleOption

Circle and wave particle types accordingly use CircleParticleOption and WaveParticleOption

Ground flash, vibration-like and burst-like particle types use GroundFlashParticleOption, VibrationLikeParticleOption and BurstLikeParticleOption

These particle options on its hand require following parameters to be pass for /particle command or in-code declaration:

`ColorableParticleOption(String type, float redColor, float greenColor, float blueColor)` 
* _note: type parameter accepts only sparkle, cube and default fallback to wisp_

`CircleParticleOption(float criticalAngle, float scale, float redColor, float greenColor, float blueColor)`
* _note: criticalAngle parameter is the value of angle that particle will be turned to_

`WaveParticleOption(float roll, float scale, float redColor, float greenColor, float blueColor)`
* _note: roll parameter is the value of angle that particle will be faced to_

`GroundFlashParticleOption(float red, float green, float blue, float size, int lifetime)`
* _note: a flat ring lying on the ground that expands over its lifetime; `GroundFlashParticleOption.of(int rgb)` uses size 1.25 and 20 ticks_
* _command (1.20.1): `/particle anitexlib:ground_flash 1 0.2 0.2 1.25 20 ~ ~0.1 ~`_
* _command (1.21.1): `/particle anitexlib:ground_flash{red:1.0,green:0.2,blue:0.2,size:1.25,lifetime:20} ~ ~0.1 ~`_

`VibrationLikeParticleOption(PositionSource destination, int arrivalInTicks, float red, float green, float blue, float size, boolean hueCycle)`
* _note: travels to the destination like a sculk vibration and shrinks as it arrives; hueCycle cycles through all colours every 100 ticks_
* _helpers: `VibrationLikeParticleOption.of(destination, ticks, rgb, size)`, `VibrationLikeParticleOption.rainbow(destination, ticks, size)`, sizes `LIGHT_SIZE` (0.75) and `WIND_SIZE` (0.55)_
* _command (1.20.1): `/particle anitexlib:vibration_like <x> <y> <z> <ticks> <red> <green> <blue> <size> <hueCycle> <from x> <from y> <from z>`; the command destination is a block position_
* _command (1.21.1): `/particle anitexlib:vibration_like{destination:{type:"minecraft:block",pos:[0,70,0]},arrival_in_ticks:20,red:0.6,green:0.8,blue:1.0,size:0.75,hue_cycle:false} ~ ~1 ~`_

`BurstLikeParticleOption(float red, float green, float blue, float size, int lifetime)`
* _note: a full-bright starburst facing the camera that flares and shrinks away over its lifetime; slows down when given a velocity, so it works with ParticleShapes.ring and burst; `BurstLikeParticleOption.of(int rgb)` uses size 0.5 and 10 ticks_
* _command (1.20.1): `/particle anitexlib:burst_like 1 0.8 0.3 1 10 ~ ~1 ~`_
* _command (1.21.1): `/particle anitexlib:burst_like{red:1.0,green:0.8,blue:0.3,size:1.0,lifetime:10} ~ ~1 ~`_

**Note: ground flash, vibration-like and burst-like textures are greyscale, so the colour parameters tint them at full strength**

---

### JsonModelParticle

The basic Particle class to render model provided in json file

The inheritor of this class can modify position, rotation and scale by overriding setupTransformations() and provide texture to render by overriding getTexture()

**Note: any created model that you suppose to be rendered on particle lifetime needs to declare ModelResourceLocation by registering additional model(see ParticleModelRegistry.getAllModelLocations() implementations)**

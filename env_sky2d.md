Current page: [Entity guides](https://github.com/Admer456/halflife-ADM/wiki/Entity-guides) -> env_sky2d  
A simple sky entity. At its core, it renders a skybox and can be used to dynamically switch the current sky in-game.  

![](https://i.imgur.com/i6McSKs.jpg)

## Properties
- Name (targetname): The name used to target this entity
- Sky name (skyName): The name of the sky. Must contain the sky name relative to `gfx/env/`, such as `dusk` or `desert`. It will automatically choose `.tga`, does not support `.bmp`
- Rotation speed (rotationSpeed): Rotation speed in degrees/second.
- Wobble frequency (wobbleFrequency): How many times it'll wobble per second.
- Wobble scale (wobbleScale): How far it can wobble, in absolute GoldSRC units. For example, if it's 512 units, then one skybox vertex may potentially move 512 units in a certain direction from its original position.
- Sky distance (skyDistance): The distance from from either the world origin (0,0,0) or the player's view. This must be smaller than the map's render distance else the skybox won't be visible.  

### Flags:
- Follow player view - attaches the sky to the player's view, instead of being relative to the world origin
- Squeeze - top and bottom parts of the skybox will squeeze in an alternating fashion, i.e. when the top is 2x in scale, the bottom is 0.5x in scale and vice-versa
- Rotate - the sky will rotate on the Z axis
- Wobble - the sky's corners will wiggle in different directions

### Bugs
- When a map restart happens, the sky renderer will use whatever texture you're looking at instead of the sky texture. Will be fixed soon.
- Only supports 128x128 sky textures right now, whereas the standard is 256x256. This is due to a design complication in Triangle API, where textures larger than 128x128 get split into multiple frames. Eventually, this will be fixed when FreeImage and OpenGL are utilised.
# The showcase scene

`EnvironmentBundle2D/Demo/Scenes/EnvironmentShowcase.unity`: a cottage by a pond, with every pack at work.
You can also [try it in your browser](demo/).

![Storm: the wind bends the grass and the bushes](Images/storm-wind.png)

## What to try

- **Walk.** The character walks on its own; **A/D** or the arrow keys move it. It bends the grass as it goes
  (Foliage Pusher 2D) and is reflected in the pond when it crosses the bridge (Mirror Reflection).
- **Change the weather** in the Sky & Weather 2D panel. **Storm**: the wind bends every plant and the rain
  ripples the pond. **Clear**: a light breeze. **Snow** falls without rippling the water.
- **Change the time of day.** At dusk the lamp and the windows light up, and the pond darkens with the sky.
- **Watch the background** as the camera follows the character: the mountains, hills and tree line are Depth
  Layers, with haze and blur that grow with their depth, and parallax.

![Rain ripples the pond](Images/rain-pond.png)

## What is in it

| Object | Pack | What it does |
|---|---|---|
| Sky & Weather, Clouds, Rain | Sky & Weather 2D | The sky, the day and night cycle, the weather |
| Pond | Fluid Shaders 2D | A water body on the **Fluids** sorting layer, with Mirror Reflection |
| Grass, bushes, reeds, vine, Foliage Wind | Foliage Shaders 2D | The plants and the wind that moves them |
| Far Mountains, Hills, Tree Line, Depth Camera 2D | Depth & Atmosphere 2D | The layered background, with the **Forest** look |
| Environment Links | the bundle | [Weather Wind To Foliage and Rain On Fluids](links.md) |

![Night: the lights come on at dusk](Images/night.png)

## The other demo scenes

Every pack keeps its own demo scenes in its `Demo/Scenes` folder: water and lava pools, grass styles, sky
styles, painted and pixel art depth. They are described in [each pack's documentation](packs.md).

![Every pack's own demo scenes](Images/every-pack.png)

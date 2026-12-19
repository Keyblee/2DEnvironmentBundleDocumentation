# Getting started

Three steps: import, one setup command, press Play. Your project needs URP with the 2D Renderer.

## 1. Import the bundle

Import the package from the Package Manager (**My Assets**). Everything goes into `Assets/SebastianEscobar`:

| Folder | What it is |
|---|---|
| `FluidShaders2D` | Fluid Shaders 2D, complete |
| `FoliageShaders2D` | Foliage Shaders 2D, complete |
| `SkyWeather2D` | Sky & Weather 2D, complete |
| `DepthAtmosphere2D` | Depth & Atmosphere 2D, complete |
| `EnvironmentBundle2D` | What the bundle adds: the links, the showcase scene and its documentation |

If you already own one of the packs, its folder is updated in place.

## 2. Turn on refraction support (once per project)

Choose **Tools > 2D Environment Bundle > Enable Refraction Support (Fluids)**. It is the same command as
**Tools > Fluid Shaders 2D > Enable Refraction Support**: it turns on the 2D Renderer's Camera Sorting Layer
Texture and creates a **Fluids** sorting layer drawn last, so water can refract and reflect what is behind it.

Without it the fluids still draw, waves and splashes included, but without refraction or Mirror Reflection.

## 3. Open the showcase and press Play

Open `EnvironmentBundle2D/Demo/Scenes/EnvironmentShowcase.unity` and press Play. The character walks on its
own; **A/D** or the arrow keys move it. Use the **Sky & Weather 2D** panel to change the time of day and the
weather. Try **Storm**. More in [The showcase scene](showcase.md).

## Next

- Build the same thing in your own scene: [How the packs work together](working-together.md).
- Each pack's own guide: [Pack documentation](packs.md).

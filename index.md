# 2D Environment Bundle

Four packs for side-view 2D scenes in Unity (URP 2D Renderer), in one download, plus the pieces that make
them work as one world.

![The showcase scene: a cottage by a pond with all four packs at work](Images/hero.png)

## What you get

| Pack | What it does | Its documentation |
|---|---|---|
| **Fluid Shaders 2D** | Water, lava, acid and poison bodies with waves, foam, splashes, buoyancy and Mirror Reflection | [Docs](https://keyblee.github.io/2DFluidsShaderDocumentation/) · [Web demo](https://keyblee.github.io/2DFluidsShaderDocumentation/demo/) |
| **Foliage Shaders 2D** | Grass, bushes and vines that sway in the wind and bend around characters | [Docs](https://keyblee.github.io/2DFoliageShaderDocumentation/) · [Web demo](https://keyblee.github.io/2DFoliageShaderDocumentation/demo/) |
| **Sky & Weather 2D** | A sky with sun, moon, stars and clouds, a day and night cycle that drives your 2D lights, rain, snow, storms and fog | In the package: the inspector tooltips and the demo scenes' panel ([more](packs.md#sky--weather-2d)) |
| **Depth & Atmosphere 2D** | Depth of field, haze, low mist and parallax for layered 2D scenes | [Docs](https://keyblee.github.io/2DDepthAtmosphereDocumentation/) · [Web demo](https://keyblee.github.io/2DDepthAtmosphereDocumentation/demo/) |

Each pack works on its own, exactly as when sold separately, with its own menus, demo scenes and
documentation. This site covers what the bundle adds and how the packs fit together:

- **Two links.** The weather's wind drives the foliage wind (a storm bends every plant, a calm day leaves a
  breeze), and the rain ripples every fluid in view. See [The links](links.md).
- **A showcase scene** with all four packs at work: a cottage by a pond. See [The showcase scene](showcase.md),
  or [try it in your browser](demo/).
- **How to combine them** in your own scene: draw order, 2D lights, depth layers. See
  [How the packs work together](working-together.md).

## Already own one of the packs?

The bundle uses the same files as the single packs. Importing it into a project that already has one of them
updates that pack in place; nothing is duplicated.

## Pages

- [Getting started](getting-started.md): import, one setup command, the showcase.
- [The showcase scene](showcase.md): what it shows and how to try every pack in it.
- [How the packs work together](working-together.md): one scene with all four, step by step.
- [The links](links.md): Weather Wind To Foliage and Rain On Fluids, field by field.
- [Pack documentation](packs.md): where each pack's own documentation and demos are.
- [Scripting API](scripting-api.md): the bundle's public types.
- [Troubleshooting](troubleshooting.md): black water, still grass, no ripples and more.
- [Changelog](changelog.md)

## Requirements

Unity 6 (6000.0) or newer with URP 17 and the 2D Renderer.

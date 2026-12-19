# Troubleshooting

Problems that come from putting the packs together. For one pack on its own, see its own troubleshooting page
([Pack documentation](packs.md)).

## The water is black

Your 2D lights do not light the **Fluids** sorting layer. Lights made before that layer existed do not include
it. Open each Light 2D, the Global Light included, and add **Fluids** to its **Target Sorting Layers** (or pick
**All**). See [2D lights](working-together.md#2d-lights).

## The water draws behind the ground, or refracts nothing

The fluid body is not on the **Fluids** sorting layer, or refraction support is off. Run **Tools > 2D Environment
Bundle > Enable Refraction Support (Fluids)** and set the body's **Sorting Layer** to **Fluids**.

## The grass does not follow the weather

- There must be one **Foliage Wind** and one **Sky & Weather 2D** in the scene, and a **Weather Wind To
  Foliage** that is turned on.
- With the link on, changing the Foliage Wind by hand does nothing: the link sets it every frame. Change the
  weather, or the link's fields.

## The rain does not ripple the water

- Rain On Fluids only drops on bodies in the camera's view. Check its **Camera** field (empty means the main
  camera).
- Snow never ripples, and neither does a weather with no rain.
- The ripples are small by design. Raise **Drop Strength** or **Drop Radius**; above the body's Splash
  Threshold every drop also splashes.

## Everything renders unlit after removing a sorting layer

Unity's 2D Renderer keeps the old layer list until the editor restarts. Save and restart Unity.

## The background is sharp in the Scene view

That is intended: Depth & Atmosphere 2D only changes what its camera shows. Look at the Game view, or press
Play.

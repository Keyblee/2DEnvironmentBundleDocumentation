# How the packs work together

The four packs never depend on each other: each one works alone, and none of them changes another. This page
puts all four in one scene of your own, in the order that avoids surprises, and explains the few places where
they meet: draw order, 2D lights, depth and wind.

## One scene, step by step

1. **Refraction support.** Once per project: **Tools > 2D Environment Bundle > Enable Refraction Support
   (Fluids)**. It creates the **Fluids** sorting layer, drawn last.
2. **Sky and weather.** **GameObject > 2D Object > Sky & Weather > Sky & Weather** adds the sky, the day and
   night cycle and the weather. The cycle drives the Global Light 2D you assign to it in its inspector.
3. **Depth.** Select your main camera and choose **GameObject > 2D Object > Depth & Atmosphere > Camera**, then
   press **Detect Layers** in its inspector to give your background and foreground art a depth.
4. **Fluids.** **GameObject > 2D Object > Fluid > Water** (or Lava, Acid, Poison). Set the body's **Sorting
   Layer** to **Fluids** in its inspector, so it can refract what is behind it.
5. **Foliage.** **GameObject > 2D Object > Foliage > Grass**, **Bush** or **Vine**, and one **Foliage Wind**
   in the scene (**Add Component > Foliage 2D > Foliage Wind**). Add **Foliage Pusher 2D** to your characters
   so they bend the plants.
6. **The links.** **GameObject > 2D Object > Environment Bundle > Weather Links**: the weather now drives the
   foliage wind and the rain ripples the fluids. See [The links](links.md).
7. **Lights.** Check that your 2D lights light the **Fluids** layer (next section).

## Draw order

| What | Sorting layer | Why |
|---|---|---|
| Sky, clouds, background art | Default (or your own layers), low order | Drawn first, behind everything |
| Ground, characters, foliage | Default (or your own layers) | Foliage works on any layer; use the order to put grass in front of or behind characters |
| Fluid bodies | **Fluids** | Drawn last, so the water refracts and reflects everything drawn before it |

The showcase uses only **Default** and **Fluids**. Nothing in the packs needs a sorting layer of its own
besides Fluids.

## 2D lights

A Light 2D only lights the sorting layers in its **Target Sorting Layers**. Lights made before the Fluids layer
existed do not include it, and the water then draws black. After step 1, open each Light 2D (the Global Light
included) and add **Fluids** to its Target Sorting Layers, or pick **All**.

Sky & Weather 2D changes the colour and intensity of the lights it drives; it does not change which layers
they reach.

## Depth

Depth & Atmosphere 2D blurs and hazes the art you put under a **Depth Layer 2D**. Keep the gameplay plane
(ground, characters, fluid bodies and the plants around them) out of Depth Layers: it stays sharp, at depth 0.
Put the mountains, hills and far trees under Depth Layers, as the showcase does.

The sky does not need a Depth Layer: it is already the farthest thing in the scene. Depth & Atmosphere 2D's haze
uses its own colours; pick a look that matches your sky (the showcase uses **Forest**).

## Wind

Foliage Shaders 2D has one active **Foliage Wind** per scene. With **Weather Wind To Foliage** on, it sets that
wind every frame from the weather, so change the wind on the weather (or the link's fields), not on the Foliage
Wind. Turn the link off and the Foliage Wind is yours again. Foliage Wind Zones still work on top, for a gust in
one place.

## Rain and fluids

Sky & Weather 2D's rain splashes on colliders on its own. **Rain On Fluids** adds ripples on every fluid body
in the camera's view while it rains. A body out of view gets no drops and costs nothing.

## Performance

Each pack's cost is measured in its own documentation; together they add up, with no extra cost for the links
(two small scripts, a few drops per second). On mobile, the cheapest combination is Depth & Atmosphere 2D on
**UltraFast** and fluids without Mirror Reflection where you do not need it.

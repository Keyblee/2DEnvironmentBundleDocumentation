# The links

Two components that only make sense with the packs together. Both are on the **Environment Links** object of
the showcase. Add them to your own scene with **GameObject > 2D Object > Environment Bundle > Weather Links**,
or add each one on its own with **Add Component > 2D Environment Bundle**.

![Storm: the weather's wind bends every plant](Images/storm-wind.png)

## Weather Wind To Foliage

Every frame, it sets the active **Foliage Wind** from the active **Sky & Weather 2D**: the weather's wind
(-1 to 1) becomes the foliage wind's strength, and the weather's gusts its gust strength.

| Field | What it does |
|---|---|
| Calm Strength | Foliage wind on a day without weather wind. Positive blows right. A weather wind blowing the other way turns it around instead of cancelling it. |
| Wind Scale | Foliage wind strength at full weather wind. |
| Calm Gusts | Foliage gust strength on a calm day. |
| Gust Scale | Extra gust strength at full weather gusts. |
| Storm Turbulence | Per-plant sway at full weather wind. On a calm day it stays at the Foliage Wind's own value, which comes back when this component is turned off. |

It needs one Foliage Wind and one Sky & Weather 2D in the scene; without either it does nothing.

## Rain On Fluids

While it rains, drops land at random on every Fluid Body in the camera's view and ripple its surface. Snow does
not ripple. A body out of the camera's view gets no drops, so a large level costs nothing for the pools you do
not see.

![Rain ripples the pond](Images/rain-pond.png)

| Field | What it does |
|---|---|
| Drops Per Unit | Drops per second on each world unit of surface, at full rain. |
| Drop Strength | Impact strength of one drop. Keep it under a body's Splash Threshold for ripples only; above it, every drop also splashes. |
| Drop Radius | Width of the ripple a drop makes, in world units. |
| Camera | Camera whose view limits where drops land. Empty: the main camera. |

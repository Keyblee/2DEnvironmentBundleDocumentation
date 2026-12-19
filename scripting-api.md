# Scripting API

Namespace `SebastianEscobar.EnvironmentBundle2D` (assembly `SebastianEscobar.EnvironmentBundle2D`). Each
pack's own API is in its documentation ([Pack documentation](packs.md)).

```csharp
using SebastianEscobar.EnvironmentBundle2D;

var wind = FindAnyObjectByType<WeatherWindToFoliage>();
wind.WindScale = 2.5f;                  // stronger storms in the grass
float strength = wind.WindFor(-0.5f);   // the foliage wind a given weather wind gives

var rain = FindAnyObjectByType<RainOnFluids>();
rain.DropsPerUnit = 10f;
```

## WeatherWindToFoliage

`MonoBehaviour`, runs in Edit mode too. Sets the active `FoliageWind` from the active `SkyWeather2D` every
frame.

| Member | Type | What it is |
|---|---|---|
| `CalmStrength` | `float` | Foliage wind on a day without weather wind, -3 to 3. |
| `WindScale` | `float` | Foliage wind strength at full weather wind, 0 to 3. |
| `WindFor(float weatherWind)` | `float` | The foliage wind strength a weather wind (-1 to 1) gives, clamped to ±3. |

Calm Gusts, Gust Scale and Storm Turbulence are set in the inspector ([The links](links.md)).

## RainOnFluids

`MonoBehaviour`. While it rains, drops ripple every `FluidBody` in the camera's view.

| Member | Type | What it is |
|---|---|---|
| `DropsPerUnit` | `float` | Drops per second on each world unit of surface, at full rain. |
| `DropStrength` | `float` | Impact strength of one drop. |

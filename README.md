# Afterburn · Interceptor Lab

**[Play Afterburn in your browser](https://jamielyz1001.github.io/afterburn-interceptor-lab/)**

Tune a fighter in an aircraft maintenance workshop, then fly a timed pursuit through the mountains. Close to firing range before the target escapes. There are four playable aircraft, nine component slots and five rivals.

## Build your aircraft

Choose **Enter factory** to inspect the engine. Open **Airframe** to select a fighter. Try the Kestrel for a balanced first flight, the Comet for launch acceleration, the Bison for extra strength and cooling, or the Phantom for top speed. Select parts directly on the aircraft or from the list. Each slot has three variants.

- **Airframe** lets you trade wing speed, fuselage strength, radiator cooling and tank capacity against acceleration.
- **Engine** opens a workshop view with five selectable parts. Choose **3D model** to rotate the engine or **Exploded** to see how the fan, compressor, combustor, turbine and nozzle fit together.
- **Flight log** restores the aircraft, parts and target from a recent flight.

## Fly a pursuit

Choose a target at the bottom of the factory and press **Start pursuit**. You launch at full throttle. Start with the Viper, then try the Flanker with a stock Kestrel. Tap once per lane change. Banking costs speed, especially when you cross two lanes at once. Line up early, then fly straight to recover. A green ring rewards you with 2.2 seconds of extra speed without adding heat.

| Keyboard | On-screen control | Action |
| --- | --- | --- |
| A / D or left / right | Side buttons | Bank one lane |
| W / S or up / down | Throttle slider | Change power |
| Hold Space | Hold Afterburner | Extra thrust while held |
| E | Overdrive | Use one tank charge for a 1.5-second burst |
| Esc | Pause | Pause or resume |

Combine a speed gate, Overdrive and Afterburner for a short triple boost. Ease off when the heat warning appears.

**Integrity** measures the engine’s structural health. Each flight starts at 100%. Structural load above 100% causes damage. Reduce power to stop the damage. Lost integrity returns on your next flight. The engine fails at 0% integrity or 100% heat. Tap **Integrity** during a flight to pause and check the current load.

## Files

Download [index.html](./index.html) and open it in a modern browser for offline play. The game includes its artwork, fonts, sounds and model data. WebGL 2 enables interactive 3D rotation. A layered fallback is available on other devices.

[Afterburn.zip](./Afterburn.zip) includes the offline game, editable source files, assets and third-party licenses. To develop locally, serve the extracted source directory over HTTP. The root HTML file is ready for static hosting.

All flight values are fictional. Settings, the current build and recent flights stay in your browser.

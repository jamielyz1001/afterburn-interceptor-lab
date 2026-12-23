# Afterburn · Interceptor Lab

**[Play the campaign in your browser](https://jamielyz1001.github.io/afterburn-interceptor-lab/)**

Start with the F-90 Kestrel in an aircraft maintenance workshop. Win eight missions to collect nine fighters and ten engine upgrades. Flight values are fictional.

## Campaign

Press **Enter factory**, then open **Campaign** to see your next mission. First victories unlock the aircraft you faced and the engine parts listed below. Choose **Fly** on the result screen to take your new fighter to the next mission. Revisit any cleared mission with any aircraft in your fleet.

| Mission | Flight | Weather | Aircraft earned | Engine parts earned |
| --- | --- | --- | --- | --- |
| 01 | Straight pursuit | Clear | VX-16 Viper | Compact and high-flow intake fans |
| 02 | Pursuit | Clear | SK-35 Flanker | 3-stage compressor and reinforced turbine |
| 03 | Escape | Clear | XF-7 Comet | 7-stage compressor |
| 04 | Pursuit | Rain | FX-22 Raptor | Lean-burn combustor |
| 05 | Pursuit | High wind | K-43 Scythe | High-output combustor |
| 06 | Escape | Low visibility | T-42 Bison | Lightweight turbine |
| 07 | Pursuit | Low visibility | X-99 Specter | Wide nozzle |
| 08 | Escape | Storm | VX-9 Phantom | Convergent nozzle |

In **Pursuit**, reach firing range before time runs out. The first mission is a straight run with no gates. From Mission 02, change lanes to follow your target. Fly through green rings for a 2.2-second boost without extra heat. Banking costs speed, so line up early.

In **Escape**, watch the rear camera. Stay outside the pursuer's capture range until the clock reaches zero. A positive gap change means you are pulling away. Change lanes to shake the pursuer, then accelerate on the straight.

Rain increases drag and helps the engine cool. Gusts push the jet sideways. Low cloud hides each ring until the last 2.7 seconds. The final storm combines all three conditions.

## Workshop

Select a part in the workshop to compare performance. Switch to **3D model** to rotate the engine or **Exploded** to separate its modules. In **Airframe**, switch aircraft and customize the wings, fuselage, radiator and tanks. **Reset** restores the current bench. After a loss, you can fit a suggested setup from your unlocked equipment.

| Keyboard | On-screen control | Action |
| --- | --- | --- |
| A / D or left / right | Side buttons | Bank one lane from Mission 02 |
| W / S or up / down | Throttle slider | Change power |
| Hold Space | Hold Afterburner | Extra thrust while held |
| E | Overdrive | Use one tank charge for a 1.5-second burst |
| Esc | Pause or Integrity | Pause and check the engine |

**Integrity** measures the engine’s structural health. Structural load above 100% causes damage. Reduce power to stop further damage. Each flight starts with full integrity. The engine fails at 0% integrity or 100% heat.

## Saves and files

Campaign progress stays in the current browser at the current game address. Use the same browser and address to continue. **Flight log** stores your last 30 flights. Previous flights are marked Classic, and their setups become available when you have earned the required parts and aircraft.

Download [index.html](./index.html) and open it in a modern browser for offline play. The game includes its artwork, fonts, sounds and model data. WebGL 2 enables interactive 3D rotation. A layered fallback is available on other devices.

[Afterburn.zip](./Afterburn.zip) includes the offline game, editable source files, assets and third-party licenses. To develop locally, serve the extracted source directory over HTTP. The root HTML file is ready for static hosting.

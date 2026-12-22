# York University STAIRS Sundial Simulator

**[Open the 3D simulator](https://celestialtimekeeper.ca/STAIRS-Sundial/)** · [Download a release](https://github.com/yba2cuo3/STAIRS-Sundial/releases) · [Visit York University’s sundial page](https://www.yorku.ca/science/observatory/sundial/)

How can a strip of sunlight tell you the time? Explore York University’s STAIRS sundial in Toronto, Canada. Turn the handwheel to rotate the gnomon, watch sunlight pass between its two faces and compare the time on the curved scale with Toronto clock time.

Start with **Automatic** for a guided reading. Switch to **Manual** to investigate why a reading changes or disappears, even when the Sun is still shining.

## Take your first reading

1. Open the simulator in a browser. Choose **May 15, 2027** under **Toronto date** and set **Civil time** to **12:00**. You can also select **Now** during daylight in Toronto.
2. Leave **Reading tolerance mode** on **Automatic** and select **Auto-align**.
3. Find the ring on the gold strip in the **Time-band close-up**. It marks the point used for **Measured dial time**. For the May example, expect **11:59 EDT**, about 1.1 minutes slow.
4. Turn on **Show light path in 3D**. Drag the view to follow the light from the gnomon to the scale. Use **+** and **−** to zoom or **Reset view** to return to the starting view.
5. Enable **Track Sun** and move the **Civil time** slider. Alternatively, select **Play daylight** to advance in steps of 1, 3, 5 or 10 minutes.

The simulator uses Toronto local time, including daylight saving time. On the casting, Roman numerals indicate daylight time and Arabic numerals indicate standard time. The close-up shows the active time scale.

## Two independent controls

**Reading tolerance** determines where the simulator looks for a reading. **Gnomon alignment** determines where sunlight falls. You can adjust either one while holding the other steady.

| Control | What it does |
| --- | --- |
| **Automatic** | Chooses a reading tolerance for the date. |
| **Manual** | Lets you set a limit from 0% to ±50%. Your setting stays in effect when you change dates. |
| **Auto-align** | Turns the gnomon once for the selected date and time. |
| **Track Sun** | Keeps the gnomon aligned as you change the date or time. |
| **Handwheel** | Rotates the gnomon and switches tracking off. Select the slider and use the arrow keys for fine adjustments. |

Both tolerance modes use the same seasonal alignment when you select **Auto-align** or **Track Sun**. If tracking is off, select **Auto-align** again after changing the date to apply the seasonal setting.

### What does ±5% mean?

The simulator checks the dashed centreline first. If necessary, it searches up to 5% of the **full width of the time band** above and below that line. The blue lines mark the search limits. At 0%, only a centreline reading qualifies. At ±50%, the search reaches both edges.

Widening the limit can admit an off-centre reading. It does not move the light or guarantee a more accurate time. If a reading already qualifies closer to the centre, a wider limit may give exactly the same result.

## Try an experiment near the summer solstice

**Can you recover a reading without moving the gnomon?**

1. Set **June 5, 2027** at **12:00 Toronto time**. Choose **Automatic** and select **Auto-align**. The handwheel should read **64.05°** and the dial should show a dash.
2. Switch to **Manual**. Keep the wheel still and increase the limit from **±5%** to **±6%**, then **±7%**.
3. At **±7%**, look for the ring **7% below centre**. The simulated dial reads **11:58 EDT**, about **1.7 minutes slow**.
4. Keep the limit at **±7%** and move the handwheel to **65.00°**. The reading disappears. Widen the limit to **±20%** and compare the new reading with the earlier one.
5. Select **Automatic**, then **Auto-align** to return to the original conditions.

The first part changes only the search area. The second changes the path of the light. Watch the gold strip, the ring and the reported time error separately. A very narrow strip can qualify in the model yet be difficult to see outdoors.

## How Automatic follows the seasons

| Toronto dates | Alignment used by Auto-align and Track Sun | Automatic limit |
| --- | --- | ---: |
| January 5 – June 6 | Left face | ±5% |
| June 7 – July 5 | Central opening | ±20% |
| July 6 – December 6 | Right face | ±5% |
| December 7–14 | Right face | ±13% |
| December 15 – January 4 | Central opening | ±20% |

To try the conventional two-face method by hand, turn the left face toward the Sun from December 22 through June 21 and the right face from June 22 through December 21. Near the solstices, compare that approach with **Auto-align**, which turns the opening between the faces toward the Sun.

## Reading the display

- **Gold** shows the projected strip of sunlight. It can extend outside the blue limits. The **ring** identifies the actual reading.
- **Dark brown** shows the gnomon’s shadow. **Grey** shows shade from the frame.
- **Fast** means the dial reads later than Toronto civil time. **Slow** means it reads earlier. The displayed time rounds to the nearest minute, while the reported error uses the unrounded midpoint.
- **Strip width** describes how much of the time scale the light covers. A two-minute-wide strip can still be centred on the correct time.
- **A dash (—)** means no reading qualified. Check the status message. The frame may obstruct the light, the strip may fall outside the limits, or the shadows may merge. A strip spanning more than seven minutes is too wide for the simulator to report a time.

## What the simulation can tell us

In a 2027 comparison, the simulator checked **8,804 half-hour samples** with the Sun’s centre above Toronto’s geometric horizon. With seasonal auto-alignment, Automatic returned a reading in **8,450 samples (95.98%)**. The conventional two-face method returned **7,094 (80.58%)** at ±5% and **7,202 (81.80%)** with the seasonal limits in the table above.

Automatic matched all 7,202 readings from the wider conventional method and added 1,248 more. Its main advantage was **more opportunities to read the dial**. On June 5–6 and July 6–9, 2027, no half-hour sample qualified in Automatic. Some other dates had gaps during part of the day.

These figures describe simulated availability for that year. The close-up traces parallel rays from the centre of the Sun. It omits blur from the Sun’s finite diameter, atmospheric refraction along the light path and obstructions in the surrounding landscape. The campus scene provides visual context. Actual visibility also depends on sky conditions, contrast and the observer.

## Using the simulator offline

Download a ZIP from [Releases](https://github.com/yba2cuo3/STAIRS-Sundial/releases), extract the ZIP and open `index.html` in a modern browser. The simulator is self-contained. The interactive 3D view requires WebGL 2.

## Credits

- **Simulator** — Marc Nadeau (3DMason) · [Celestial Timekeeper](https://celestialtimekeeper.ca/)
- **CAD models** — Provided by Dr. R. L. Kellogg, Vice President of the [North American Sundial Society (NASS)](https://sundials.org/).
- **3D scale figure** — Adapted from [Contemplation in a Teal Sweater](https://sketchfab.com/3d-models/contemplation-in-a-teal-sweater-c8d59635cfa74e7485968083c39b8eac) by restore50 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The model was rescaled, reoriented and converted for the simulator.

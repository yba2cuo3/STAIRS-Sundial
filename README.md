# York STAIRS Sundial Simulator

[Open the simulator](https://celestialtimekeeper.ca/STAIRS-Sundial/) · [Release history](CHANGELOG.md) · [2027 accuracy study](docs/accuracy-2027.md)

Explore how the STAIRS sundial at York University in Toronto tells time. Set a date, turn the gnomon and compare the time indicated by sunlight with Toronto civil time.

## Try a first reading

1. Choose **March 20, 2027** and set **Civil time** to **12:00** in Toronto.
2. Select **Automatic** and click **Auto-align**.
3. Look for the dark ring on the gold strip in **Time-band close-up**. The dial should read **11:59 EDT**. The simulator calculates the error before rounding the displayed time.
4. Turn on **Track Sun** and move the time slider, or select **Play daylight** to watch the Sun move through the day.

Drag the 3D view to orbit and use the zoom controls to inspect the dial. The 3D scene requires WebGL 2. To run locally, extract the simulator ZIP and open `index.html` in a browser.

## Reading the strip on the Time-band close-up

The white dashed line marks the centre of the equatorial crescent. Blue dotted lines show how far the simulator may search for a readable strip. A dash (—) means no strip qualified at that setting.

**Automatic** chooses the search limit by date. Near the solstices, Auto-align aims the opening between the two faces toward the Sun. **Manual** lets you set the limit yourself. Moving the handwheel turns off tracking.

For a useful comparison, try December 14, 2027 at noon in Toronto. Select Manual, click Auto-align and change the limit from ±5% to ±13%. The wider search should reveal a reading of 11:59 EST.

## Reporting a problem

Please include the release number if known, device, browser, simulated date and Toronto time, tolerance mode, handwheel angle and a screenshot.

## Credits and reuse

- Simulator by [Marc Nadeau (3DMason)](https://celestialtimekeeper.ca/).
- CAD models provided by Dr. R. L. Kellogg, Vice President of the [North American Sundial Society](https://sundials.org/).
- 3D scale figure adapted from *Contemplation in a Teal Sweater* by restore50, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The figure was scaled, repositioned, rotated and encoded for the simulator.

The figure’s licence applies to that asset. Check the applicable permissions before redistributing the simulator or reusing the CAD models.

[Learn about the physical sundial at York University](https://www.yorku.ca/science/observatory/sundial/)

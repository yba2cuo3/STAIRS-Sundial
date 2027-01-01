# York STAIRS sundial · 2027 simulation study

[Return to the simulator guide](../README.md) · [Open the simulator](https://celestialtimekeeper.ca/STAIRS-Sundial/)

In the 2027 Toronto simulation, **Automatic provided at least one valid reading on 359 days, compared with 309 for Wider Conventional**. Aiming the central slit directly at the Sun near the solstices extended the simulated reading period by **50 days** without modifying the sundial.

Automatic retained all 7,202 readings obtained with Wider Conventional and added 1,248. Mean absolute error increased by approximately nine seconds, from 1.01 to 1.16 minutes. Every reading that passed the optical criteria in the four main tests was within five minutes of Toronto civil time.

> **Field verification is still needed.** The simulation assumes ideal conditions. On the actual sundial, the Sun’s finite angular diameter, atmospheric conditions, manufacturing and alignment tolerances, surface finish and the observer’s ability to distinguish narrow or partially obscured light bands can affect the results.

## Annual results

The study tested each method at the same 8,804 half-hourly times in 2027 when the Sun’s centre was above the Toronto horizon. Readability is the percentage of those samples that produced a valid reading. A day counts as readable if at least one sample qualified.

| Measure | Centerline | Conventional | Wider Conventional | Automatic |
|---|---:|---:|---:|---:|
| Potential readings | 8,804 | 8,804 | 8,804 | 8,804 |
| Valid readings | 6,911 | 7,094 | 7,202 | 8,450 |
| Readability | 78.50% | 80.58% | 81.80% | 95.98% |
| Optical failures | 1,893 | 1,710 | 1,602 | 354 |
| Accuracy failures (absolute error > 5 min) | 0 | 0 | 0 | 0 |
| Days with a valid reading | 295 | 303 | 309 | 359 |
| Days without a valid reading | 70 | 62 | 56 | 6 |
| Mean absolute error | 1.01 min | 1.02 min | 1.01 min | 1.16 min |
| Largest absolute error | 3.72 min | 3.72 min | 3.72 min | 4.91 min |

An **optical failure** occurs when no light band meets the optical criteria within the search area. An **accuracy failure** occurs when a qualifying band gives a time more than five minutes fast or slow. The error statistics use the unrounded midpoint of each accepted band and exclude both kinds of failure.

## How the four methods differ

The first three methods follow the seasonal instructions on the sundial. Turn the left flange towards the Sun from December 22 through June 21 and the right flange from June 22 through December 21.

- **Centerline** checks only the centreline of the equatorial arc.
- **Conventional** searches up to ±5% from the centreline.
- **Wider Conventional** keeps the seasonal flange facing the Sun and varies the search limit by date.
- **Automatic** uses the same search limits as Wider Conventional. From June 7 through July 5 and December 15 through January 4, it aims the central slit straight at the Sun.

The **centreline** is a position on the equatorial arc. The **central slit** is an opening in the gnomon. Aiming the slit straight at the Sun can produce a valid reading well away from the centreline.

### Alignment and search limits

| Toronto dates, inclusive | Wider Conventional | Automatic |
|---|---|---|
| January 1–4 | Left ±20% | Central slit ±20% |
| January 5–June 6 | Left ±5% | Left ±5% |
| June 7–21 | Left ±20% | Central slit ±20% |
| June 22–July 5 | Right ±20% | Central slit ±20% |
| July 6–December 6 | Right ±5% | Right ±5% |
| December 7–14 | Right ±13% | Right ±13% |
| December 15–21 | Right ±20% | Central slit ±20% |
| December 22–31 | Left ±20% | Central slit ±20% |

The reading tolerance sets the distance the simulator searches on either side of the centreline. It is a percentage of the full 177.8 mm arc width, independent of the five-minute time error limit. The search starts at the centreline and moves outwards in 1% steps (1.778 mm), stopping at the first distance with a qualifying band.

| Search limit | Maximum distance from centreline |
|---|---:|
| 0% | 0 mm |
| ±5% | ±8.89 mm |
| ±13% | ±23.11 mm |
| ±20% | ±35.56 mm |

All four main tests used the same date-dependent optical criteria. During the central-slit periods, the simulator requires a nearly vertical light band even when a seasonal flange faces the Sun.

## Why the optical criteria matter

A separate test applied the ordinary Wider Conventional optical criteria throughout the year, including the solstice periods. It detected **7,798 light bands across 344 days**. Of these, **567 exceeded the five-minute error limit**, with some absolute errors approaching 15 minutes. That left **7,231 readings within ±5 minutes**. The 344 days count optical detections before the accuracy check. The study did not report the number of days remaining after that check.

## Reading near the solstices

At Toronto noon on both solstices, the two methods used the same ±20% search limit. Changing the gnomon orientation made a reading possible.

| Date | Wider Conventional | Automatic | Reading position |
|---|---|---|---|
| June 21, 2027 | Left flange +64.85°, no reading | Central slit +19.85°, 11:59 EDT | 19% below centre |
| December 21, 2027 | Right flange −41.00°, no reading | Central slit +4.00°, 12:02 EST | 19% above centre |

Automatic produced no valid half-hourly reading on **June 5–6 and July 6–9**. Manual adjustment can sometimes recover a reading. For example, at noon on June 5, keep the handwheel at 64.05° and increase the limit from ±5% to ±7% in Manual mode. The simulator reads 11:58 EDT at 7% below centre.

After the experiment, select **Automatic** and **Auto-align** to restore the date-specific settings.

## Study source

Marc-André Nadeau and Dr. Robert Kellogg, *How Should We Read the York STAIRS Sundial?*, draft V2, Tables 1–4 and Figures 2–3. The draft identifies simulator v1.0.0 as the study reference. The v1.0.1 and v1.0.2 visual updates retained the reading calculations.

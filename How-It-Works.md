# How it works

Everything runs offline in plain Python. This page is the short version; the full derivation is in [`docs/how-it-works.md`](https://github.com/Arisudan/sweepsar/blob/main/docs/how-it-works.md).

## The pipeline

1. **Project** the area from latitude/longitude to metres around its centre (equirectangular approximation, fine for areas a few kilometres across).
2. **Swath width** from the pinhole camera model.
3. **Line spacing** from the swath and the side overlap.
4. **Sweep lines**: rotate the area to the chosen heading, clip evenly spaced lines against its edges, alternate direction line by line.
5. **Estimate** path length, flight time and the battery check.
6. **Sorties**: if it does not fit, group lines greedily until each sortie fits the usable battery, counting the transit from and to launch.
7. **Export** GeoJSON, a QGroundControl plan and an SVG.

## The formulas

```text
swath       = altitude x sensor_width / focal_length
spacing     = swath x (1 - side_overlap)
lines       = ceil(area_height / spacing)         (spaced evenly, never wider than requested)
flight time = path length / speed
usable time = endurance x (1 - reserve)
```

Worked example, from the [Getting started](Getting-Started) run: 80 m altitude, 13.2 mm sensor, 8.8 mm lens gives a swath of 80 x 13.2 / 8.8 = **120 m**. With 70 % overlap the spacing is 120 x 0.3 = **36 m**, matching the 36.0 m in the output.

## Limits of the model

- Flat ground, constant altitude and speed, no wind.
- Only **side** overlap is modelled, not overlap along the flight direction.
- Sorties are strips in line order, not compact blocks, so on wide areas the aircraft may transit far from home.
- No terrain following, obstacle or airspace awareness.

These are tracked as issues; see the [Roadmap](Roadmap).

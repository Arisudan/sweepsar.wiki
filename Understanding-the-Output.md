# Understanding the output

## The summary

| Line | Meaning |
| --- | --- |
| `area` | Size of the search area in hectares |
| `flight lines` | Number of parallel passes, the spacing between them and the camera swath |
| `path length` | Distance flown, including the turns between lines |
| `flight time` | Path length divided by speed. By default a **lower bound**: no takeoff, climb, turns or wind. With `--turn-time` and `--flight-overhead` it adds those allowances (the line says so). Wind is never modelled |
| `battery` | Whether one flight fits the usable battery (endurance minus the reserve) |
| `sorties` | The flights needed when it does not fit. Each starts and ends at the first waypoint |

## The picture

<img src="/docs/assets/preview.png" alt="Survey preview" width="760">

- **Teal outline**: the search area.
- **Coloured lines**: the flight path, one colour per sortie.
- **Green START, red END**: where the survey begins and ends.
- **Dashed lines**: the transit from the launch point to the start of each sortie.
- **Red areas, dashed outline**: keep-out zones and their safety margin.
- **Scale bar and N arrow**: size and orientation.

> [!NOTE]
> On a concave area the path crosses outside the shape between segments, as in this picture. That is the planner connecting two segments with a straight transit.

## The files

| File | Contents | Open it with |
| --- | --- | --- |
| `.svg` | The picture above | Any web browser, offline |
| `.geojson` | The area polygon and the flight path | QGIS, geojson.io |
| `.plan` | Survey waypoints at your altitude, relative to the takeoff point | QGroundControl |

If several sorties are needed you get `name_1.plan`, `name_2.plan` and so on.

> [!WARNING]
> The `.plan` file has **no takeoff, return-to-launch or failsafe items**. Add them yourself in your ground station and review every waypoint. The export is minimal and has not been validated against every QGroundControl version.

Next: [Field checklist](Field-Checklist).

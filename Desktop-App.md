# Desktop app (Linux)

`sweepsar-gui` is a desktop planner in the spirit of ground-control software. It is built on Tk from the Python standard library, so there is nothing extra to install beyond `python3-tk`.

<img src="https://raw.githubusercontent.com/Arisudan/sweepsar/main/docs/assets/app.png" alt="The SweepSAR desktop app" width="820">

> [!NOTE]
> Developed and tested on Ubuntu 24.04 under X11, and smoke-tested in CI on a virtual display. Linux only for now.

## Layout

| Area | What it does |
| --- | --- |
| **Left panel** | Safety notice, area buttons, canvas centre, parameters, **Plan survey**, and the text summary |
| **Map canvas** | Dark metre grid showing the area, the flight path (one colour per sortie), START/END markers, scale bar and north arrow |
| **Status bar** | What just happened, and hints for the current mode |

## Open an area

**Open area** (or `Ctrl+O`) loads a GeoJSON or KML file. The view fits to the area and the survey is planned straight away.

## Draw an area

1. Enter the latitude and longitude of where you want the canvas centred.
2. Click **Draw area**, then click the corners on the grid.
3. Finish with a **double-click**, a **right-click**, or the **Finish area** button. `Esc` cancels.

An area needs at least three corners.

## Change the plan

Edit any parameter and press **Plan survey** (or `Enter` in a field). Leave **Battery endurance** empty to skip the battery check; enter minutes to see whether it fits and to get sorties. See [Choosing parameters](Choosing-Parameters).

## Keep-out zones

With an area on screen, press **Draw keep-out**, click the corners of a lake, building or no-fly zone, then double-click, right-click or press **Finish keep-out**. The zone is drawn in red, with a dashed outline for its safety margin (the **Keep-out margin** field, default 5 m). Press **Plan survey** to replan. Opening a file whose polygon has holes loads them as zones automatically. **Clear area** removes the area and its zones.

## Theme and layout

**View > Switch light / dark theme** (Ctrl+T) changes the theme. Parameters are on the left in two columns, the map is in the middle, and the results panel sits under the map.

## Navigate and export

| Action | How |
| --- | --- |
| Zoom | Mouse wheel |
| Pan | Middle-mouse drag |
| Export GeoJSON, QGroundControl plan, SVG | **File > Export** |
| Quit | `Ctrl+Q` |

With several sorties, the plan export writes one numbered file per sortie.

> [!WARNING]
> The `.plan` file contains survey waypoints only. Add takeoff, return-to-launch and failsafes in your ground station and review every waypoint before flying.

Something not working? See [Troubleshooting](Troubleshooting).

# FAQ

**Does SweepSAR fly the drone?**
No. It writes plans only. It never connects to, arms or controls a vehicle.

**Can I trust the numbers?**
They are estimates from a simple model: flat ground, constant speed, no wind. Flight time is a lower bound. Always check a plan in your ground station and keep real margin. See the [Field checklist](Field-Checklist).

**How do I get a more realistic flight time?**
Add your own measured allowances: `--turn-time` (seconds per turn) and `--flight-overhead` (seconds per flight for takeoff, climb, descent and landing). The battery check and sorties use them too.

**Can it plan a search around a last-known point?**
Yes: `sweepsar square --center LAT,LON --radius M ...` plans an expanding square. See [Command line](Command-Line). It is one flight with no sorties and ignores keep-out zones.

**Does it need internet?**
No. Planning, the desktop app and the exports all run offline.

**Which area formats work?**
GeoJSON and KML polygons. If a file has several, the first is used.

**Which operating systems are supported?**
Linux is tested. The command line is plain Python 3.9+ and is expected to work on Windows and macOS, but that is not tested yet, and the desktop app and installers for those systems are planned. See the [Roadmap](Roadmap#platforms). If you have a Windows PC or a Mac, [try it and tell us](https://github.com/Arisudan/sweepsar/issues/59).

**Which ground stations work with the `.plan` file?**
The export targets QGroundControl, but it is minimal and not validated against every version. It contains survey waypoints only: add takeoff, return-to-launch and failsafes yourself.

**Can I avoid a lake, a building or a no-fly area?**
Yes. Use holes in the area polygon, `--keepout FILE`, or **Draw keep-out** in the app. Lines never enter a zone or its safety margin, and transits route around it. The zones are **not** exported to the `.plan` file as a geofence, so they are not enforced in flight.

**Why does the path cross outside my concave area?**
Between two segments on the same line the aircraft transits in a straight line. Try another heading, or split the area.

**Why is there no map under the area?**
Offline-first is a design goal, so there are no map tiles. Open the `.geojson` export in QGIS or geojson.io to see it over a real map.

**How do I get several batteries' worth of plans?**
Give `--endurance-min`. If the survey does not fit, you get sorties and one numbered `.plan` file for each.

**How can I help?**
Pick a starter issue. See [Contributing](Contributing).

**I found a plan that looks unsafe.**
Please [report it](https://github.com/Arisudan/sweepsar/issues/new/choose). For security problems use the repository's private vulnerability reporting.

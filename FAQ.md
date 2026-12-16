# FAQ

**Does SweepSAR fly the drone?** No. It only writes plans. It never connects to a vehicle.

**Does it need internet?** No. It runs fully offline with no dependencies.

**Which file formats can I give it?** GeoJSON and KML polygons. The first polygon is used.

**Which ground stations work?** The `.plan` export targets QGroundControl, but it is minimal and
not validated against every version. Open it and check every waypoint.

**Why is my estimated time shorter than reality?** It is path length divided by speed. It ignores
takeoff, climb, turns, wind and battery ageing.

**Why does the path cross outside my concave area?** Between segments on the same line the
aircraft transits in a straight line. Splitting the area into simple parts avoids that.

**How do I report a bug or a safety problem?** Use the
[issue forms](https://github.com/Arisudan/sweepsar/issues/new/choose). For security problems use
private reporting, see SECURITY.md in the repository.

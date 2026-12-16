# Command line

```text
sweepsar plan AREA [options]
```

`AREA` is a GeoJSON or KML file containing a polygon (the first polygon is used).

## Options

| Option | Meaning | Default |
| --- | --- | --- |
| `--altitude` | Flight altitude in metres (**required**) | none |
| `--speed` | Ground speed in m/s (**required**) | none |
| `--side-overlap` | Overlap between adjacent lines, 0 to under 1 | `0.7` |
| `--heading` | Flight-line direction, degrees clockwise from north | `0` |
| `--sensor-width` | Camera sensor width in mm | `13.2` |
| `--focal-length` | Lens focal length in mm | `8.8` |
| `--endurance-min` | Battery endurance in minutes; enables the battery check and sorties | off |
| `--reserve` | Fraction of the battery held back | `0.25` |
| `--turn-time SEC` | Seconds lost in each turn between lines. Optional, makes the time estimate more realistic | `0` |
| `--flight-overhead SEC` | Seconds per flight for takeoff, climb, descent and landing | `0` |
| `--keepout FILE` | GeoJSON/KML whose polygons are keep-out zones (repeatable). Holes in the area file count too | none |
| `--keepout-buffer` | Safety margin around keep-out zones, metres | `5` |
| `--geojson-out FILE` | Write the area and flight path as GeoJSON | off |
| `--plan-out FILE` | Write a QGroundControl `.plan` (numbered files if several sorties) | off |
| `--svg-out FILE` | Write an offline SVG preview | off |

Exit codes: `0` success, `2` an error such as a missing file or an invalid area (the message starts with `error:`).

## Examples

**A quick estimate** for a 200 m field:

```bash
sweepsar plan examples/field.geojson --altitude 60 --speed 10
```

```text
area:         4.00 ha
flight lines: 8 (spacing 27.0 m, swath 90.0 m)
path length:  1.77 km
flight time:  3.0 min (lower bound: no turns, climb or wind)
```

**With a battery check** (20 minutes of endurance, 25 % reserve):

```bash
sweepsar plan examples/field.geojson --altitude 60 --speed 10 --endurance-min 20
```

```text
battery:      OK (usable 15.0 min)
sorties:      1 (each returns to the first waypoint)
```

**A more realistic time** (your own measured allowances, 4 s per turn and 90 s per flight):

```bash
sweepsar plan examples/field.geojson --altitude 60 --speed 10 --turn-time 4 --flight-overhead 90
```

```text
flight time:  4.7 min (includes 7 turn(s) at 4 s and 90 s per flight; no wind)
```

**KML input and all outputs:**

```bash
sweepsar plan examples/field.kml --altitude 60 --speed 10 --endurance-min 20 \
    --geojson-out survey.geojson --plan-out survey.plan --svg-out survey.svg
```

**Avoiding a pond and a building** (holes in the area file, or `--keepout` files):

```bash
sweepsar plan examples/field_with_keepouts.geojson --altitude 60 --speed 10 --heading 90 --endurance-min 6
```

```text
area:         3.75 ha
keep-out:     2 zone(s), flown around (area is net of them)
flight lines: 12 (spacing 27.0 m, swath 90.0 m)
path length:  1.86 km
```

## Expanding-square search

```text
sweepsar square --center LAT,LON --radius METRES --altitude M --speed M/S [options]
```

Plans a clockwise expanding square from a last-known point. `--radius` is half the side of the square to cover. Camera, battery, `--turn-time`, `--flight-overhead`, `--heading` (direction of the first leg) and the output options work as for `plan`.

```bash
sweepsar square --center 13.0827,80.2707 --radius 100 --altitude 50 --speed 8 --endurance-min 15
```

```text
area:         4.10 ha
flight lines: 18 (spacing 22.5 m, swath 75.0 m)
path length:  2.03 km
battery:      OK (usable 11.2 min)
```

The first waypoint is the datum itself, so get there first. It is one continuous flight (no sorties) and it does not know about keep-out zones.

## In scripts

The Python API mirrors the command: `sweepsar.mission.plan_survey(...)` returns a plan object, `sweepsar.sorties.split_sorties(...)` splits it, and `sweepsar.export` writes files. The [source](https://github.com/Arisudan/sweepsar/tree/main/sweepsar) is small and documented.

# Choosing parameters

All numbers below come from real runs on the bundled `examples/flood_plain.geojson` (a 22.5 ha area) at 9 m/s. Your area will differ, but the trends are the same.

## Altitude

Higher flight means a wider swath, so fewer lines and a shorter flight, but less detail on the ground.

| Altitude | Lines | Path | Time |
| --- | --- | --- | --- |
| 50 m | 24 | 13.08 km | 24.2 min |
| 80 m | 15 | 8.63 km | 16.0 min |
| 120 m | 10 | 5.49 km | 10.2 min |

Choose the **lowest altitude that still shows what you are searching for**, and check the local altitude limit.

## Side overlap

More overlap packs the lines closer together.

| Side overlap | Spacing | Lines | Path | Time |
| --- | --- | --- | --- | --- |
| 0.5 | 60 m | 9 | 5.32 km | 9.9 min |
| 0.7 (default) | 36 m | 15 | 8.63 km | 16.0 min |
| 0.8 | 24 m | 23 | 13.02 km | 24.1 min |

Mapping software usually wants high overlap. For a visual search, lower overlap can be enough. Decide from what the operator will actually look at.

## Heading

The heading is the direction of the flight lines, in degrees clockwise from north.

| Heading | Lines | Path | Time |
| --- | --- | --- | --- |
| 0 (north-south lines) | 19 | 7.13 km | 13.2 min |
| 90 (east-west lines) | 15 | 8.63 km | 16.0 min |

> [!TIP]
> Lines along the long side of an area usually mean fewer lines and fewer turns. But this example area has a notch, and east-west lines cross it with long transits, so the total path is **longer** even with fewer lines. **Try two or three headings and compare.**

## Speed, battery and camera

| Parameter | Guidance |
| --- | --- |
| `--speed` | Use your real survey speed, not top speed. It only changes the time estimate. |
| `--endurance-min`, `--reserve` | Use real endurance for your payload and keep at least the default 25 % reserve. |
| `--sensor-width`, `--focal-length` | Set these for your camera. The defaults are a 13.2 mm sensor and an 8.8 mm lens, and wrong values give a wrong swath and spacing. |

## What the numbers assume

Flat ground, constant altitude and speed, no wind. Flight time is a **lower bound**. See [How it works](How-It-Works) and the [Field checklist](Field-Checklist).

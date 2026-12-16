# Choosing parameters

| Parameter | Effect | Guidance |
| --- | --- | --- |
| `--altitude` | Higher means a wider swath and fewer lines, but less ground detail | Pick the lowest altitude that still shows what you are searching for |
| `--side-overlap` | More overlap means closer lines and a longer path | 0.7 is the default; lower it only if detail is not critical |
| `--heading` | Direction of the flight lines | Align with the **long side** of the area to cut turns |
| `--speed` | Ground speed used for the time estimate | Use your real survey speed, not top speed |
| `--endurance-min`, `--reserve` | Battery check and sortie splitting | Use real endurance for your payload; keep at least a 25 % reserve |

Camera defaults are a 13.2 mm sensor and an 8.8 mm lens. Set `--sensor-width` and
`--focal-length` for your camera, or the swath and spacing will be wrong.

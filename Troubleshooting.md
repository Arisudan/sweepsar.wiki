# Troubleshooting

Messages below are copied from the real program.

## Command line

| Message | Cause and fix |
| --- | --- |
| `error: [Errno 2] No such file or directory: '...'` | The area file path is wrong. Check the name and the folder you run from. |
| `error: no Polygon found in the GeoJSON file` | The file holds a point or a line. Draw a **polygon** and export again. |
| `error: invalid KML: ...` | The KML is damaged or not KML. Re-export it from Google Earth. |
| `error: a single flight line plus the return trip exceeds the battery` | Even one line, with the transit from launch and back, is longer than the usable battery. Use more endurance or a smaller reserve, split the area, or try another `--heading`. |
| `error: speed_ms must be positive` | `--speed` must be above 0. |
| `error: side_overlap must be in [0, 1)` | Use a value from 0 up to, but not including, 1, such as `0.7`. |

## Desktop app

| Problem | Cause and fix |
| --- | --- |
| `ModuleNotFoundError: No module named 'tkinter'` | Tk is missing. On Debian/Ubuntu: `sudo apt install python3-tk`. |
| `error: cannot open a display (...)` | The app needs a desktop session. It won't start over plain SSH without X forwarding. |
| Status bar: "Invalid number in the parameters." | One of the parameter boxes is not a number. Leave **Battery endurance** empty to skip the battery check. |
| Status bar: "Draw or open an area with at least 3 corners first." | Open a file, or click **Draw area** and place at least three corners. |
| Nothing is drawn after planning | Press the zoom wheel to zoom out, or reopen the file so the view fits to the area. |

## The plan looks odd

- **A line crosses outside my area.** On a concave shape the planner joins two segments with a straight transit. Try another heading (see [Choosing parameters](Choosing-Parameters)) or split the area into simpler shapes.
- **More lines than I expected.** Spacing is shrunk slightly so lines divide the area evenly, never wider than requested.
- **The flight takes longer than the estimate.** The estimate ignores takeoff, climb, turns and wind. See [Understanding the output](Understanding-the-Output).
- **The swath looks wrong.** Check `--sensor-width` and `--focal-length` against your camera.

## Still stuck?

Search [existing issues](https://github.com/Arisudan/sweepsar/issues), ask in [Discussions](https://github.com/Arisudan/sweepsar/discussions), or [open a bug report](https://github.com/Arisudan/sweepsar/issues/new/choose) with the command you ran, a small sample file and the output.

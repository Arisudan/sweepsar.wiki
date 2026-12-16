# Getting started

Pick one way to install. All of them run offline.

## Option A: Debian / Ubuntu package (desktop app + command)

1. Download `sweepsar_<version>_all.deb` from the [latest release](https://github.com/Arisudan/sweepsar/releases/latest).
2. Install it: `sudo apt install ./sweepsar_<version>_all.deb`
3. Start **SweepSAR** from your applications menu, or run `sweepsar-gui`.

## Option B: pip

```bash
python -m venv .venv && source .venv/bin/activate
pip install sweepsar
```

From [PyPI](https://pypi.org/project/sweepsar/). To work on the code or try the bundled example areas, install from source instead:

```bash
git clone https://github.com/Arisudan/sweepsar.git
cd sweepsar
python -m venv .venv && source .venv/bin/activate
pip install .
```

You get two commands: `sweepsar` (command line) and `sweepsar-gui` (desktop app). The app needs Tk: on Debian/Ubuntu run `sudo apt install python3-tk`.

> [!NOTE]
> Requires Python 3.9 or newer. SweepSAR has no runtime dependencies.

## Plan your first survey

The repository ships example areas in `examples/`. From the cloned folder:

```bash
sweepsar plan examples/flood_plain.geojson --altitude 80 --speed 9 --heading 90 --endurance-min 10 \
    --svg-out survey.svg --plan-out survey.plan
```

Real output from that command:

```text
area:         22.53 ha
flight lines: 15 (spacing 36.0 m, swath 120.0 m)
path length:  8.63 km
flight time:  16.0 min (lower bound: no turns, climb or wind)
battery:      DOES NOT FIT in one flight: see sorties below (usable 7.5 min)
sorties:      3 (each returns to the first waypoint)
  1: 7.3 min, 3.93 km
  2: 7.4 min, 4.01 km
  3: 6.1 min, 3.32 km
```

Open `survey.svg` in a browser. Because the survey needs three flights, you also get `survey_1.plan`, `survey_2.plan` and `survey_3.plan`.

## Use your own area

Draw a polygon in Google Earth and export KML, or in [geojson.io](https://geojson.io) and export GeoJSON. Pass that file to `sweepsar plan`, or open it in the [desktop app](Desktop-App).

## Next steps

- [Choosing parameters](Choosing-Parameters) for sensible altitude, overlap and heading
- [Understanding the output](Understanding-the-Output)
- [Field checklist](Field-Checklist) before any real flight

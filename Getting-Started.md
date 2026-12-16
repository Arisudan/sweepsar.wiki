# Getting started

```bash
git clone https://github.com/Arisudan/sweepsar.git
cd sweepsar
python -m venv .venv && source .venv/bin/activate
pip install .
```

Plan a survey of the bundled example area:

```bash
sweepsar plan examples/flood_plain.geojson --altitude 80 --speed 9 --heading 90 --endurance-min 10 \
    --svg-out survey.svg --plan-out survey.plan
```

Open `survey.svg` in a browser to see the area and path. If the survey does not fit one battery,
you get `survey_1.plan`, `survey_2.plan`, and so on, one per sortie.

To use your own area, draw a polygon in Google Earth (export KML) or geojson.io (export GeoJSON)
and pass that file instead.

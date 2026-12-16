# Roadmap

This is where the project is going, not a promise. Priorities follow what users and contributors need.

## Shipped

| Version | Highlights |
| --- | --- |
| **0.1.0** | Lawn-mower planner for GeoJSON/KML areas, battery check and sorties, GeoJSON / QGroundControl / SVG export |
| **Unreleased** | Keep-out zones (polygon holes, `--keepout` files, safety margin, drawing in the app); optional turn and takeoff/landing time allowances; light/dark theme; pre-flight checklist before `.plan` export |
| **0.2.0** | Linux desktop app, new logo and preview, Debian/Ubuntu package, project renamed to SweepSAR |

## Next: open issues you can pick up

| Issue | Area | Level |
| --- | --- | --- |
| [#16 `--version` flag](https://github.com/Arisudan/sweepsar/issues/16) | CLI | Good first issue |
| [#17 Choose a polygon, MultiPolygon support](https://github.com/Arisudan/sweepsar/issues/17) | CLI | Good first issue |
| [#18 Remember last-used parameters](https://github.com/Arisudan/sweepsar/issues/18) | Desktop app | Good first issue |
| [#19 View menu: fit to area, zoom](https://github.com/Arisudan/sweepsar/issues/19) | Desktop app | Good first issue |
| [#23 Tutorial: Google Earth to plan](https://github.com/Arisudan/sweepsar/issues/23) | Docs | Good first issue |
| [#24 Coverage property tests](https://github.com/Arisudan/sweepsar/issues/24) | Tests | Good first issue |
| [#20 Camera trigger distance and interval](https://github.com/Arisudan/sweepsar/issues/20) | Planner | Help wanted |
| [#21 Optional takeoff and RTL export](https://github.com/Arisudan/sweepsar/issues/21) | Export, safety | Help wanted |
| [#22 Compact-block sorties](https://github.com/Arisudan/sweepsar/issues/22) | Planner | Help wanted |
| [#25 Flatpak, AppImage, PKGBUILD](https://github.com/Arisudan/sweepsar/issues/25) | Packaging | Help wanted |
| [#26 Terrain-aware altitude (design)](https://github.com/Arisudan/sweepsar/issues/26) | Planner | Help wanted |

## Ideas under consideration

These are not scheduled. Open a discussion if one matters to you.

- Drag-and-drop of area files (needs a Tk extension, so it would break the zero-dependency rule)
- Interactive map as an optional view
- Publishing to PyPI

## Packaging

A `.deb` exists since 0.2.0. A polished, stable package is planned once the feature set settles.

Full list: [all open issues](https://github.com/Arisudan/sweepsar/issues). Want to help? See [Contributing](Contributing).

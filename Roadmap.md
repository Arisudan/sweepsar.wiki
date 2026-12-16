# Roadmap

This is where the project is going, not a promise. Priorities follow what users and contributors need.

## Shipped

| Version | Highlights |
| --- | --- |
| **0.1.0** | Lawn-mower planner for GeoJSON/KML areas, battery check and sorties, GeoJSON / QGroundControl / SVG export |
| **Unreleased** | Expanding-square search (`sweepsar square`); keep-out zones (polygon holes, `--keepout` files, safety margin, drawing in the app); optional turn and takeoff/landing time allowances; light/dark theme; pre-flight checklist before `.plan` export |
| **0.2.0** | Linux desktop app, new logo and preview, Debian/Ubuntu package, project renamed to SweepSAR |

## Next: open issues you can pick up

The list changes often, so these filters are always current:

| Filter | For |
| --- | --- |
| [Good first issues](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) | Small, well-described tasks for a first pull request |
| [Help wanted](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) | Bigger features and design work |
| [Command line](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+cli%22) · [Desktop app](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+gui%22) · [Planner](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+planner%22) · [Export](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+export%22) | By part of the code |
| [Windows](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22platform%3A+windows%22) · [macOS](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22platform%3A+macos%22) | Platform support (untested today, planned) |
| [Docs](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+docs%22) · [Packaging](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+packaging%22) · [Tooling](https://github.com/Arisudan/sweepsar/issues?q=is%3Aissue+is%3Aopen+label%3A%22area%3A+tooling%22) | Non-code and project work |

A few of the larger ones:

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

- Sector ordering by probability for large areas
- Along-track overlap and photo spacing (see issue #20)

## Platforms

Only Linux is tested today. The command line is plain Python and is expected to work on Windows and macOS, but that is unverified. The desktop app needs mouse-button and shortcut changes for macOS and a check on Windows. Installers for both are planned. See [#54](https://github.com/Arisudan/sweepsar/issues/54) (CI), [#55](https://github.com/Arisudan/sweepsar/issues/55) (macOS app), [#56](https://github.com/Arisudan/sweepsar/issues/56) (Windows app), [#57](https://github.com/Arisudan/sweepsar/issues/57) and [#58](https://github.com/Arisudan/sweepsar/issues/58) (installers), and [#59](https://github.com/Arisudan/sweepsar/issues/59) (try it and report).

## Packaging

A `.deb` exists since 0.2.0. A polished, stable package is planned once the feature set settles.

Full list: [all open issues](https://github.com/Arisudan/sweepsar/issues). Want to help? See [Contributing](Contributing).

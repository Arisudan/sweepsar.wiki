# Contributing

SweepSAR is open source (MIT) and contributions of every size are welcome: code, tests, docs, bug reports and ideas.

## Where to start

| If you want to... | Do this |
| --- | --- |
| Make a first contribution | Pick a [good first issue](https://github.com/Arisudan/sweepsar/labels/good%20first%20issue). Each lists the files to touch and the acceptance criteria. |
| Take on something bigger | See [help wanted](https://github.com/Arisudan/sweepsar/labels/help%20wanted) |
| Ask a question or share an idea | Open a [discussion](https://github.com/Arisudan/sweepsar/discussions) |
| Report a bug | Use the [bug report form](https://github.com/Arisudan/sweepsar/issues/new/choose) |

## Your first pull request, in nine steps

1. Pick an issue and comment that you'd like to take it. Wait to be assigned.
2. Fork the repository and clone your fork.
3. Create a branch: `git checkout -b feat/short-description`
4. Set up: `pip install -e ".[dev]"`
5. Make the change and add a test.
6. Run the checks: `ruff check . && xvfb-run -a pytest -q` (`xvfb` is only needed for the app tests)
7. Commit with a [Conventional Commit](https://www.conventionalcommits.org/) message.
8. Push and open a pull request. Fill in the template and write `Closes #<number>`.
9. Respond to review. It is a normal conversation, not a judgement.

The full guide is [`CONTRIBUTING.md`](https://github.com/Arisudan/sweepsar/blob/main/CONTRIBUTING.md).

## Ground rules

- **Safety first.** SweepSAR only plans. Changes must never add code that connects to, arms or controls a vehicle.
- Keep the runtime **dependency-free** (standard library only).
- Be kind: see the [Code of Conduct](https://github.com/Arisudan/sweepsar/blob/main/CODE_OF_CONDUCT.md).
- AI-assisted contributions are fine if you have read, run and understood every line, and you say so in the pull request.

## How the code is laid out

| Module | Job |
| --- | --- |
| `geo.py` | Distances, local metric frame, polygon area |
| `planner.py` | Camera swath, line spacing, sweep lines |
| `mission.py` | Distance, time and battery estimates |
| `sorties.py` | Splitting a survey into flights |
| `export.py`, `render.py`, `report.py` | GeoJSON / `.plan`, SVG preview, text summary |
| `cli.py` | The `sweepsar` command |
| `gui.py`, `model.py`, `viewport.py` | The desktop app, its state and its coordinate maths |

Thank you for helping make search-and-rescue planning easier for everyone.

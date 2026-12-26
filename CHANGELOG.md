# NOVA-openai — Changelog

All notable NOVA project changes are recorded here in reverse chronological order. Dates are based on the development notes available at the time this file was created.

## [Unreleased]

- Planned: NOVA 0.3, exploring simple text-pattern or symbol-based learning.
- No NOVA 0.3 implementation changes have been made yet.

## [0.2] — 2026-12-26

### Added
- Expanded the neural network from 2 inputs / 1 output to 2 inputs / 3 outputs.
- Added three learned logic tasks: AND, OR, and XOR.
- Added a browser interface that displays the three output scores.
- Recorded the 0.2 architecture, training settings, truth table, and verification results.

### Changed
- Network architecture: 2 input values, 6 hidden neurons, 3 output values.
- Training configuration: 15,000 epochs, learning rate 0.8.
- Updated `train.py`, `main.py`, `index.html`, and `README.md` in the main `SHOGO0928/NOVA` repository.
- Reported final training loss: approximately `0.000019`.

### Verified
- Python training produced the expected AND / OR / XOR behavior for all four binary input combinations.
- GitHub Pages web app was opened and tested. Inputs `0,1` and `1,1` returned the expected results.
- During a later model-file check, `data/model.json` was already tracked and had no diff; `__pycache__/` was the only untracked item shown.

## [0.1] — Initial version

### Added
- Built a small neural network from scratch in plain Python.
- Trained the network to learn XOR from two binary inputs using 10,000 epochs.
- Saved the trained model in `data/model.json`.
- Added a command-line runner and a simple browser interface.

### Verified
- The four binary XOR input cases were reported to work successfully.

---

## Versioning and record policy

- `NOVA` is the implementation repository and contains source code and the deployed web app.
- `NOVA-openai` is the development journal.
- Update this changelog whenever an implementation change, experiment, fix, or meaningful project decision is made.
- Update the main `README.md` when the project overview, current status, or next milestone changes.
- Do not mark planned work as completed until it has actually been implemented and tested.

# NOVA-openai — Development Log

This repository is the long-term development record for the NOVA project.

The main implementation lives in [SHOGO0928/NOVA](https://github.com/SHOGO0928/NOVA). The published web app is [NOVA Web](https://shogo0928.github.io/NOVA/).

> **Change history:** See [CHANGELOG.md](./CHANGELOG.md) for version-by-version additions, changes, fixes, experiments, and verification notes.

## Project goal

Build NOVA step by step as a small neural-network project, starting from simple logic learning and gradually moving toward text and conversational capabilities. NOVA is an educational from-scratch project; it is not currently a ChatGPT-scale language model.

## Development history

### NOVA 0.1 — XOR learning

- Implemented a small neural network from scratch in plain Python.
- Trained it to learn XOR from two binary inputs.
- Training used 10,000 epochs.
- The model learned the four XOR cases successfully.
- Saved the trained model as `data/model.json`.
- Added an interactive command-line runner and a simple browser interface.

### NOVA 0.2 — AND / OR / XOR learning

- Expanded the network to accept 2 inputs and produce 3 outputs.
- Architecture used 2 input values, 6 hidden neurons, and 3 output values.
- Outputs represent AND, OR, and XOR.
- Training used 15,000 epochs with a learning rate of 0.8.
- Final reported loss: approximately `0.000019`.
- All four input combinations produced the expected results:

| Input | AND | OR | XOR |
|---|---:|---:|---:|
| 0, 0 | 0 | 0 | 0 |
| 0, 1 | 0 | 1 | 1 |
| 1, 0 | 0 | 1 | 1 |
| 1, 1 | 1 | 1 | 0 |

- Updated `train.py`, `main.py`, `index.html`, and `README.md` in the main NOVA repository.
- Published the updated web interface with GitHub Pages.
- Confirmed that the web app correctly returned the expected AND, OR, and XOR results for inputs `0,1` and `1,1`.

### NOVA 0.3 — First Japanese text-pattern classifier (implementation started)

- Added `text_features.py` with a fixed Japanese character vocabulary and a character-presence encoder.
- Added a tiny nine-example dataset with three labels: あいさつ, 感謝, and 別れ.
- Updated `train.py` for a 38-character input vector, 12 hidden neurons, and 3 output labels.
- Updated `main.py` to accept short Japanese text and display the predicted category and scores.
- Updated `index.html` to provide a text input interface using the same vocabulary and neural-network inference.
- Preserved the trained NOVA 0.2 model as `data/model_0_2.json` before changing the active model format.
- **Verification still pending:** the user needs to pull the changes, train the 0.3 model, and test the Python and web versions.

This is character-pattern classification, not general Japanese understanding or a conversational language model.

## Current status — 2026-12-26

- Current implementation work: **NOVA 0.3 (training and runtime verification pending)**.
- Previous verified version: **NOVA 0.2**.
- Main implementation repository: https://github.com/SHOGO0928/NOVA
- Web app: https://shogo0928.github.io/NOVA/
- Development history and changelog are maintained in this repository.

## Next steps

1. In Codespaces, run `git pull --rebase origin main`.
2. Run `python train.py` and check the training example classifications.
3. Run `python main.py` and try `こんにちは`, `ありがとう`, and `またね`.
4. Check the GitHub Pages web app after the new model has been committed and deployed.
5. Record the actual test results and any fixes here.

## Working principles

- Prefer small, testable steps over trying to build a full conversational AI at once.
- Explain concepts and commands in beginner-friendly Japanese.
- Keep source code and the live web app in the main `NOVA` repository.
- Use this `NOVA-openai` repository as the chronological project journal.
- Maintain both this overview and the [changelog](./CHANGELOG.md) as the project evolves.

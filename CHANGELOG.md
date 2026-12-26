# NOVA-openai — Changelog

All notable NOVA project changes are recorded here in reverse chronological order. Dates are based on the development notes available at the time this file was created.

## [0.3] — 2026-12-26 (Python training and CLI verified)

### Added
- Added `text_features.py` with a fixed Japanese character vocabulary and a binary character-presence encoder.
- Added nine short training phrases across three categories: あいさつ, 感謝, and 別れ.
- Added a text-classification training configuration with 23 input features, 12 hidden neurons, and 3 output classes.
- Added a Japanese text input experience to the browser UI.
- Preserved the NOVA 0.2 trained model in `data/model_0_2.json`.

### Changed
- Reworked `train.py` to train the text-pattern classifier.
- Reworked `main.py` to accept text and show the predicted category with scores.
- Reworked `index.html` to encode text and run the trained network in the browser.
- Updated the main NOVA README to describe version 0.3.

### Verified
- User successfully ran `git pull --rebase origin main` in Codespaces; the update completed with a fast-forward.
- User ran `python train.py` successfully and received the training example checks.
- Reported training-check scores included: `こんにちは` 0.9976, `おはよう` 0.9946, `ありがとう` 0.9980, `ありがと` 0.9966, and `どうも` 0.9950.
- The `こんばんは` training-check line showed 0.4900, but the separate CLI test returned `あいさつ` with score 0.9969. Keep this discrepancy as a follow-up investigation rather than treating it as a failed inference.
- User ran `python main.py` and confirmed these results:
  - `こんにちは` → あいさつ (0.9976)
  - `こんばんは` → あいさつ (0.9969)
  - `ありがとう` → 感謝 (0.9980)
- Confirmed the trained model was committed and pushed to the main repository (`d52a072`); its JSON dimensions are 23 inputs, 12 hidden neurons, and 3 outputs.
- The direct GitHub Pages model URL returned valid JSON, but the app still showed its generic loading-failure message.
- Updated `index.html` in commit `9ef04f6` to request the model without using the browser cache and to display the actual fetch/parse/dimension error. Browser re-test is pending.

### Notes
- This version is a limited character-pattern classifier, not general language understanding.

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

# NOVA-openai — Changelog

All notable NOVA project changes are recorded here in reverse chronological order.

## [0.4] — 2026-12-26 (initial implementation; tests pending)

### Added
- Added `word_features.py` with a fixed 12-word Japanese vocabulary.
- Added longest-match tokenization for known words in Japanese text without requiring spaces.
- Added a 12-feature binary word-presence encoder.
- Added three training categories: 食べ物, 動物, and 乗り物.
- Added `train_words.py` to train a separate word-category model.
- Added `main_words.py` for interactive command-line classification.
- The 0.4 model is saved separately as `data/model_0_4.json`, preserving the 0.3 model.

### Implementation commits
- `word_features.py`: `9411db5`
- `train_words.py`: `9fd61ff`
- `main_words.py`: `4f2cb4e`

### Verification status
- Source files were successfully committed to the main NOVA repository.
- Training, model saving, CLI inference, multi-word tokenization, and unknown-word handling still require testing in Codespaces.
- Do not mark NOVA 0.4 complete until those tests have been run and their results recorded.

### Limitations
- The tokenizer only recognizes entries in a small fixed vocabulary; it is not a general Japanese tokenizer.
- The classifier learns a few word-to-category patterns. It does not understand arbitrary word meanings or generate conversation.

## [0.3] — 2026-12-26 (Python, CLI, and browser loading verified)

### Added
- Added `text_features.py` with a fixed Japanese character vocabulary and a binary character-presence encoder.
- Added nine short training phrases across three categories: あいさつ, 感謝, and 別れ.
- Added a text-classification network with 23 input features, 12 hidden neurons, and 3 output classes.
- Added a Japanese text input experience to the browser UI.
- Preserved the NOVA 0.2 trained model in `data/model_0_2.json`.

### Changed
- Reworked `train.py`, `main.py`, and `index.html` for short Japanese text-pattern classification.
- Updated the browser model fetch in commit `9ef04f6` to bypass cached responses and show loading errors.

### Verified
- User successfully trained the model with `python train.py` and ran `python main.py`.
- CLI examples included `こんにちは` → あいさつ, `こんばんは` → あいさつ, and `ありがとう` → 感謝.
- The trained model was pushed to the main repository in commit `d52a072`; its dimensions were 23 inputs, 12 hidden neurons, and 3 outputs.
- The direct GitHub Pages model URL returned valid JSON.
- After the browser loading fix, the user confirmed that the NOVA 0.3 model loaded successfully in the web app.

### Notes
- This version is a limited character-pattern classifier, not general language understanding.

## [0.2] — 2026-12-26

### Added
- Expanded the neural network from 2 inputs / 1 output to 2 inputs / 3 outputs.
- Added three learned logic tasks: AND, OR, and XOR.
- Added a browser interface that displays the three output scores.

### Changed
- Network architecture: 2 input values, 6 hidden neurons, 3 output values.
- Training configuration: 15,000 epochs, learning rate 0.8.
- Updated `train.py`, `main.py`, `index.html`, and `README.md` in the main NOVA repository.
- Reported final training loss: approximately `0.000019`.

### Verified
- Python training produced the expected AND / OR / XOR behavior for all four input combinations.
- GitHub Pages web app returned expected results for tested inputs.

## [0.1] — Initial version

### Added
- Built a small neural network from scratch in plain Python.
- Trained the network to learn XOR from two binary inputs using 10,000 epochs.
- Saved the trained model and added a command-line runner and a simple browser interface.

### Verified
- The four binary XOR input cases were reported to work successfully.

---

## Versioning and record policy

- `NOVA` is the implementation repository and contains source code and the deployed web app.
- `NOVA-openai` is the development journal.
- Update this changelog whenever an implementation change, experiment, fix, or meaningful project decision is made.
- Update the main `README.md` when the project overview, current status, or next milestone changes.
- Do not mark planned work as completed until it has actually been implemented and tested.

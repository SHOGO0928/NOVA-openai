# NOVA-openai — Development Log

This repository is the long-term development record for the NOVA project.

The main implementation lives in [SHOGO0928/NOVA](https://github.com/SHOGO0928/NOVA). The published web app is [NOVA Web](https://shogo0928.github.io/NOVA/).

> **Change history:** See [CHANGELOG.md](./CHANGELOG.md) for version-by-version additions, changes, fixes, experiments, and verification notes.

## Project goal

Build NOVA step by step as a small neural-network project, starting from simple logic learning and gradually moving toward text and conversational capabilities. NOVA is an educational from-scratch project; it is not currently a ChatGPT-scale language model.

## Development history

### NOVA 0.1 — XOR learning

- Implemented a small neural network from scratch in plain Python.
- Trained it to learn XOR from two binary inputs using 10,000 epochs.
- Confirmed all four XOR cases.
- Added a command-line runner and a simple browser interface.

### NOVA 0.2 — AND / OR / XOR learning

- Expanded the network to 2 inputs, 6 hidden neurons, and 3 outputs.
- Learned AND, OR, and XOR with 15,000 epochs and learning rate 0.8.
- Reported final loss of approximately `0.000019`.
- Confirmed all four truth-table combinations in Python and the browser.

### NOVA 0.3 — Japanese character-pattern classifier

- Added a fixed 23-character vocabulary and a character-presence encoder.
- Added nine short examples across あいさつ, 感謝, and 別れ.
- Trained a 23-input, 12-hidden-neuron, 3-output model.
- Preserved the 0.2 model as `data/model_0_2.json`.
- User confirmed Python training and CLI inference.
- The training-check score for `こんばんは` once differed from a separate CLI result; this remains a minor item to investigate.
- The trained model was pushed in commit `d52a072`.
- Updated browser model loading in commit `9ef04f6` to bypass cached responses and expose loading errors.
- **User subsequently confirmed that the browser model loaded successfully.** NOVA 0.3 is therefore verified in Python training, CLI inference, and the browser model-loading path.

This version remains a small character-pattern classifier, not general Japanese understanding or a conversational language model.

### NOVA 0.4 — Word-level category experiment (implementation added; testing pending)

- Added `word_features.py` with a fixed 12-word Japanese vocabulary.
- Added a simple longest-match tokenizer so known words can be detected even when Japanese text has no spaces.
- Encodes known-word presence as a 12-feature vector.
- Added three categories: 食べ物, 動物, and 乗り物.
- Added `train_words.py` to train a separate model at `data/model_0_4.json`.
- Added `main_words.py` for command-line inference.
- Kept the 0.3 files and `data/model.json` separate and unchanged.
- Implementation commits:
  - `word_features.py`: `9411db5`
  - `train_words.py`: `9fd61ff`
  - `main_words.py`: `4f2cb4e`
- Training and inference have **not yet been confirmed by the user**. The next step is to pull the updates in Codespaces, train the model, and test known and unknown words.

The 0.4 tokenizer is a deliberately small fixed-vocabulary experiment, not a general-purpose Japanese morphological analyzer.

## Current status — 2026-12-26

- **0.3:** Python training, CLI inference, and browser model loading confirmed.
- **0.4:** Initial word-level implementation committed; Codespaces training and inference tests pending.
- Main implementation repository: https://github.com/SHOGO0928/NOVA
- Web app: https://shogo0928.github.io/NOVA/
- Development history and changelog are maintained in this repository.

## Next steps

1. In Codespaces, run `git pull --rebase origin main`.
2. Run `python train_words.py` and check that all 12 training examples are classified correctly.
3. Run `python main_words.py` and test `りんご`, `ねこ`, `でんしゃ`, and a combined input such as `りんごねこ`.
4. Test an unknown word and confirm NOVA reports that it does not know it.
5. Record the actual results before marking 0.4 complete.

## Working principles

- Prefer small, testable steps over trying to build a full conversational AI at once.
- Explain concepts and commands in beginner-friendly Japanese.
- Keep source code and the live web app in the main `NOVA` repository.
- Use this `NOVA-openai` repository as the chronological project journal.
- Maintain both this overview and the [changelog](./CHANGELOG.md) as the project evolves.

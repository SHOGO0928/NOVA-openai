## NOVA 1.8 — Web Search Preview (implementation committed; live network test pending)

- Recorded the NOVA 1.8 web-search preview from `SHOGO0928/NOVA`.
- Added `web_search.py` using Python's standard library to query DuckDuckGo's HTML search page and extract titles, snippets, and source URLs.
- Added `main_chat_18.py`: `検索して：キーワード` displays up to five results; ordinary chat reuses the NOVA 1.7 character generator when its trained model file is available.
- Added `test_web_search_18.py` for offline result parsing, redirect URL handling, duplicate/invalid URL filtering, and result limits.
- Verification commands: `python -m unittest test_web_search_18.py`, then `python main_chat_18.py`.
- Offline parser tests are included but have not yet been run in the user's Codespace. Live web access also remains to be tested there.
- Important limitation: this is search-result retrieval and display, not reliable semantic synthesis or fact-checking by NOVA's small character model. Treat snippets and pages as untrusted external information and inspect sources.
- Main repository commits: adapter `6010ac37ae1029e54585560a9b167505c17dd2ac`, runner `237c44019f054f151162d2d94140f669c4d8e38a`, tests `e2e331a1297f6800b1b77fa47bccd7263d0438c2`, parser fix `bf27ef03eefd825eb358255911319b3c6b2cd649`, README `9f25a3297c6d388479262f67978d775ca61ce151`.

## NOVA 1.7 — Multi-task generation experiment committed (2026-12-30; user tests pending)

- Recorded the NOVA 1.7 implementation from the main `SHOGO0928/NOVA` repository.
- Added `dialogue_corpus_17.py` with 40 Japanese examples spanning conversation, short writing, summarization, idea generation, and simple questions.
- Added `train_chat_17.py` with context size 24, hidden size 48, 25 epochs, and separate output `data/model_1_7.json`.
- Added `main_chat_17.py` for interactive generation and `test_chat_17.py` for corpus coverage, prompt construction, reply extraction, and training/generation smoke tests.
- Main repository implementation commits: corpus `c196a14a5d6e39c6a536631a74548cd1ad6b1fb8`, trainer `da29a8de6ccc78840d039728018423486c347c0a`, runner `fead92acfa94ba5232b190b126fa0c855cd0f6aa`, tests `6709749744b58dbce184ba43ce3bad466027b71b`, README `c60f7266a4e625f6db3d33f270f49314fbdfd48c`.
- Verification commands: `git pull --rebase origin main`, `python -m unittest test_chat_17.py`, `python train_chat_17.py`, then `python main_chat_17.py`.
- User-side tests and training have not yet been run/confirmed. NOVA 1.7 remains a small character-level model trained on 40 examples; it is a multi-task generation experiment, not reliable general-purpose semantic understanding.

## NOVA 1.6 — Dialogue-style chat prototype committed (2026-12-27; user tests pending)

- Added a separate 40-example Japanese dialogue corpus in `dialogue_corpus_16.py`.
- Added `train_chat_16.py` using context size 6, hidden size 24, and 12 epochs; output is `data/model_1_6.json`.
- Added `main_chat_16.py` for a turn-based terminal chat loop and `test_chat_16.py` for basic automated checks.
- User-side test execution and training have not yet been confirmed.
- This is a first chat-shaped interface over a small character-level model, not general conversational understanding. Earlier turns are not yet incorporated into the model's conditioning.

## NOVA 1.5 — User runtime verification and sampling experiment (2026-12-27)

- User confirmed that `python -m unittest test_neural_text_15.py` completed successfully, then trained the 1.5 model and launched interactive generation.
- The model uses the 190-sentence corpus, context size 6, hidden size 48, and saves to `data/model_1_5.json`.
- At temperature 0.75, the user supplied four readable samples:
  - `こんにちは` → `こんにちは！今日はいい天気だね。`
  - `ねこ` → `ねこは窓辺から外の景色を見ている。`
  - `今日は` → `今日は昨日より少し先まで進められた。`
  - `プログラミング` → `プログラミングを少しずつ学んでいこう。`
- The user then experimented with temperature 1.0 and 1.2 using the same greeting seed. At 1.2, three samples included two distinct readable greetings and one garbled continuation:
  - `こんにちは！今日はいい天気だね。`
  - `こんにちは。新しいことを勉強したよ。`
  - `こんにちは！今日はいいこ気ごくつもう一度動かして確認する。`
- This small sample suggests that temperature 1.2 increases variation but can reduce text stability. It does not establish a general quality improvement; temperature changes sampling, not the model's learned knowledge.
- The earlier 1.4 vs 1.5 comparison was informal and not controlled. Avoid treating it as a definitive benchmark.

## NOVA 1.5 — User verification and temperature experiment (2026-12-27)

- User confirmed that the NOVA 1.5 test suite, training, and interactive generator ran successfully.
- Sample outputs were readable for `こんにちは`, `ねこ`, `今日は`, and `プログラミング` (see the implementation repository README for the exact examples).
- Sampling experiment: at temperature 1.2, repeated `こんにちは` prompts produced two different readable replies and one malformed sentence. This suggests some output variation, with a quality trade-off in this tiny sample.
- Temperature affects sampling probabilities; it does not add semantic understanding or guarantee natural Japanese.

## NOVA 1.5 — Expanded-context generation (user runtime verification completed, 2026-12-27)

- Added `neural_text_corpus_15.py`: the existing 150-sentence corpus plus 40 new Japanese examples, for 190 sentences.
- Added `train_text_15.py` with context size 6, hidden size 48, 30 epochs, and output `data/model_1_5.json`.
- Added `main_generate_15.py` with top-k=8, immediate-repeat penalty 0.5, and trigram-repeat penalty 0.7.
- Added `test_neural_text_15.py` covering corpus size, six-character context, normalized probabilities, training, save/load, and generation.
- Main repository commits: corpus `ed2950a`, trainer `b8400e6`, runner `149afa4`, tests `d1dd4c5`.
- Verification commands: `git pull --rebase origin main`, `python -m unittest test_neural_text_15.py`, `python train_text_15.py`, and `python main_generate_15.py`.
- User-side tests and training are pending. More context and a larger hidden layer are experimental changes, not guarantees of coherent text or semantic understanding.

### NOVA 1.2 — Immediate-repeat-aware generation (implementation committed; user tests pending)

- Added an optional immediate-repeat penalty to `CharacterNeuralGenerator.generate()`. When enabled, it lowers the probability of emitting the exact same character as the previous character and renormalizes probabilities.
- The parameter defaults to 1.0, so existing 1.0 and 1.1 runners retain their previous behavior.
- Added `train_text_12.py` (100-sentence corpus, context size 4, hidden size 32, 25 epochs; saves `data/model_1_2.json`), `main_generate_12.py`, and `test_neural_text_12.py`.
- Main repository commits: model `283db71`, training `eb1d9c1`, runner `29ebcb7`, tests `8c304fd`.
- User-side tests and training are pending. This is a small sampling adjustment, not a grammar model or semantic-understanding feature.

### NOVA 1.1 — Expanded-context neural generator (user verification completed, 2026-12-26)

- User ran `python -m unittest test_neural_text_11.py`; all 3 tests passed (`Ran 3 tests in 0.005s`, `OK`).
- Training completed on 100 sentences with a 290-character vocabulary, context size 4, 24 hidden units, and 20 epochs.
- Loss decreased from 4.9651 to 0.6675; model saved as `data/model_1_1.json`.
- User tested four prompts:
  - `こんに` → `こんにちは！今日も一日おつかれさい。`
  - `ねこ` → `ねこはとてもかわいいね。`
  - `今日は` → `今日は昨日より少し先まで進められた。`
  - `プログラミング` → `プログラミングは試しながら善えると安そかね。`
- The samples show that the generator can produce readable continuations, but some character sequences remain incorrect. They do not demonstrate general Japanese understanding.

### NOVA 1.1 — Expanded-context neural generator (implementation committed; runtime tests pending)

- Added `neural_text_corpus.py` with 40 additional Japanese sentences, bringing the training corpus to 100 sentences.
- Added `train_text_11.py` using a four-character context and 24 hidden units; it saves a separate model to `data/model_1_1.json`, preserving the 1.0 model.
- Added `main_generate_11.py` and `test_neural_text_11.py`.
- Verification commands: `python -m unittest test_neural_text_11.py`, `python train_text_11.py`, and `python main_generate_11.py`.
- Implementation commits: corpus `42a311f`, training `3163b53`, runner `9d06758`, tests `9c5f1da`.
- User-side runtime tests and training are pending. A larger corpus/context is only an experiment and does not guarantee coherent Japanese.

### NOVA 1.0 — Runtime verification completed (2026-12-26)

- User ran `python -m unittest test_neural_text_10.py`; all 4 tests passed (`Ran 4 tests in 0.002s`, `OK`).
- User trained the model on 60 sentences with a 214-character vocabulary for 25 epochs.
- Training loss decreased from 4.9045 at epoch 1 to 0.8463 at epoch 25.
- The model was saved to `data/model_1_0.json`.
- Interactive generation was confirmed with these user-provided samples:
  - `こんにちは` → `こんにちは元気に出発しよう。`
  - `ねこ` → `ねこが窓の外を眺めていことを心その調子で進めるといい天気だよ。`
  - `今日は` → `今日はどんなことを勉強したよ。`
- The neural generator is now runtime-tested. Outputs can still be awkward or incoherent; these three prompts are only a small qualitative sample and do not demonstrate general language understanding.

### NOVA 1.0 — User verification completed (2026-12-26)\n\n- `python -m unittest test_neural_text_10.py`: all 4 tests passed (`Ran 4 tests in 0.002s`, `OK`).\n- `python train_text_10.py`: training completed on 60 sentences and a 214-character vocabulary over 25 epochs. Loss decreased from 4.9045 to 0.8463; model saved as `data/model_1_0.json`.\n- `python main_generate_10.py`: user tested `こんにちは`, `ねこ`, and `今日は`. The model generated continuations; some were readable and some were awkward, as expected for a tiny character-level model.\n- These checks confirm basic operation and a few samples, not general Japanese comprehension.\n\n

### NOVA 1.0 — First neural text-generation experiment (implementation committed; testing pending)

- Added `neural_text_model.py`, a from-scratch one-hidden-layer character model. It receives the previous two characters and predicts a probability distribution over the next character using softmax.
- Training uses cross-entropy loss and backpropagation. The model is independent of the Markov generator introduced in 0.9.
- Added `train_text_10.py` to train on the existing small Japanese example corpus and save `data/model_1_0.json`.
- Added `main_generate_10.py` for interactive generation and `test_neural_text_10.py` for basic model checks.
- Main repository commits: model `f02fc98` (input/target ID correction `0edaea6`), training script `979b5f4`, interactive runner `c8348b4`, tests `aaeda66` (ID-alignment updates `63ddd4e`, `d3d8fb0`).
- User-side unit tests, model training, and generated sample checks are pending. Do not mark 1.0 complete until those are run.
- This is a small educational neural language-model experiment, not a Transformer or a general-purpose conversational AI. Its tiny corpus and context window limit output quality.


#### NOVA 0.9.2 — Verification completed

- User ran `python -m unittest test_text_generator.py`; all 6 unit tests passed (`Ran 6 tests ... OK`).
- The user also supplied four interactive generation samples for `ねこ`, `学校`, `プログラミング`, and `今日は`; all four produced readable continuations.
- In particular, `プログラミング` now continues with a sentence instead of returning only the starting phrase.
- This confirms the current test suite and a small set of sample prompts, not broad Japanese comprehension or general conversational ability.
# NOVA-openai — Development Log

This repository is the long-term development record for the NOVA project.

The main implementation lives in [SHOGO0928/NOVA](https://github.com/SHOGO0928/NOVA). The published web app is [NOVA Web](https://shogo0928.github.io/NOVA/).

> **Change history:** See [CHANGELOG.md](./CHANGELOG.md) for version-by-version additions, changes, fixes, experiments, and verification notes.

## Project goal

Build NOVA step by step as a small neural-network project, starting from simple logic learning and gradually moving toward text and conversational capabilities. NOVA is an educational from-scratch project; it is not currently a ChatGPT-scale language model.

## Development history

## NOVA 1.2 — User verification completed (2026-12-26)

- User reported all 4 tests in `test_neural_text_12.py` passing.
- Training completed on 100 sentences with a 290-character vocabulary, context size 4, and hidden size 32.
- Loss decreased from 4.9945 (epoch 1) to 0.5249 (epoch 25); model saved to `data/model_1_2.json`.
- User tested `こんに`, `ねこ`, `今日は`, and `プログラミング`. Several continuations were readable, while the cat sample contained character errors.
- Repeat penalty discourages immediate identical-character repeats only; it does not add grammar or semantic understanding.

## NOVA 1.3 — Longer-repeat-aware generation (implementation committed; user tests pending)

- Added a 150-sentence corpus in `neural_text_corpus_13.py`.
- Added optional n-gram repetition penalty to the shared character generator. NOVA 1.3 combines it with the existing immediate-character penalty.
- Added `train_text_13.py` (context size 4, hidden size 40, 25 epochs), `main_generate_13.py`, and `test_neural_text_13.py`.
- The new model saves separately to `data/model_1_3.json`; earlier model files are preserved.
- Run: `git pull --rebase origin main`, `python -m unittest test_neural_text_13.py`, `python train_text_13.py`, then `python main_generate_13.py`.
- Source commits: model `934b8ea`, corpus `4bcf89c`, training `c4c8d2a`, runner `b39bfb0`, tests `bad5791`.
- User-side tests and training are pending. Repetition penalties change sampling probabilities; they do not guarantee better grammar or meaning.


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
- Updated browser model loading in commit `9ef04f6`.
- User confirmed the browser model loaded successfully.

This version remains a small character-pattern classifier, not general Japanese understanding or a conversational language model.

### NOVA 0.4 — Word-level category experiment

- Added `word_features.py` with a fixed 12-word Japanese vocabulary and a longest-match tokenizer.
- Added categories 食べ物, 動物, and 乗り物.
- Added separate training and CLI files.
- User ran the training and CLI successfully.
- User-tested single-word results:
  - `ねこ` → 動物 (0.9961)
  - `りんご` → 食べ物 (0.9953)
  - `でんしゃ` → 乗り物 (0.9958)
- A combined input `りんごねこ` produced high scores for both 食べ物 (0.8290) and 動物 (0.7854), but the old CLI still selected only one top category. This exposed the need for multi-label output.
- The tokenizer's detected-word display for `ねこ` appeared as `12 Z` in the user's pasted terminal output; the source uses Japanese token strings, so this display should be checked if it persists.

### NOVA 0.5 — Short-text word-count classifier (multi-label tests verified)

- Added `sentence_features.py`, which converts recognized words into a count vector capped at 3 per word.
- Added `train_sentences.py`, training on all combinations-with-replacement of 1, 2, and 3 known words (454 examples) with multi-hot category targets.
- Added `main_sentences.py` for short-text inference.
- Saves the new model as `data/model_0_5.json`, preserving the 0.4 and 0.4.1 models.
- Main repository commits:
  - `sentence_features.py`: `48067f0`
  - `train_sentences.py`: `2562946`
  - `main_sentences.py`: `9618844`
  - `README.md`: `0e347bd`
- User ran `python main_sentences.py` and confirmed these initial inference results:
  - `ねこでんしゃ` → 動物+乗り物 (0.9996, 0.9994)
  - `りんご` → 食べ物 (1.0000)
  - `ねこ` → 動物 (0.9999; the pasted detected-token text appeared garbled, so the display should be checked if it persists)
  - `でんしゃ` → 乗り物 (0.9999)
  - `パンバナナ` (pasted as `パンナナ`) → 食べ物 (1.0000), with both intended words apparently detected
- User also verified the three-category input `りんごねこでんしゃ`:
  - Detected: `りんご`, `ねこ`, `でんしゃ`.
  - All three categories activated: 食べ物 0.9977, 動物 0.9986, 乗り物 0.9968.
- Limitation: this is a bag-of-words-style classifier. It recognizes only the fixed vocabulary and ignores word order, particles, and punctuation; it does not understand grammar or full sentence meaning.

### NOVA 0.4.1 — Multi-label word-category improvement (verified)

- Updated `train_words.py` to train on all 12 single-word examples and all 66 two-word combinations.
- Uses multi-hot targets, allowing multiple categories to be active for a combined input.
- Updated `main_words.py` to show all categories with scores at or above 0.5 instead of always selecting only one.
- Saves the new model as `data/model_0_4_1.json`, preserving the earlier 0.4 model.
- Commits:
  - training update: `b350ce5`
  - multi-label runner update: `22ae602`
  - model path syntax fix: `718912b`
- User successfully trained and tested the new model in Codespaces.
- Verified single-word results:
  - `りんご` → 食べ物 (1.0000)
  - `ねこ` → 動物 (1.0000)
  - `でんしゃ` → 乗り物 (1.0000)
- Verified multi-word result:
  - `りんごねこ` tokenized into `りんご` and `ねこ`.
  - Output categories: 食べ物+動物.
  - Scores: 食べ物 0.9978, 動物 0.9981, 乗り物 0.0000.

The tokenizer still recognizes only its fixed vocabulary. This experiment does not yet provide general Japanese language understanding.

### NOVA 0.6 — Japanese phrase-pattern experiment (six user tests passed)

- Added `phrase_features.py` with 12 known noun features, 6 selected verb features (`いる`, `食べる`, `乗る`, `好き`, `鳴く`, `走る`), and 3 particle features (`が`, `を`, `に`).
- Added `train_phrases.py` with 36 examples: 12 noun-only examples and two simple phrase templates per noun, based on its category.
- Added `main_phrases.py` for interactive inference.
- Saves the model separately as `data/model_0_6.json`; 0.5 and earlier model files are not overwritten.
- Main repository commits: `phrase_features.py` (`1653515`), `train_phrases.py` (`933b766`), and `main_phrases.py` (`325c515`).
- User trained and tested the model. All six prepared sample phrases were classified correctly:
  - `ねこがいる` → 動物 (0.9993)
  - `りんごを食べる` → 食べ物 (0.9998)
  - `でんしゃにのる` → 乗り物 (0.9861)
  - `いぬがなく` → 動物 (0.9954)
  - `くるまが走る` → 乗り物 (0.9995)
  - `パンが好き` → 食べ物 (0.9989)
- Prepared test result: 6/6 correct (100%).
- Important limitation: this uses fixed known nouns and selected verb/particle string features. It is a phrase-pattern classifier, not a general Japanese parser or semantic language model.

### NOVA 0.7 — Response selection prototype (three user tests passed)

- Added `main_chat.py` in the main NOVA repository (commit `d2bfd96`).
- Loads the existing NOVA 0.3 character-pattern model in `data/model.json`.
- Uses its predicted category (あいさつ, 感謝, or 別れ) to select one of several prepared Japanese replies.
- Includes a confidence threshold and a fallback when the prediction is uncertain.
- This is a response-selection prototype, not open-ended text generation or general question answering.
- User tested three prepared inputs successfully: `こんにちは` → あいさつ (0.9976), `ありがとう` → 感謝 (0.9980), and `さようなら` → 別れ (0.9962). Each produced a reply from the expected category.
- Prepared CLI test result: 3/3 correct.

### NOVA 0.8 — Context-aware conversation prototype (conversation flow user-tested)

- Added `main_chat_08.py` in the main NOVA repository (commit `1dc170a`).
- Added `test_chat_08.py` with basic unit tests (commit `8f47d97`).
- Keeps up to 10 user/NOVA exchanges in temporary memory during one run.
- Uses conversation state for a simple follow-up sequence: greeting → “元気？” → a simple status reply.
- Adds `/history` to display the current session and `/reset` to clear it.
- Uses the existing NOVA 0.3 classifier for the three known categories; follow-up handling uses explicit small rules.
- History is not saved after quitting. This is not general conversational understanding or persistent chat storage.
- User confirmed the greeting → status question → status reply flow. The /history and /reset commands and unit tests still need separate verification.

Run:
```bash
git pull --rebase origin main
python main_chat_08.py
python -m unittest test_chat_08.py
```

## Current status — 2026-12-26

- **0.3:** Python training, CLI inference, and browser model loading confirmed.
- **0.4:** Training and single-word classification confirmed by user; mixed-category limitation identified.
- **0.4.1:** Multi-label training and display verified by the user, including successful `りんごねこ` → 食べ物+動物 classification.
- **0.5:** Short-text multi-label inference verified, including `ねこでんしゃ` → 動物+乗り物 and `りんごねこでんしゃ` → 食べ物+動物+乗り物 (all three scores above 0.996).\n- **0.6:** Phrase-pattern model trained; all six prepared user tests passed (6/6).
- **0.7:** Response-selection prototype tested by the user; all three prepared CLI tests passed (3/3).
- **0.8:** Context-aware conversation prototype; greeting → status question → status reply flow confirmed by user. `/history`, `/reset`, and unit tests remain to be checked.
- Main implementation repository: https://github.com/SHOGO0928/NOVA
- Web app: https://shogo0928.github.io/NOVA/
- Development history and changelog are maintained in this repository.

## Next steps

1. Run the NOVA 0.8 program and its unit tests in Codespaces.
2. Verify the greeting → follow-up → status sequence and `/history` / `/reset` commands.
3. If tests pass, decide whether the next step should save conversation history between program runs.

## Working principles

- Prefer small, testable steps over trying to build a full conversational AI at once.
- Explain concepts and commands in beginner-friendly Japanese.
- Keep source code and the live web app in the main `NOVA` repository.
- Use this `NOVA-openai` repository as the chronological project journal.
- Maintain both this overview and the [changelog](./CHANGELOG.md) as the project evolves.


### NOVA 0.9 — Character Markov text-generation experiment (4 unit tests passed)

- Added `text_generator.py` to the main NOVA repository. It builds a character-level Markov transition table from a small built-in Japanese sample corpus.
- Added `main_generate_09.py` for interactive generation from an optional starting phrase.
- Added `test_text_generator.py` with basic tests for seed preservation, output length, random starts, and zero-length output.
- Main repository commits:
  - `text_generator.py`: `7ccf785`
  - `main_generate_09.py`: `a09eee6`
  - `test_text_generator.py`: `39c4c07`
- This is a small statistical baseline, not a neural language model or semantic understanding system. Outputs may be awkward or nonsensical. The user ran `python -m unittest test_text_generator.py`; all 4 unit tests passed. Interactive generation has launched, but a useful Japanese generation sample is not yet confirmed.


### NOVA 0.9.1 — Expanded Japanese Markov corpus (implementation committed; testing pending)

- Expanded the built-in corpus in `text_generator.py` from 15 to 50 short Japanese sentences.
- Added varied examples about greetings, everyday life, school, programming, animals, food, seasons, and learning.
- Kept the character-level Markov algorithm unchanged; this increases the sample material but does not add semantic understanding.
- Main repository commit: `0ebe3ed`.
- Runtime generation and regression tests for 0.9.1 are pending.


### NOVA 0.9.2 — Variable-order Markov generation (6 unit tests passed)

- Updated the character generator to learn next-character transitions at context lengths 1 through 3.
- Generation now searches from the longest available context down to shorter contexts when needed, rather than stopping after a failed two-character lookup.
- Expanded the Japanese sample corpus with additional school, programming, and daily-life examples, including continuations for the user's `プログラミング` test prompt.
- Updated the interactive runner's version label and added unit tests for context backoff and the programming prompt.
- Main repository commits: generator `31bf683`, runner `71fd28a`, tests `be29def`, and a follow-up test-fixture correction.
- The user ran `python -m unittest test_text_generator.py`; all 6 tests passed (`Ran 6 tests ... OK`). This is still character-level statistical generation, not semantic understanding; more natural output is not guaranteed.


#### NOVA 0.9.2 — Interactive sample check

The user ran the interactive generator and checked four starting phrases:
- `ねこ` → `ねこが窓の外を眺めていたの？`
- `学校` → `学校で勉強したよ。また明日話そうね！`
- `プログラミング` → `プログラミングは試しながら覚えるといいね。`
- `今日は` → `今日は少し疲れたかな？`

All four produced continuations that were readable in these samples. In particular, the programming prompt now continued instead of returning only the input. This is limited sample evidence, not proof of general language understanding. The user subsequently ran `python -m unittest test_text_generator.py`; all 6 tests passed (`Ran 6 tests ... OK`).


## NOVA 1.3 — User verification completed (2026-12-26)

- User completed training and successfully launched `main_generate_13.py`; the 1.3 model loaded.
- User supplied four interactive samples:
  - `こんにちは` → `こんにちは！今日も何をしていて気持ちがいい。`
  - `ねこ` → `ねこが窓の外を眺めていた。`
  - `今日は` → `今日は何をしていたの`
  - `プログラミン` → `プログラミングを少しずつ改善していこう。`
- These are promising readable examples from a small sample, not evidence of general language understanding.

## NOVA 1.4 — Top-k sampling (implementation committed; user tests pending)

- Added optional top-k sampling to the shared character generator. Only the k most likely next-character choices remain eligible for sampling.
- Added `main_generate_14.py`, reusing the already-trained `data/model_1_3.json` model with top-k=8 and the existing repetition penalties.
- Added `test_neural_text_14.py` for top-k filtering, normalization, validation, and generation.
- No retraining is required for 1.4. User-side tests and interactive samples are pending.
- This is a decoding change, not a new language-understanding capability.

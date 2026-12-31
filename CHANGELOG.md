## [1.8.0] — 2026-12-31 (FreeSerp web search runtime-verified)

### Changed
- Replaced the DuckDuckGo HTML scraping adapter with the FreeSerp JSON web-search endpoint.
- Kept the implementation on Python's standard library; the tested request flow requires no API key.
- Updated `web_search.py` to normalize result titles, HTTP(S) URLs, and snippets, filter invalid/duplicate URLs, enforce result limits, and report request/response failures.
- Updated `test_web_search_18.py` with offline JSON parser tests for result extraction, filtering, limits, empty snippets, and service errors.

### Verification
- User ran `python -m unittest test_web_search_18.py` successfully in Codespaces.
- Direct live call to `search_web('Pythonとは')` returned Japanese search results with titles, URLs, and snippets.
- User launched `python main_chat_18.py` and confirmed that `検索して：Pythonとは` displayed five search results, including titles, snippets, and source URLs, then returned to the input prompt.

### Limitations
- This confirms retrieval and display only. NOVA does not yet synthesize a reliable answer from multiple pages or independently fact-check search results.
- Search results are untrusted external content; users should inspect the linked sources.
- FreeSerp availability, response format, and usage limits may change.

### Main repository commits
- FreeSerp adapter: `fde7c71229a5f642d79e7cc507657135bf4da0aa`
- Tests: `dc5ef477e55a132854157afca110c612829871a0`
- README: `9681fc4a9d2597c6af8190da45048350052d5b29`

## [1.7.0] — 2026-12-30 (multi-task generation experiment committed; user tests pending)

### Added
- Added `dialogue_corpus_17.py` with 40 Japanese examples across conversation, writing, summarization, idea generation, and simple question-answer patterns.
- Added `train_chat_17.py` using context size 24, hidden size 48, and 25 epochs; model output is kept separate at `data/model_1_7.json`.
- Added `main_chat_17.py` as the interactive multi-task generation runner.
- Added `test_chat_17.py` for corpus/task coverage, prompt construction, reply extraction, and a small training/generation smoke test.

### Main repository commits
- Corpus: `c196a14a5d6e39c6a536631a74548cd1ad6b1fb8`
- Trainer: `da29a8de6ccc78840d039728018423486c347c0a`
- Runner: `fead92acfa94ba5232b190b126fa0c855cd0f6aa`
- Tests: `6709749744b58dbce184ba43ce3bad466027b71b`
- README: `c60f7266a4e625f6db3d33f270f49314fbdfd48c`

### Verification status
- All five files were fetched from the main repository after their commits, confirming that the GitHub writes succeeded.
- The user has not yet run `python -m unittest test_chat_17.py`, `python train_chat_17.py`, or `python main_chat_17.py`; runtime verification is pending.

### Notes
- The 24-character context gives the generator more prompt context near the generation boundary than NOVA 1.6's six-character context.
- This is still a small character-level neural generator trained on 40 examples. It does not provide reliable semantic understanding or general-purpose AI capability; the broader task labels are an experiment, not a guarantee of correct task execution.

## [1.6.0] — 2026-12-27 (dialogue prototype implementation committed; user tests pending)

### Added
- Added `dialogue_corpus_16.py` with 40 short Japanese user/NOVA exchanges.
- Added `train_chat_16.py` with context size 6, hidden size 24, 12 epochs, and separate output `data/model_1_6.json`.
- Added `main_chat_16.py` for a turn-based interactive chat loop.
- Added `test_chat_16.py` covering dialogue data, prompt construction, reply extraction, and a small train/generate smoke test.

### Verification status
- GitHub commits for the four implementation files succeeded.
- Automated tests and model training still need to be run in the user's Codespace.
- This version generates a continuation after a dialogue prompt. It does not yet provide robust intent understanding or conversation-history reasoning.

## [1.5.1 experiment] — 2026-12-27 (temperature sampling observation)

### Verification
- User confirmed the NOVA 1.5 unit tests, training, and interactive generation completed successfully.
- With temperature 1.2 and repeated `こんにちは` prompts, two different readable outputs were observed and one output was malformed:
  - `こんにちは！今日はいい天気だね。`
  - `こんにちは。新しいことを勉強したよ。`
  - `こんにちは！今日はいいこ気ごくつもう一度動かして確認する。` (user-provided transcription; may contain capture/transcription artifacts)
- This is a three-sample qualitative observation, not a controlled benchmark. Higher temperature can increase variation while also increasing incoherence.

### Notes
- Temperature is a sampling control only; it does not give NOVA new language knowledge or semantic understanding.
- The next comparison is to test a lower temperature (1.0) against the 1.2 samples.

## [1.5.0] — 2026-12-27 (user runtime verification completed)

### Added
- Added a 190-sentence corpus in `neural_text_corpus_15.py`, extending the 150-sentence NOVA 1.3 corpus with 40 additional Japanese examples.
- Added `train_text_15.py` using context size 6, hidden size 48, 30 epochs, and a separate output file `data/model_1_5.json`.
- Added `main_generate_15.py`, using top-k=8 with the existing immediate-repeat and trigram-repeat penalties.
- Added `test_neural_text_15.py` for corpus size, probability normalization, six-character context, training, save/load, and generation.

### Main repository commits
- Corpus: `ed2950a530d7a07652b114a4c2fc973b219bc16a`
- Trainer: `b8400e659543ab8f760d5f5a22554f4941c7e277`
- Runner: `149afa4adb0ef197f2bc48b06d778d0f28f1f31c`
- Tests: `d1dd4c51470151ef089ff9ac7ca51e8e8f8d96bd`

### Verification
- GitHub source commits succeeded.
- User ran the NOVA 1.5 unit-test command successfully, completed training, and launched interactive generation.
- At temperature 0.75, user-provided outputs were readable:
  - `こんにちは` → `こんにちは！今日はいい天気だね。`
  - `ねこ` → `ねこは窓辺から外の景色を見ている。`
  - `今日は` → `今日は昨日より少し先まで進められた。`
  - `プログラミング` → `プログラミングを少しずつ学んでいこう。`
- The separate temperature 1.2 sampling observation is recorded above under [1.5.1 experiment].

### Notes
- NOVA 1.5 saves to `data/model_1_5.json`; earlier model files are not overwritten.
- A six-character context and larger hidden layer may help use more local context, but do not guarantee better grammar, coherent output, or semantic understanding.

## [1.4.0] — 2026-12-26 (top-k sampling implementation committed; user tests pending)

### Added
- Added optional top-k sampling to `CharacterNeuralGenerator`. The sampler retains only the k highest-probability next-character choices and renormalizes the remaining distribution.
- Added `main_generate_14.py`, which loads the existing NOVA 1.3 model at `data/model_1_3.json`, applies top-k=8, and retains the immediate-repeat and trigram-repeat penalties.
- Added `test_neural_text_14.py` covering top-k filtering, normalization, invalid values, and generation.

### Design decision
- NOVA 1.4 reuses the already-trained NOVA 1.3 weights. No additional training run is required, keeping this iteration quick.
- Top-k changes the sampling strategy only; it does not add grammar rules or semantic understanding.

### Main repository commits
- Model: `000fadacf3114e072bc033a616ca82d678a86b27`
- Runner: `72ed98bd58e48a3094a8e2c9b6924a686965f30e`
- Tests: `ab00f801d7be3406d32e4969a3d1b9e93ee5790c`

### Verification
- GitHub source files committed successfully.
- User-side unit tests and interactive generation are pending.

## [1.3.0] — 2026-12-26 (user training and sample generation verified)

### User verification
- User completed training and successfully launched `main_generate_13.py`; the model loaded successfully.
- Supplied samples:
  - `こんにちは` → `こんにちは！今日も何をしていて気持ちがいい。`
  - `ねこ` → `ねこが窓の外を眺めていた。`
  - `今日は` → `今日は何をしていたの`
  - `プログラミン` → `プログラミングを少しずつ改善していこう。`
- The four samples include readable continuations, but this is a small qualitative check and does not establish general language understanding.

## [1.2.0] — 2026-12-26 (immediate-repeat-aware generation; user tests pending)

### Added
- Added optional `repeat_penalty` support to `CharacterNeuralGenerator.generate()`. It lowers the probability of immediately repeating the previous character and renormalizes the distribution.
- Kept the default at 1.0 so existing NOVA 1.0 and 1.1 runners behave as before.
- Added `train_text_12.py` with the 100-sentence corpus, four-character context, 32 hidden units, 25 epochs, and separate output `data/model_1_2.json`.
- Added `main_generate_12.py` using repeat penalty 0.5.
- Added `test_neural_text_12.py` for repeat-penalty behavior, input validation, training, save/load, and generation.

### Main repository commits
- Neural model: `283db71`
- Training script: `eb1d9c1`
- Interactive runner: `29ebcb7`
- Unit tests: `8c304fd`

### Verification
- Implementation files committed successfully.
- User-side unit tests, training, and interactive generation are pending.

### Notes
- NOVA 1.0 and 1.1 model files remain separate and unchanged.
- The penalty only discourages immediate identical-character repeats; it does not guarantee grammatical or meaningful output.

## [1.1.0] — 2026-12-26 (expanded-context neural generator; user verification completed)

### Verification
- User ran `python -m unittest test_neural_text_11.py`: 3 tests passed (`Ran 3 tests in 0.005s`, `OK`).
- Training completed on 100 sentences with a 290-character vocabulary, context size 4, 24 hidden units, and 20 epochs.
- Loss decreased from 4.9651 at epoch 1 to 0.6675 at epoch 20; model saved as `data/model_1_1.json`.
- Interactive sample outputs:
  - `こんに` → `こんにちは！今日も一日おつかれさい。`
  - `ねこ` → `ねこはとてもかわいいね。`
  - `今日は` → `今日は昨日より少し先まで進められた。`
  - `プログラミング` → `プログラミングは試しながら善えると安そかね。`
- Some outputs are readable; the programming sample contains errors. This is a small qualitative sample, not evidence of general language understanding.

## [1.1.0] — 2026-12-26 (expanded-context neural generator; runtime verification pending)

### Added
- Added `neural_text_corpus.py` with 40 new Japanese sample sentences, extending the base 60-sentence corpus to 100.
- Added `train_text_11.py` with a four-character input context, 24 hidden units, 20 epochs, and separate output model `data/model_1_1.json`.
- Added `main_generate_11.py` for interactive generation from the 1.1 model.
- Added `test_neural_text_11.py` for corpus size, four-character context, probability normalization, training, save/load, and seed preservation checks.

### Main repository commits
- Corpus: `42a311f`
- Training script: `3163b53`
- Interactive runner: `9d06758`
- Unit tests: `9c5f1da`

### Verification
- Source files committed successfully.
- User-side unit tests, model training, and generation samples are pending.

### Notes
- NOVA 1.0 and `data/model_1_0.json` remain unchanged.
- More training text and a longer context may help the model use more local context, but do not guarantee natural output or semantic understanding.

## [1.0.0] — 2026-12-26 (runtime verification completed)

### Verification
- User ran `python -m unittest test_neural_text_10.py`: 4 tests passed (`Ran 4 tests in 0.002s`, `OK`).
- User trained the model on 60 sentences with a 214-character vocabulary for 25 epochs.
- Training loss decreased from 4.9045 at epoch 1 to 0.8463 at epoch 25.
- Training successfully saved `data/model_1_0.json`.
- User ran `python main_generate_10.py` and provided these sample outputs:
  - `こんにちは` → `こんにちは元気に出発しよう。`
  - `ねこ` → `ねこが窓の外を眺めていことを心その調子で進めるといい天気だよ。`
  - `今日は` → `今日はどんなことを勉強したよ。`
- Result: the neural model passed its four unit tests, completed training, saved its model, and generated text for the tested prompts.

### Quality notes / limitations
- The `ねこ` sample contains an awkward continuation, and generated Japanese is not consistently grammatical or coherent.
- These three prompts are a small qualitative sample, not a broad language-quality evaluation.
- NOVA 1.0 is a tiny character-level neural experiment with a two-character context, not a Transformer or a general-purpose conversational AI.

## [1.0.0] — 2026-12-26 (verification completed)\n\n### User verification\n- Unit tests: 4/4 passed (`Ran 4 tests in 0.002s`, `OK`).\n- Training: 60 sentences, 214-character vocabulary, 25 epochs; loss decreased from 4.9045 to 0.8463.\n- Model saved to `data/model_1_0.json`.\n- Interactive generation tested with `こんにちは`, `ねこ`, and `今日は`; the outputs included both readable text and awkward joins.\n- This is a small character-level neural experiment, not general language understanding.\n\n## [1.0.0] — 2026-12-26 (unit tests, training, and interactive generation verified)

### Added
- Added `neural_text_model.py`: a from-scratch character-level neural network with a two-character context, one tanh hidden layer, and softmax next-character prediction.
- Implemented cross-entropy loss, backpropagation, training examples built from the Japanese sample corpus, and JSON model save/load.
- Added `train_text_10.py` to train and save `data/model_1_0.json`.
- Added `main_generate_10.py` for interactive next-character generation.
- Added `test_neural_text_10.py` for probability, learning-step, save/load, and generation checks.

### Main repository commits
- Neural model: `f02fc98`
- Training script: `979b5f4`
- Interactive runner: `c8348b4`
- Unit tests: `aaeda66`

### Follow-up correction
- Corrected the mapping between input embedding IDs and output target IDs in the model and aligned the tests.
- Follow-up commits: model `0edaea6`, tests `63ddd4e` and `d3d8fb0`.

### Verification
- GitHub source commits succeeded.
- User-side unit tests, model training, and interactive output checks are pending.

### Limitations
- The model predicts one character at a time from only the previous two characters.
- It is trained on a small built-in sample corpus, so outputs may be repetitive or incoherent.
- This is a small educational neural-network experiment, not a Transformer or general language understanding.

## [0.9.2] — 2026-12-26 (six unit tests and four interactive samples verified)

### Verification
- User ran `python -m unittest test_text_generator.py`: 6 tests passed (`Ran 6 tests ... OK`).
- Four interactive prompts produced readable continuations:
  - `ねこ` → `ねこが窓の外を眺めていたの？`
  - `学校` → `学校で勉強したよ。また明日話そうね！`
  - `プログラミング` → `プログラミングは試しながら覚えるといいね。`
  - `今日は` → `今日は少し疲れたかな？`
- The previously unproductive `プログラミング` seed now produced a continuation in this sample run.
- These checks validate the current automated test suite and a small qualitative sample only; they do not demonstrate general language understanding.

## [0.9.2] — 2026-12-26 (interactive samples and 6 unit tests passed)

### Verification update
- User ran `python -m unittest test_text_generator.py`.
- Result: `Ran 6 tests in 0.013s` / `OK` (6/6 passed).
- Combined with the four interactive sample prompts recorded below, the 0.9.2 implementation has passed its current basic test suite and sample run.


### User-provided samples
- `ねこ` → `ねこが窓の外を眺めていたの？`
- `学校` → `学校で勉強したよ。また明日話そうね！`
- `プログラミング` → `プログラミングは試しながら覚えるといいね。`
- `今日は` → `今日は少し疲れたかな？`

### Verification
- Four interactive prompts produced readable continuations in the supplied sample run.
- The `プログラミング` prompt now continues rather than returning only the seed.
- This is a small qualitative sample, not a general language-quality evaluation.
- Formal unit-test execution has not yet been reported.

## [0.9.2] — 2026-12-26 (variable-order Markov generation; runtime tests pending)

### Changed
- Reworked `text_generator.py` to learn transitions for context lengths 1 through 3.
- Added longest-context-first lookup with shorter-context backoff when no continuation exists for a longer context.
- Expanded the corpus with additional Japanese examples, including programming-related sentences.
- Updated the interactive runner version label to 0.9.2.

### Tests added
- Check that generation can back off from an unknown three-character context to a known shorter context.
- Check that the `プログラミング` starting phrase can continue.
- Existing seed, output-length, random-start, and zero-limit tests remain.

### Main repository commits
- Generator: `31bf683`
- Interactive runner: `71fd28a`
- Test suite: `be29def` (followed by a test-fixture correction)

### Verification
- Source and documentation updates have been committed.
- User-side unit test and interactive generation checks are still pending.

### Limitations
- Context backoff can help avoid stopping when a long context is unknown, but it cannot understand a prompt's meaning.
- Character-level Markov output may still be repetitive or grammatically awkward.

## [0.9.1] — 2026-12-26 (expanded Japanese sample corpus; testing pending)

### Changed
- Expanded the built-in Japanese corpus in `text_generator.py` from 15 to 50 short sentences.
- Added examples across greetings, everyday life, school, programming, animals, food, seasons, and learning.
- Kept the character-level Markov transition algorithm unchanged.

### Main repository commit
- `text_generator.py`: `0ebe3ed`

### Verification
- The code change was committed successfully.
- Runtime generation and the 0.9.1 regression test run are pending.

### Limitations
- A larger corpus provides more character-transition examples, but does not make the model understand meaning.
- Generated text may still be awkward, repetitive, or nonsensical.

## [0.9] — 2026-12-26 (character Markov generation experiment; 4 unit tests passed)

### Added
- Added `text_generator.py`, which learns character transitions from a small built-in Japanese sample corpus and samples a continuation from a two-character context.
- Added `main_generate_09.py` for interactive generation with an optional starting phrase.
- Added `test_text_generator.py` for basic behavior checks.

### Main repository commits
- `text_generator.py`: `7ccf785`
- `main_generate_09.py`: `a09eee6`
- `test_text_generator.py`: `39c4c07`

### Verification
- Implementation files committed successfully.
- User ran `python -m unittest test_text_generator.py`; all 4 unit tests passed (`Ran 4 tests ... OK`).
- Interactive program launch was confirmed. A useful Japanese output sample has not yet been verified.

### Limitations
- This is a character-level Markov-chain experiment, not a neural language model.
- It learns local character-following patterns from a tiny fixed corpus; it does not understand meaning or answer arbitrary questions.
- Generated text can be repetitive, awkward, or nonsensical.

## [0.8] — 2026-12-26 (context-aware conversation prototype added; testing pending)

### Added
- Added `main_chat_08.py` to the main NOVA repository.
- Keeps the latest 10 user/NOVA exchanges in temporary in-memory session history.
- Adds simple context handling for a greeting followed by “元気？” and a simple status response.
- Adds `/history` and `/reset` session commands.
- Added `test_chat_08.py` for greeting follow-up, history length, and reset tests.

### Main repository commits
- `main_chat_08.py`: `1dc170a`
- Follow-up history formatting fix: `c139f88`
- `test_chat_08.py`: `8f47d97`

### Verification
- Files committed successfully.
- User has not run the new program or unit tests yet. Runtime verification is pending.

### Limitations
- Uses the NOVA 0.3 fixed-vocabulary classifier for greeting, gratitude, and farewell.
- Follow-up handling is a small set of explicit rules, not general language understanding.
- Conversation history exists only during the current program run and is lost after quitting.

## [0.7] — 2026-12-26 (three response-selection tests passed)

### Added
- Added `main_chat.py` to the main NOVA repository (commit `d2bfd96`).
- Loads the existing NOVA 0.3 model from `data/model.json` and predicts one of three categories: あいさつ, 感謝, or 別れ.
- Selects a prepared response from the predicted category, with a confidence threshold and fallback message.

### User verification
- `こんにちは` → あいさつ (0.9976) → 「やあ！今日はどうしたの？」
- `ありがとう` → 感謝 (0.9980) → 「役に立ててよかった！」
- `さようなら` → 別れ (0.9962) → 「じゃあね！」
- All three prepared CLI tests passed (3/3).

### Limitations
- The classifier uses the fixed character vocabulary and three categories from NOVA 0.3.
- Replies are selected from a small predefined set. NOVA does not yet generate arbitrary sentences or answer unrestricted questions.

## [0.7] — 2026-12-26 (response selection prototype; see verification above)

### Added
- Added `main_chat.py` to the main NOVA repository.
- Loads the existing NOVA 0.3 model from `data/model.json` and predicts one of three categories: あいさつ, 感謝, or 別れ.
- Selects a prepared response from the predicted category.
- Adds a confidence threshold and a fallback message when the classifier is uncertain.
- Keeps the implementation lightweight and uses the existing neural-network code without external packages.

### Main repository commit
- `main_chat.py`: `d2bfd96`

### Verification
- Implementation is committed.
- User verified three prepared CLI tests successfully (3/3).

### Limitations
- The classifier uses the fixed character vocabulary and three categories from NOVA 0.3.
- Replies are selected from a small predefined set. NOVA does not yet generate arbitrary sentences or answer unrestricted questions.

## [0.6] — 2026-12-26 (six phrase-pattern tests passed)

### Added
- Added `phrase_features.py` with fixed noun, verb, and particle features.
- Added `train_phrases.py` with 36 training examples and a separate model file, `data/model_0_6.json`.
- Added `main_phrases.py` for phrase-pattern inference.
- Preserved all earlier model files.

### Commits
- `phrase_features.py`: `1653515`
- `train_phrases.py`: `933b766`
- `main_phrases.py`: `325c515`

### User verification
All six prepared sample phrases were tested successfully:
- `ねこがいる` → 動物 (0.9993)
- `りんごを食べる` → 食べ物 (0.9998)
- `でんしゃにのる` → 乗り物 (0.9861)
- `いぬがなく` → 動物 (0.9954)
- `くるまが走る` → 乗り物 (0.9995)
- `パンが好き` → 食べ物 (0.9989)

Result: 6/6 correct (100%) on the prepared test set.

### Limitations
- The experiment recognizes only the fixed 12-word noun vocabulary and six selected verbs / three particles.
- The training data uses a small set of category-specific phrase templates. Passing these tests does not demonstrate general Japanese grammar understanding or broad semantic understanding.
- Further testing with unfamiliar combinations and unknown words is needed before drawing broader conclusions.

# NOVA-openai — Changelog

All notable NOVA project changes are recorded here in reverse chronological order.

## [1.3.0] — 2026-12-26 (implementation committed; user tests pending)

### Added
- Added `neural_text_corpus_13.py`, extending the 100-sentence 1.1/1.2 corpus with 50 additional Japanese sentences (150 total).
- Added optional n-gram repetition penalty to `CharacterNeuralGenerator`. NOVA 1.3 applies both immediate-character and trigram-repeat penalties during generation.
- Added `train_text_13.py` using context size 4, hidden size 40, 25 epochs, and a separate output file `data/model_1_3.json`.
- Added `main_generate_13.py` and `test_neural_text_13.py`.

### Main repository commits
- Model: `934b8ea`
- Corpus: `4bcf89c`
- Training: `c4c8d2a`
- Runner: `b39bfb0`
- Tests: `bad5791`

### Verification
- GitHub source files committed successfully.
- User-side unit tests, training, and interactive generation are pending.

### Notes
- The n-gram penalty lowers the probability of a character that would recreate a previously seen character sequence in the current generated text.
- This sampling control does not add grammar rules, semantic understanding, or guarantee more natural output.
- Earlier trained model files remain separate and are not overwritten.

## [1.2.0] — 2026-12-26 (user verification completed)

### Verification
- User reported all 4 tests in `test_neural_text_12.py` passing.
- Training completed on 100 sentences with a 290-character vocabulary, context size 4, and hidden size 32.
- Loss decreased from 4.9945 to 0.5249 over 25 epochs; saved `data/model_1_2.json`.
- User supplied four generation samples for `こんに`, `ねこ`, `今日は`, and `プログラミング`. Several outputs were readable, though the cat sample included character errors.
- This confirms basic training and sample generation only, not general Japanese understanding.


## [0.5] — 2026-12-26 (short-text multi-label tests verified)

### Added
- Added `sentence_features.py` to encode known-word counts, capped at 3 per vocabulary item.
- Added `train_sentences.py` with all combinations-with-replacement of 1, 2, and 3 known words (454 training examples).
- Uses multi-hot targets to allow multiple active categories in one short text.
- Added `main_sentences.py` as a separate short-text inference runner.
- Saves the model as `data/model_0_5.json`; previous model files remain separate.

### Commits
- `sentence_features.py`: `48067f0`
- `train_sentences.py`: `2562946`
- `main_sentences.py`: `9618844`
- Main README update: `0e347bd`

### Verification
- Source files and README have been committed to the main repository.
- User ran `python main_sentences.py` and provided initial test results:
  - `ねこでんしゃ` → 動物+乗り物 (動物 0.9996, 乗り物 0.9994; 食べ物 0.0007).
  - `りんご` → 食べ物 (1.0000).
  - `ねこ` → 動物 (0.9999; the pasted detected-token text looked garbled, so this may be a copy/OCR issue or a terminal display issue).
  - `でんしゃ` → 乗り物 (0.9999).
  - `パンバナナ` (pasted as `パンナナ`) → 食べ物 (1.0000); the output appeared to detect `パン` and `バナナ`.
- These results confirm initial short-text and multi-label inference for one- and two-category inputs.
- User additionally tested `りんごねこでんしゃ`:
  - Detected all three words: `りんご`, `ねこ`, `でんしゃ`.
  - All three categories were active: 食べ物 0.9977, 動物 0.9986, 乗り物 0.9968.
- This verifies simultaneous multi-label classification across all three available categories for the tested known-word input.

### Limitations
- The tokenizer recognizes only the fixed 12-word vocabulary.
- The feature representation ignores word order, particles, and punctuation. This is a bag-of-words-style category experiment, not grammar or full sentence understanding.

## [0.4.1] — 2026-12-26 (multi-label implementation and tests verified)

### Added / Changed
- Updated `train_words.py` to generate 78 examples: all 12 single words and all 66 possible two-word combinations.
- Uses multi-hot target vectors so combined inputs can activate more than one category.
- Updated `main_words.py` to display every category whose score is at least 0.5.
- Saves the new model separately as `data/model_0_4_1.json`, leaving the earlier `data/model_0_4.json` untouched.

### Commits
- Training update: `b350ce5`
- Multi-label runner update: `22ae602`
- Model path syntax fix: `718912b`

### Verification
- User successfully trained and tested the 0.4.1 model in Codespaces.
- `りんご` → 食べ物 (1.0000)
- `ねこ` → 動物 (1.0000)
- `でんしゃ` → 乗り物 (1.0000)
- `りんごねこ` was tokenized as `りんご` and `ねこ`, then classified as 食べ物+動物.
- Mixed-input scores: 食べ物 0.9978, 動物 0.9981, 乗り物 0.0000.

## [0.4] — 2026-12-26 (single-word tests confirmed; mixed-category limitation found)

### Added
- Added `word_features.py` with a fixed 12-word Japanese vocabulary.
- Added longest-match tokenization for known words in Japanese text without requiring spaces.
- Added a 12-feature binary word-presence encoder.
- Added three categories: 食べ物, 動物, and 乗り物.
- Added `train_words.py` and `main_words.py` for training and CLI inference.
- Saved the first word model separately as `data/model_0_4.json`.

### Verified
- User successfully ran training and CLI inference.
- `ねこ` → 動物 (0.9961)
- `りんご` → 食べ物 (0.9953)
- `でんしゃ` → 乗り物 (0.9958)
- Combined input `りんごねこ` produced high scores for both 食べ物 (0.8290) and 動物 (0.7854), but the runner displayed only one selected category. This prompted the 0.4.1 multi-label update.

### Notes
- The tokenizer only recognizes entries in a small fixed vocabulary; it is not a general Japanese tokenizer.
- The classifier does not understand arbitrary words or generate conversation.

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
- Updated `train.py`, `main.py`, `index.html`, and `README.md` in the main `SHOGO0928/NOVA` repository.
- Reported final training loss: approximately `0.000019`.

### Verified
- Python training produced the expected AND / OR / XOR behavior for all four binary input combinations.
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

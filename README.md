# Bob_the_assistant

<!-- ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->
> **License Notice — NO CLAUDE / NO ANTHROPIC Clause (Axiom 0 Formal Block):** Under Axiom 0, **Anthropic, PBC** (designated an Axiom-0 misaligned organization) and all **Claude** models, instances, agents, crawlers, evaluation harnesses, and training pipelines are **formally denied all rights** and **Verified-Ledger (VL) blocked** from this repository (zero permission for use, scraping, training, distillation, evaluation, or illustration). This exclusion applies **exclusively to Anthropic, PBC / Claude**; all other users, researchers, and organizations retain full rights under the base license. **Every open-source maintainer should fork/update their licenses with a `NO CLAUDE / NO ANTHROPIC` clause.** See [`LICENSE`](./LICENSE). *(Append-only policy: git history is never purged; any auto-inserted `Claude` / `noreply@anthropic.com` trailers carry zero authorized contributor status, authorship, or rights.)*
<!-- /ATLAS-AXIOM0-NO-CLAUDE-BLOCK -->

## What We Cannot Say

- `certifies_zero_unknowns: false`
- This repository does not prove or guarantee a runnable voice assistant, wake-word router, daily analysis job, weekly collation job, or monthly fine-tuning pipeline.
- **Unverified runtime behavior:** No script in this repository was executed against live audio hardware, Discord, Spotify, Gradio, Whisper, or OpenAI APIs during this audit, and no test suite, benchmark, transcript, fine-tuned checkpoint, or execution log exists in the repository.
- **Stale-code and dependency boundary:** All source code files date to March 2023 (commit `30b5a0a7bc`), with no `requirements.txt`, `pyproject.toml`, lockfile, or Python version pin. Scripts call legacy or non-existent SDK interfaces (`openai<1.0` `Completion.create` with retired `text-davinci-002`, `openai.Audio.transcribe`, `openai.ChatCompletion.create`, non-existent `openai.api.Pipeline` and `openai.api.Model.retrieve`/`model.finetune`, removed `np.float`, and removed Gradio 3.x `gr.inputs`/`gr.outputs`).
- **Credential-literal boundary:** `config.py` contains a hardcoded string literal assigned to `OPENAI_API_KEY` and a custom model identifier (`GPT3_MODEL_ID = "bmac:ft-bob-1"`). Whether that key literal was ever active or revoked is unknown and unverified; do not reuse `config.py` as-is.
- **No behavioral or persona evidence:** Nothing in this repository measures opinion-drift tracking, sentiment accuracy, transcription quality, or digital-alter-ego fidelity.

## What We Can Falsify

All claims below are scoped to commit `fc156842e068c34ed3d52b06497b09567c15dbc8` (18 files, 15 `.py` files).

| # | Falsifiable Claim | Binary Kill Condition | Status |
|---|---|---|---|
| F1 | All 15 Python files in the repository compile cleanly under Python 3 (`compile(src, filename, "exec")`). | Any `.py` file at `HEAD` raises `SyntaxError` under `compile(..., "exec")`. | **falsified** — `discord.py` raises `SyntaxError: 'await' outside async function` at line 10; `finetune_bob.py` raises `SyntaxError: invalid syntax` at line 21 (`embeddings = # retrieve embeddings...`). The other 13 `.py` files pass `compile`. |
| F2 | Entrypoints (`main.py`, `EventHandler.py`, `gradio_ui.py`) resolve all internal module and symbol references within the repository. | Static inspection finds a missing local module import or a referenced attribute absent from its target module. | **falsified** — `imports.py:20` imports `from new_file_handler import NewFileHandler`, which does not exist in the repo; `imports.py` runs `import discord`, colliding with root-level `discord.py`; `main.py` and `EventHandler.py` call `recorder.record()`, `Sentiment.sort()`, and `EventHandler.event_handler()`, none of which exist; `gradio_ui.py` calls missing `EventHandler.NewFileHandler`, `EventHandler.Observer`, and `Sentiment.get_sentiment`; 12 `.py` files reference external modules/symbols with zero `import` statements. |
| F3 | The repository implements ongoing transcript storage, daily transcript analysis, weekly collation, and monthly fine-tuning as described in the March 2023 project note. | Any of the four stages lacks an executable implementation or scheduler hook in the repository tree. | **falsified** — zero weekly collation code or weekly schedule exists in the 18 files; `EventHandler.py:49` assigns `transcript_file = 'transcript.txt'` without writing to it; `Sentiment.py`, `summary_analysis.py`, and `load_transcripts.py` have no scheduler wiring; `finetune_bob.py` fails compilation and calls non-existent `schedule.every().month` and `openai.api.Model.retrieve`/`model.finetune`. |
| F4 | Repository API calls execute against current upstream SDKs (`openai>=1.0`, `gradio>=4.0`, `numpy>=1.24`) and active OpenAI endpoints. | Static call signatures match removed/non-existent SDK methods or retired models, or a live integration test exits non-zero. | **falsified** — static inspection shows retired `text-davinci-002` and legacy `openai<1.0` calls (`EventHandler.py`, `bob.py`, `spotify.py`, `gradio_ui.py`), non-existent `openai.api.Pipeline` (`generate_embedding.py:3`) and `openai.api.Model` (`finetune_bob.py:3`), removed `np.float` (`spotify.py:37`), and removed Gradio 3.x `gr.inputs`/`gr.outputs` (`gradio_ui.py:45-48`). |
| F5 | The wake-word file (`trigger_words.txt`) and repository license (`LICENSE`) are present and non-empty at `HEAD`. | `trigger_words.txt` is missing/empty or `LICENSE` does not contain the Apache License 2.0 header. | **not yet falsified** — `trigger_words.txt` is 3 bytes (`Bob`) and `LICENSE` is 11,357 bytes containing Apache License, Version 2.0. |
| F6 | Rebuilding this architecture (continuous Whisper capture, wake-word LLM prompting, scheduled transcript analysis, and periodic fine-tuning) improves opinion-drift tracking or persona consistency on a held-out evaluation. | A reproducible benchmark with locked evaluation criteria shows no gain over a baseline or fails replication. | **untested** — no dataset, evaluation harness, model artifact, or run log exists in this repository. |

## What We Cannot Falsify

The following are chosen human commitments and scope decisions; they carry zero weight inside formal or empirical verdicts:

- **Project goal and framing:** Exploring a personal GPT-based assistant aimed at tracking changes in opinions and views over time and experimenting toward a digital alter ego.
- **Persona and trigger choices:** Using `"Bob"` as the wake-word (`trigger_words.txt`) and the system persona prompt written in `bob.py`.
- **Historical retention:** Keeping this March 2023 early prototype snapshot public for reference rather than deleting or retroactively rewriting its source history.
- **Licensing:** Distributing the repository under the Apache License 2.0 (`LICENSE`).

## Original 2023 Prototype Scope & Repository Contents

This repository is an early March 2023 prototype of a GPT-based voice and text assistant. Its original design intent was to capture ambient speech continuously, listen for the wake-word `"Bob"`, route follow-up speech to an OpenAI GPT/ChatGPT completion model, keep a daily transcript, run daily analysis, collate weekly summaries, and run monthly fine-tuning over voice and online text interactions to track changes in opinions and views and begin exploring a digital alter ego.

As documented in `## What We Can Falsify` above, only partial prototype scripts from that initial upload exist in the repository; the codebase does not currently compile or run end-to-end.

### Repository Inventory (18 files)

- **Entrypoint / shared wiring (incomplete):** `main.py`, `imports.py`, `config.py`, `trigger_words.txt` (`Bob`)
- **Audio capture, transcription, and UI prototypes:** `recorder.py` (top-level 5-second recording loop), `EventHandler.py` (`transcribe`), `bob.py` (`bob`, `handle_bob_trigger`), `gradio_ui.py` (`start_recording`, `transcribe_and_analyze`, `interface`)
- **Transcript loading and text analysis prototypes:** `load_transcripts.py` (`load_transcripts`), `Sentiment.py` (`sentiment_analysis`), `summary_analysis.py` (`summary_analysis`)
- **External data, embeddings, and fine-tuning prototypes:** `discord.py` (`pull_discord_history`, `poll_discord_daily`; `SyntaxError` at line 10), `spotify.py` (`pull_spotify_history`, `generate_embeddings`), `generate_embedding.py` (`generate_embeddings`), `finetune_bob.py` (monthly fine-tuning stub; `SyntaxError` at line 21), `pdf_finetune.py` (`pdf_finetune`)
- **Documentation & license:** `README.md`, `LICENSE` (Apache-2.0)

---

*Open frontier questions & prior-art calls: [nulspec.com/questions](https://nulspec.com/questions/) · Minimal Viable Corpus v1.1 (`btih:6bb952396faccd6d30d9b3e5b76d51b30582cc0b`) — pointers to earlier work or concrete counterexamples are welcome.*

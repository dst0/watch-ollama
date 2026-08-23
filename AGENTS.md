# Repository Guidelines

## Project Structure & Module Organization

`scripts/` contains the runtime tools: `watch-ollama` is the curses TUI, `ollama_watcher.py` tails `/var/log/ollama.log` into a readable log, and helper scripts manage setup, GPU backend switching, updates, reports, stats, and Modelfile creation. `systemd/` contains the `ollama-watcher.service` template. `tests/` contains Python unit tests, currently focused on log sanitization and TUI rendering helpers. Root-level `install.sh` and `uninstall.sh` manage the installed copy under `~/.ollama-watch-tool/`; `VERSION` tracks the release version.

## Build, Test, and Development Commands

This project is script-based and has no build step.

```bash
python3 -m unittest discover -s tests
```

Runs the full test suite.

```bash
./install.sh
```

Installs scripts, aliases, and the systemd watcher service. The installer may prompt for a clean reinstall and preserves `*.conf` files.

```bash
watch-ollama
setup-ollama 0.0.0.0 11435
switch-gpu [vulkan|rocm|status]
```

Common installed commands for running the TUI, configuring the Ollama host, and switching GPU backends.

## Workflow Guidelines

- **Command Transparency:** Always explain the reason and intent behind a shell command before executing it.

## Completion Workflow

Unless the user explicitly asks for a different flow, finish code changes by running the full test suite, reinstalling with `./install.sh`, committing the scoped change, and pushing it to the current branch. Report any installer prompts, service restarts, or verification failures in the final response.

## Coding Style & Naming Conventions

Use Python 3 and shell scripts consistent with the existing files. Prefer 4-space indentation in Python and clear function names such as `sanitize_render_text` or `parse_ollama_ps`. Keep shell variables uppercase for configuration values, for example `INSTALL_DIR` and `OLLAMA_SERVICE_DIR`. Avoid broad rewrites; this repo favors small, direct fixes to the relevant script.

## Testing Guidelines

Tests use the standard library `unittest` framework. Add tests under `tests/` with names like `test_log_sanitization.py` and methods beginning with `test_`. When changing log parsing, rendering, sanitization, or watcher behavior, add focused tests that cover the exact log shape being fixed. Run `python3 -m unittest discover -s tests` before committing.

## Commit & Pull Request Guidelines

Recent commits use short imperative messages, for example `Fix watch log streaming colors` and `Stabilize telemetry panel height`. Keep commits scoped to one behavior change. Pull requests should describe the user-visible effect, list verification commands, mention any installer or systemd impact, and include screenshots or terminal excerpts for TUI-facing changes when useful.

## Security & Configuration Tips

Do not commit local `*.conf` files or logs. Be careful with scripts that write `/etc/systemd/system/` or restart services; document those effects in PRs. The default project Ollama port is `11435`, not Ollama's built-in `11434`, so preserve that distinction unless intentionally changing deployment behavior.

## Mandatory Learning Log

- Maintain the repository-wide append-only learning collection in `docs/leanings/`.
- Create exactly one Markdown file per learning in the same change whenever work reveals a resolved bug or regression, failed or misleading experiment, unexpected behavior, setup or environment trap, non-obvious constraint, important workaround, or rejected approach with reusable rationale.
- Routine successful work does not need an entry unless it produces a reusable insight.
- Follow the filename convention and exact entry structure documented in `docs/leanings/README.md`. Include the task/context, observation or failure, evidence, approaches tried and their outcomes, root cause, resolution, verification, prevention or follow-up, and the reusable learning.
- Mark uncertainty honestly. If root cause or resolution is incomplete, record the entry as `Partial` or `Open` and state what evidence is still missing.
- Keep learning files append-only by default: do not delete or rewrite older files merely to make the history cleaner. Put later discoveries in a new file that links the earlier learning.
- Exception for confirmed falsehoods: when authoritative evidence proves that an entry itself was fabricated, hallucinated, or factually false, correct or remove the false content so future agents do not reuse it.
- A confirmed-falsehood correction must never be silent. Mark the affected file `Corrected` and add a dated correction note stating what was wrong, the authoritative evidence used, and what was changed. Do not repeat removed sensitive content.
- If the evidence is incomplete or disputed, do not rewrite the original file; add a dated `Partial` or `Open` learning file that links it.
- Link relevant issues, commits, logs, or regression tests when safe and useful.
- Never place credentials, tokens, private keys, customer data, sensitive payloads, or unsanitized production evidence in learning files.

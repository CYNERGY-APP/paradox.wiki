# Usage

This page describes how to create a project and run an analysis in the web UI, based on the [README](https://github.com/CYNERGY-APP/paradox/blob/main/README.md).

## 1. Create a project

In the UI, click **New project** and choose a source.

### Local folder

Type an absolute path, or click the folder button to browse folders on the backend machine, for example `<repo>/examples/simple-agent`. paradox only reads the folder.

If you run with Docker Compose, local folders appear under `/projects` inside the container, so enter the path as it appears there, for example `/projects/simple-agent`.

### Git repository

Enter an `https://` URL and an optional branch. For a private repository, turn on **Private repository** and enter a username and access token. **Test connection** / **Test credentials** runs `git ls-remote` without downloading anything. The backend makes a shallow clone under `PARADOX_REPOS_DIR`.

Git projects need `git` installed on the backend machine. According to the README, the token is encrypted with AES-GCM before it is stored, is never returned by the API, and is never written to the clone's `.git/config`.

On a Git project, the refresh button downloads the repository again. Deleting a Git project also deletes its clone.

## 2. Run the analysis

Click **Run analysis**. Every run is stored as a snapshot in SQLite.

What an analysis does, as described in the README:

1. Reads the Markdown files in the folder (for example `SOUL.md`, `AGENTS.md`, workflows and skills).
2. Splits each file into heading sections and resolves cross-file links and mentions. References to files outside the folder are kept and shown as placeholders in the flow graph.
3. Extracts atomic directives: actor, modality, action, conditions, exceptions and temporal constraints.
4. Finds directives in one file that contradict directives in another file.

## 3. Read the results

The browser shows:

- a **structure graph**,
- a **flow graph** of which file refers to which,
- a **directive graph**,
- a **conflict list**.

In the **Conflicts** view, conflicts are grouped by file pair and both quotes are shown side by side. A selected directive also lists its conflicts in the details panel.

Each conflict has a `kind` (`opposing_modality`, `incompatible_actions`, `temporal_order`, `precedence`), a `verdict` (`conflict` or `possible`), an explanation, a resolution when a precedence rule decides it, and a confidence.

## Choosing how conflicts are detected

The detection mode follows `PARADOX_LLM_PROVIDER`:

- **`heuristic`**: a rule-based check. It can miss contradictions that are worded differently in each file.
- **Any LLM provider**: an LLM judge that compares every pair of files.

See [FAQ](FAQ) if a result is not what you expected.

## API

The backend also exposes a REST API, listed in the [API section of the README](https://github.com/CYNERGY-APP/paradox/blob/main/README.md#api).

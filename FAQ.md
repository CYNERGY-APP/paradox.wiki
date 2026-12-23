# FAQ

Answers are based on the public [README](https://github.com/CYNERGY-APP/paradox/blob/main/README.md) and [CONTRIBUTING.md](https://github.com/CYNERGY-APP/paradox/blob/main/CONTRIBUTING.md).

## What does paradox do?

paradox is a framework-agnostic, neurosymbolic analysis engine for AI agents. It reads an agent's natural-language files, such as `SOUL.md`, `AGENTS.md`, workflows and skills, turns their instructions into structured directives, and builds logic graphs that show contradictions, ambiguities and conflicts between files.

## What is the current status?

The README describes the current stage as an MVP: parsing, graph representation and cross-file conflict detection. Cycle analysis and a formal solver are the next phase. The maintainers will publish the rest of the roadmap.

## How do I run it?

See [Getting Started](Getting-Started). In short, from the repository root:

```bash
make install
cp backend/.env.template backend/.env   # optional
make backend     # http://127.0.0.1:8080
make frontend    # http://localhost:5173
```

You need Go (the version in `backend/go.mod`) and Node 20+. Alternatively, run it with Docker Compose: `docker compose -f paradox.yaml up --build`, then open http://localhost:8081.

## Do I need an API key?

No. The default `heuristic` provider needs no API key and runs the full pipeline offline. To use an LLM provider, set `PARADOX_LLM_PROVIDER` (`anthropic`, `openai` or `deepseek`), `PARADOX_LLM_MODEL` and `AI_PROVIDER_API_KEY` in `backend/.env`. Local OpenAI-compatible servers such as Ollama can be used through `PARADOX_LLM_BASE_URL`.

## Can I analyse a private Git repository?

Yes. When creating a Git project, turn on **Private repository** and enter a username and access token. According to the README, the token is encrypted with AES-GCM before it is stored and is never returned by the API. Never paste a token into an issue or discussion.

## Why didn't paradox flag a contradiction I expected?

With the `heuristic` provider, detection is a rule-based check. It pairs directives with the same action name where one forbids what the other requires, and it misses contradictions that are worded differently in each file. An LLM provider uses an LLM judge that compares directives across every pair of files.

If you think a conflict was missed or wrongly flagged, open an issue with the smallest set of agent Markdown files that shows it, and say which `PARADOX_LLM_PROVIDER` you used.

## How do I report a bug?

Open an issue with the steps to reproduce, what you expected, what happened, and your OS, Go and Node versions. If the bug involves an analysis, attach the smallest set of agent Markdown files that shows it and say which `PARADOX_LLM_PROVIDER` you used. Remove API keys, tokens and anything private before posting.

## How do I suggest a feature?

Open an issue that describes the problem first, then the change you have in mind. For large changes, such as a new analysis stage, a schema change or a new API surface, agree on the approach in the issue before writing code.

## Where can I start contributing?

Small fixes such as typos, docs and obvious bugs can go straight to a pull request. Read [CONTRIBUTING.md](https://github.com/CYNERGY-APP/paradox/blob/main/CONTRIBUTING.md) for setup, coding guidelines and what a pull request should describe. See also [Contributing](Contributing) on this wiki.

## What should my pull request include?

Branch from `main`, keep commits focused with imperative subjects, and open the pull request against `main`. Describe what changed and why, how you tested it, and any change to configuration, the API, the database schema or the directive model. Before opening it, run:

```bash
make vet
(cd backend && gofmt -l .)       # must print nothing
(cd backend && go test ./...)
make build
```

If your change affects analysis results, include the before/after difference on `examples/simple-agent`. A maintainer reviews every pull request; push follow-up commits to the same branch.

## How do I add an LLM provider, extractor or conflict rule?

- **New LLM provider:** implement `llm.Provider` and register it in `llm.New`, reusing the shared extraction schema.
- **New extractor:** implement `extract.Extractor`; its output goes through `extract.Normalize`.
- **New conflict rule:** add it to `internal/conflict` with tests showing at least one pair it catches and one it must not flag.

## I found a security problem.

Please do not post security problems in public issues. Report them privately to the maintainers, for example through **Security → Report a vulnerability** on the repository, with the steps to reproduce and the affected version or commit.

## What license is paradox under?

paradox is licensed under the [Apache License 2.0](https://github.com/CYNERGY-APP/paradox/blob/main/LICENSE). By submitting a contribution, you agree that it is licensed under the same terms.

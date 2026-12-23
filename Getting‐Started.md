# Getting Started

This page follows the [README](https://github.com/CYNERGY-APP/paradox/blob/main/README.md) and [CONTRIBUTING.md](https://github.com/CYNERGY-APP/paradox/blob/main/CONTRIBUTING.md). If anything here differs from those files, the repository files are the source of truth.

## Get the code

```bash
git clone https://github.com/CYNERGY-APP/paradox.git
cd paradox
```

## Option 1: run with make

Requirements:

- Go (the version in `backend/go.mod`; the README says Go 1.26+)
- Node 20+
- `git`, needed for Git-backed projects

From the repository root:

```bash
make install
cp backend/.env.template backend/.env   # optional, never commit it
make backend     # http://127.0.0.1:8080
make frontend    # http://localhost:5173, proxies /api to the backend
```

Run `make backend` and `make frontend` in separate terminals, then open http://localhost:5173.

## Option 2: run with Docker Compose

The repository includes `paradox.yaml`, a Docker Compose file. With Docker and Compose installed, you do not need Go or Node:

```bash
cp backend/.env.template backend/.env
docker compose -f paradox.yaml up --build
```

Then open http://localhost:8081, or the port set in `PARADOX_WEB_PORT`.

How the Compose setup is laid out:

- Only the frontend is published, on `127.0.0.1`. It forwards `/api` to the backend inside the Compose network, and the backend port is not published on the host.
- Data is kept in the `paradox-data` volume.
- Local folders to analyse are mounted read-only into the backend at `/projects`. By default this is the repository's `examples` folder, so `examples/simple-agent` appears as `/projects/simple-agent`.
- To analyse a different folder, set `PARADOX_PROJECTS_DIR` to it before starting Compose, and enter the path as it appears under `/projects` when you create a project.
- The backend image includes `git`, which Git projects need.

`paradox.yaml` reads `backend/.env` through `env_file`, so create that file with the copy step above.

## Choose an extractor

The default `heuristic` provider needs no API key, so the full pipeline runs offline. To use an LLM provider, set `PARADOX_LLM_PROVIDER` (`anthropic`, `openai` or `deepseek`), `PARADOX_LLM_MODEL` and `AI_PROVIDER_API_KEY` in `backend/.env`. Local OpenAI-compatible servers such as Ollama can be used through `PARADOX_LLM_BASE_URL`. See the configuration table in the [README](https://github.com/CYNERGY-APP/paradox/blob/main/README.md#configuration).

## Try the example

`examples/simple-agent` is a small agent configuration with deliberate cross-file conflicts. It is a quick end-to-end check that paradox is working.

Next: [Usage](Usage).

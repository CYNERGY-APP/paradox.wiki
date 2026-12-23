# Contributing

The full guide is [CONTRIBUTING.md](https://github.com/CYNERGY-APP/paradox/blob/main/CONTRIBUTING.md) in the repository. It covers development setup, project layout, coding guidelines for Go and Vue/TypeScript, database migrations, checks to run before opening a pull request, branch and commit conventions, security and licensing. Please read it before contributing.

## Report a bug

Open an [issue](https://github.com/CYNERGY-APP/paradox/issues/new) with:

- the steps to reproduce,
- what you expected,
- what happened,
- your OS, Go and Node versions.

If the bug involves an analysis, attach the smallest set of agent Markdown files that shows it and say which `PARADOX_LLM_PROVIDER` you used. Remove API keys, tokens and anything private before posting.

## Suggest a feature

Open an issue that describes the problem first, then the change you have in mind. For large changes, such as a new analysis stage, a schema change or a new API surface, agree on the approach in the issue before writing code.

## Open a pull request

Small fixes such as typos, docs and obvious bugs can go straight to a pull request. Otherwise:

1. Branch from `main` with a short, descriptive name.
2. Keep each commit focused, with the subject in the imperative mood.
3. Run the checks listed in CONTRIBUTING.md: `make vet`, `(cd backend && gofmt -l .)`, `(cd backend && go test ./...)` and `make build`.
4. Open the pull request against `main` and describe what changed and why, how you tested it, and any change to configuration, the API, the database schema or the directive model.
5. Update the README when you change user-facing behavior, configuration variables, API routes or the directive model.

A maintainer reviews every pull request. Push follow-up commits to the same branch rather than opening a new pull request.

## Security problems

Do not report security problems in public issues. Report them privately to the maintainers, for example through **Security → Report a vulnerability** on the repository.

## License

By submitting a contribution, you agree that it is licensed under the [Apache License 2.0](https://github.com/CYNERGY-APP/paradox/blob/main/LICENSE), as described in section 5 of the license.

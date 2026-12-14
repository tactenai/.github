# Contributing to t10

Thanks for taking the time. t10 is a set of small repositories, one per service, that together run AI agents for a team. This guide applies to every public t10 repository unless that repository has its own `CONTRIBUTING.md`.

## Where to start

- **Try it first.** [t10-quickstart](https://github.com/tactenai/t10-quickstart) runs the platform with Docker Compose in about five minutes, or use the hosted demo linked from its README.
- **Ask or propose in Discussions.** Questions, ideas and "is this a bug?" go to [t10-quickstart Discussions](https://github.com/tactenai/t10-quickstart/discussions).
- **Pick an issue.** Issues labeled [`good first issue`](https://github.com/search?q=org%3Atactenai+label%3A%22good+first+issue%22+state%3Aopen&type=issues) are scoped so you can finish them without knowing the whole platform.
- **Not sure which repo?** Open the issue in t10-quickstart and we'll move it.

## Making a change

Every repository has the same `Makefile` targets:

```bash
make test     # unit tests; needs nothing running
make db-up    # a throwaway Postgres on port 55432 (repos with database tests)
make test-db  # the database tests against it
make ci       # exactly what CI runs on your pull request
```

1. Fork the repository and branch from `main`.
2. Keep the change focused: one fix or feature per pull request.
3. Add or update tests, and update the docs under `docs/` when behavior changes. Every doc there starts with front matter (`title`, `audience`, `kind`, `status`, `summary`); copy it from a neighbor.
4. Run `make ci` and make sure it passes.
5. Open a pull request and describe what changed and why. Link the issue it closes.

Each repository's `AGENTS.md` describes its layout and rules. It is written for coding agents, and it is also the fastest orientation for people.

### Conventions

- Go services use the shared packages in [t10-modkit](https://github.com/tactenai/t10-modkit) (config, Postgres, HTTP JSON, telemetry). A repo keeps a copy of only the modkit packages it imports; don't edit those copies, change t10-modkit instead.
- Never commit build output or binaries. CI rejects them.
- Configuration comes from environment variables, read in one place (`internal/config` in Go services).

## Reporting bugs

Open an issue with the bug template. Say which repository and version (image tag or commit), what you did, what you expected and what happened, with logs if you have them.

**Security problems are not bugs to report in public.** See [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contributions are licensed under the license of the repository you contribute to (Apache License 2.0 for the public t10 repositories).

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).

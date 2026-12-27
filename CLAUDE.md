# CLAUDE.md

Installers and guides for running Hermes free, or nearly free, on Windows, macOS and Linux. It is an early-stage project.

## Where to look

- `installers/`: one script for each platform. `bootstrap/templates/`: the configuration they start from.
- `docs/getting-started.md`: the user's route in. `docs/architecture.md`: how it fits together.
- `docs/maintainer-guide.md`: the review checklist for installers, documents and releases.
- `cloud/`: notes on low-cost hosting.

## Checks

There is no test suite. CI checks the syntax of every shell script and that no `.env` file is committed:

```sh
find . -name "*.sh" -print0 | xargs -0 -n1 bash -n
```

In the pull request, say which platform you tested on.

## Do not

- Commit real credentials or personal configuration.
- Let an installer log a secret, send one anywhere unexpected, or write outside the expected folders.
- Make an installer destructive. It should fail safely and say what it will do.
- Promise that a provider's free access will last.
- Describe a planned feature as if it exists.
- Assume technical knowledge in user guides.

# Contributing to ARENA Python

The general Contribution Guide for all ARENA projects can be found [here](https://docs.arenaxr.org/content/contributing.html).

This document covers **development rules and conventions** specific to this repository. These rules are mandatory for all contributors, including automated/agentic coding tools.

## Development Rules

### 1. MQTT Topics — Always Use the `TOPICS` Constructor

**Never hardcode MQTT topic strings.** All topic paths must be constructed using the local `TOPICS` string constructor for ease of future topics modulation. This enables future topic format refactoring without scattered string updates.

### 2. Dependencies — Pin All Versions

**All `setup.py` package dependencies must use exact, pegged versions** (no `^`, `~`, or `*` ranges). This prevents version drift across environments and ensures reproducible builds for security. Dependencies in `tools/` and `examples/` may use minimum-version constraints (e.g., `>=`) since they are not distributed as part of the package.

**Dependency rollups.** Title a PR that updates dependencies the software ships with, such as a monthly rollup, `fix(deps): ...` (for example `fix(deps): roll up the December dependency updates`), and give its commit the same subject. release-please leaves `chore` and `build` commits out of the changelog and opens no release PR for them, so a `chore(deps):` rollup never gets released. Keep `chore(deps):` for updates that ship nothing, such as development, test or CI tooling.

### 3. PyPI Compatibility — Avoid Relative Links in README

**Do not use relative markdown links inside the `README.md`.** Because the README is ingested and rendered on external package indices like PyPI, relative links (e.g., `[Contributing](CONTRIBUTING.md)`) will break. Always use absolute URLs pointing back to the GitHub repository.

## Local Development

To develop `arena-py` locally:
1. Clone the repository and enter the directory.
2. Install via pip in editable mode: `pip install -e .`
3. Run the unit tests (see **Testing** below) — they need no ARENA instance. Example scripts, and the manual `system-tests/`, do require a local or dev ARENA instance.

## Testing

The `tests/` suite is **fully offline** — it runs against the `MockMQTTTransport` harness, so no live MQTT broker, no network, and no auth flow are needed. The `-m unittest` forms below need only `paho-mqtt`; the editable install above is required only to run a test as a script (see the note below).

Run the whole suite exactly as CI does, from the repository root:

```bash
python -m unittest discover tests
```

Narrow it while iterating — one file, one class, one test:

```bash
python -m unittest tests.test_chat
python -m unittest tests.test_chat.TestChatSend
python -m unittest tests.test_chat.TestChatSend.test_text_must_be_text
```

> [!NOTE]
> Two things that look like failures but are not. The suite prints `RuntimeWarning: coroutine ... was never awaited` tracebacks to stderr *throughout the run* — they start within the first few lines, interleave with the progress dots, and continue after the `OK` line. The great majority appear before `OK`, so pages of tracebacks mid-run are expected, not a failure: it is garbage-collection noise from discarded coroutines, and the exit code is still `0`. And `python tests/test_foo.py` raises `ModuleNotFoundError: No module named 'arena'` unless you ran `pip install -e .` first, because that form does not put the repository root on `sys.path`.

Writing a new test? Read the **Injecting Messages** section of [tests/README.md](tests/README.md) first — the message-injection harness **silently** drops anything injected before the scene has subscribed, so a mis-sequenced test passes vacuously. The separate [system-tests/](system-tests/) suite is manual, needs a live localhost server with a self-signed certificate, and is **not** run by CI.

## Code Style
- Follow standard Python formatting guidelines (`black`, `flake8`, and `PEP 8`).
- Maintain strict type-hinting conventions across schema definitions.

The `arena-py` uses [Release Please](https://github.com/googleapis/release-please) to automate CHANGELOG generation and semantic versioning. Your PR titles *must* follow Conventional Commit standards (e.g., `feat:`, `fix:`, `chore:`).

> [!CAUTION]
> **Never use `BREAKING CHANGE` in commit/PR bodies or the `!` suffix on commit/PR types (e.g., `feat!:`, `fix!:`).** These tokens cause release-please to automatically bump the major version. Major version increments are reserved for the maintainer's explicit decision — contributors and agents do not decide what constitutes a breaking change for semver purposes.

> [!IMPORTANT]
> **Issue and PR References in Commit & PR Messages:**
> Only use `#NN` notation in commit messages, PR titles, and PR descriptions if they correspond to actual GitHub issues or pull requests. Do **not** use `#NN` notation for internal enumerations of planning docs or triage items (e.g., use `Task NN` or plain text instead), as this creates erroneous links and may result in unintended automatic actions.

> [!IMPORTANT]
> **No emoji in documentation, code comments, commit messages, or GitHub issue/PR titles and descriptions.**
> Write plain text. Emoji render inconsistently across editors, terminals, diffs, and generated release notes, and add nothing a plain word does not. This applies to all contributors, including automated/agentic coding tools. Icons in the software's own user interface are fine, but they must follow the project's existing conventions for UI icons.


## CI & Dependency Management Conventions
- **GitHub Actions Tag SHA Pinning**: All GitHub Action references in `.github/workflows/` MUST be pinned to the exact commit SHA of the official release tag (e.g., `uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0`).
- **Inline Version Comments**: The inline comment next to the SHA MUST specify the exact tag version used. This enables Dependabot to recognize the release version, generate human-readable SemVer PR titles (`from X.Y.Z to A.B.C`), and automatically update version comments during upgrades.
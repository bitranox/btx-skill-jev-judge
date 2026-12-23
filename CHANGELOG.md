# Changelog

All notable changes to this project will be documented in this file following
the [Keep a Changelog](https://keepachangelog.com/) format.

## [Unreleased]

### Changed

- Runtime floor raised: `lib_layered_config>=9.2.1`.

### Fixed

- An unexpected error (a defect in the program) ends with exit code 2, "could not run", instead of 1. 1 means
  "no" here, so a script reading only the exit code took a crash for a result.

## [0.3.12] - 2026-12-13

### Fixed

- A `--set` value holding a byte that is not valid UTF-8 (on POSIX it reaches Python as a lone
  surrogate) is again kept as the text given. The previous release handed such text to
  pydantic-core, which raised `TypeError`, and the command failed. The text is encoded before
  parsing, so the byte is refused like any other value that is not JSON.
- Runtime floor raised: `lib_layered_config>=9.1.1`, which keeps an environment value holding such
  a byte as text too.

## [0.3.11] - 2026-12-13

### Changed

- `--set` values are parsed with pydantic-core (`pydantic_core.from_json`, through the existing
  `pydantic` dependency) instead of orjson, on every interpreter, free-threaded 3.14t and 3.15t
  included. orjson is no longer a dependency: it ships no free-threaded build and carries four
  unpatched advisories (PYSEC-2026-4403 to 4406). `NaN`, `Infinity`, a number that overflows a
  float and a lone surrogate escape still leave the value the string typed. An integer beyond the
  64-bit range now keeps its exact value (orjson read it as a float), and a value nested deeper
  than 200 levels now stays the string typed (orjson parsed up to 1024).

## [0.3.10] - 2026-11-18

### Changed

- `lib_layered_config>=8.1.0`: `DeployAction` (and `DeployResult`) are imported from the package
  root instead of the `lib_layered_config.examples` shim, which lib_layered_config 9.0.0 removes.
- The skill's `uvx --from` floor names `btx-skill-jev-judge>=0.3.10`, the version this release ships.

## [0.3.9] - 2026-11-15

### Docs

- The `jev-judge` skill names sparse multi-label tagging (rare, abstract labels) as a weak spot to
  check against a reference labelling of 50 or more items before relying on it, and says to count a
  FLAT label's positives in the sample before rewording its question.
- The skill's `uvx` lines name `btx-skill-jev-judge>=0.3.9`.

### Changed

- Dependency floors raised: click 8.5.1, and in the dev extra ruff 0.17.4 and virtualenv 21.15.6.

## [0.3.8] - 2026-11-12

### Changed

- lib_log_rich floor raised to 8.2.1, which backs off from an unreachable Graylog instead of
  stalling the logging queue.

### Fixed

- A failure while shutting down logging no longer replaces the command's result: `main()` used to
  end in a `RuntimeError` traceback ("Queue worker failed to stop within the allotted timeout") when a
  log sink such as an unreachable Graylog stalled lib_log_rich's queue, losing the exit code of a
  finished command. It now prints one warning on stderr and keeps the exit code.
- `display_config` takes its `output_format` as the plain value too (`"json"`), as an untyped caller passes it, instead of failing with `AttributeError: 'str' object has no attribute 'value'`.

## [0.3.7] - 2026-10-30

### Docs

- The `jev-judge` skill shows how to check what `run` sends without paying, against a loopback stub
  (`JEV_JUDGE_BASE_URL` plus a dummy key).

### Fixed

- Three config display tests now compare the shown hosts exactly (the parsed JSON value, and the whole
  `hosts = [...]` line of the text display) instead of searching the output for a host substring,
  which also passed on a wrong host such as `xhost.test.com:5870`.

## [0.3.6] - 2026-10-28

### Changed
- Skill: `run` sends and bills every non-blank line of `--items` (with `--pilot N`, the first
  N), and nothing in a line marks it to skip. The skill now says so, says that a top-level key
  other than `id` and `state` refuses the whole run (exit 2) before anything is sent, and that an
  annotation put inside `state` is sent to Jev with the item. It recommends keeping annotations
  in a separate file keyed by id and filtering the items file before `run`.

## [0.3.5] - 2026-10-28

### Changed
- `config` checks `[judge]` and `[summary]` by the rules `run` and `summarize` use. It shows the
  configuration exactly as before (stdout is unchanged in both formats), then writes one
  `Error: <section>.<key>: <reason>` line per problem to stderr, never the value, and exits 78.
  Both sections are checked whatever `--section` shows, and `config --profile` checks the
  reloaded configuration. Before, `config` exited 0 on an unknown key such as `judge.api_key`
  or an out-of-range value, so a typo stayed silent until the first `run`.

## [0.3.4] - 2026-10-27

### Fixed
- Documentation: `[judge]` and `[summary]` are validated only by the command that uses them. `run`
  refuses an unknown key or out-of-range value in `[judge]` with exit 78, `summarize` one in
  `[summary]`; `config` displays both without validating them and masks an `api_key` value as
  `***REDACTED***`. CONFIG.md, README.md, SECURITY.md and the module reference said every
  configuration-reading command refused them.
- Documentation: a configuration layer reads only `config.toml`; YAML and JSON files are read only
  inside its `config.d/`. CONFIG.md said a layer file could be TOML, YAML or JSON.
- Documentation: a refused `[lib_log_rich]` value leaves valid `LOG_*` variables in force; only a
  refused `LOG_*` variable makes the others be ignored. CONFIG.md said every `LOG_*` variable was
  ignored under any refused logging setting.
- Documentation: SECURITY.md said no error message echoes the offending value. That holds for the
  `[judge]`, `[summary]` and `[lib_log_rich]` validation messages and the flag range errors; click
  type errors, profile name errors, unknown log levels and refused permission modes quote it.
- Documentation: SECURITY.md listed Snyk among the CI scans; no workflow runs it.
- Documentation: the precedence list in CONFIG.md omitted `--set`, which beats environment
  variables.
- Documentation: CONFIG.md now names the `.env` in the user configuration directory, which supplies
  configuration values (never the API key) when no `.env` is found in the working directory or a
  parent.
- Documentation: CONFIG.md lists the host layer (`hosts/<hostname>.toml`), the Linux
  `/etc/btx-skill-jev-judge/` application directory, the Windows paths and the `profile/<NAME>/`
  directory a profile reads.
- Skill `jev-judge`: `run` without a key exits 2 (only `check-key` exits 1 for it); a refused
  `LOG_*` variable is fixed where it is set, since `config` exits 78 too while one is broken; and it
  covers what an agent had to guess before: ids come back as strings, what a `score` value and its
  `probabilities` mean, the `score` and `noul` limits, that `check-key` does not test the key,
  retrying failed rows without reusing `--out`, the 60,000-character cut, a cost estimate from the
  pilot, and pinning `--model` to the pilot's model.

## [0.3.3] - 2026-10-27

### Changed
- Requires `lib_log_rich>=8.0.1` (was `>=6.5.6`).

### Fixed

- A `[lib_log_rich]` value lib_log_rich refuses (a wrong type, such as `rate_limit = "100:60"`, or
  one of its own range checks, such as `queue_maxsize = 0`) made every command exit with the OS
  errno (22 on POSIX, 87 on Windows) and pydantic's report. It is now a configuration failure like a
  broken file: logging starts with its defaults, the commands that read the configuration (`config`,
  `run`, `summarize`) exit 78 with one `Error:` line per problem naming the key (a type or range
  refusal never quotes the value; an unknown level name does), and the other commands run.
- A `LOG_*` variable lib_log_rich refuses (`LOG_CONSOLE_LEVEL=bogus`, set in the environment or in
  the `.env` logging loads) made every command, `info`, `config-deploy` and `check-key` included,
  exit with the OS errno (22 on POSIX, 87 on Windows) and
  `ValueError: Invalid runtime settings: LOG_CONSOLE_LEVEL: Unknown log level: 'bogus'`. Logging now
  falls back to its defaults with every `LOG_*` variable hidden for that start (and put back
  afterwards) when one of them is the refused setting, so only the commands that read the configuration (`config`, `run`, `summarize`) exit
  78 with `Error: lib_log_rich: Invalid runtime settings: LOG_CONSOLE_LEVEL: Unknown log level:
  'bogus'` (under `--json` also in the envelope), and the others run normally. A refused
  `[lib_log_rich]` value leaves every valid `LOG_*` variable in force for the fallback: only a
  refused variable hides them.
- `logdemo` refuses a `LOG_*` variable lib_log_rich refuses (`LOG_CONSOLE_LEVEL=bogus`) with exit 78
  and lib_log_rich's own line, as `config` does. The demo reads the variables itself, so its
  `ValueError` reached `main()` and exited with the OS errno (22 on POSIX, 87 on Windows).
- `config --profile NAME` refuses an invalid logging setting like `config` does. The subcommand's
  `--profile` reloads the configuration after logging has started, and that reload skipped the
  logging settings, so a `[lib_log_rich]` value or `LOG_*` variable that makes plain `config` exit
  78 was displayed with exit 0. The reload now checks them through lib_log_rich's `validate_config`,
  which refuses exactly what starting logging refuses (a scrub pattern, a console format preset or
  style key and a level name included) with the same `Error:` lines, also for a `[lib_log_rich]`
  section that is invalid only in that profile's own file; the running logging runtime is left
  alone. New `CheckLoggingConfig` port (`AppServices.check_logging_config`; the testing
  composition's double refuses nothing).
- The testing composition (`build_testing()`) starts its quiet logging runtime with every `LOG_*`
  variable hidden: a developer's own `LOG_CONSOLE_LEVEL=bogus` refused it and failed every command
  run under it, and a valid one changed the test runtime.
- `logdemo` works with lib_log_rich 7.0, which takes a `ConsoleTheme` member rather than a string
  (it failed with `AttributeError: 'str' object has no attribute 'value'`). `--theme` offers
  lib_log_rich's own theme list, so an unknown name is a usage error (exit 2) instead of the
  library's `ValueError` reaching `main()`, whose exit code was the OS errno (22 on POSIX, 87 on
  Windows).
- The test suite no longer reads the developer's own user configuration layer. A new autouse fixture,
  `user_layer_in_tmp_path`, points the user layer (`XDG_CONFIG_HOME`, `LIB_LAYERED_CONFIG_MAC_HOME_ROOT`,
  `_APPDATA`, `_LOCALAPPDATA`) at an empty directory under `tmp_path`; `HOME` is left alone, because
  git and uv read it. It replaces the module-local fixture of that name in
  `test_settings_dotenv_numbers.py`, which also redirected `HOME`.
- The doctests under `src/` no longer run against the machine's configuration layers: a fixture in
  `tests/conftest.py` never reaches them. The two layer redirects now live in a rootdir `conftest.py`,
  their variable lists in `tests/layer_roots.py`; pyproject sets `testpaths` to include `src` and
  `tests` (which keeps the root `conftest.py` out of doctest collection), adds `tests` to `pythonpath`
  and pyright's `extraPaths`, and gives pyright an execution environment rooted at `tests/`. A test
  checks that every doctest collected from `src/` gets both redirects.
- The test suite no longer reads the app and host configuration layers of the machine it runs on.
  An autouse fixture points lib_layered_config's three app-root variables (`LIB_LAYERED_CONFIG_ETC`,
  `_MAC_APP_ROOT`, `_PROGRAMDATA`) at an empty directory under `tmp_path`, so a system-wide deploy
  (for example a `/etc/xdg/<slug>/config.d/99-*.toml`) can no longer fail tests locally while CI stays
  green.

## [0.3.2] - 2026-10-22

### Changed
- SKILL.md, Question design: a question naming a state field an item lacks does not fail, Jev
  hedges toward the middle; send that field in every item with an explicit empty marker, or ask a
  variant that does not name it. The Pilot step includes the item with the fewest state fields.
- SKILL.md's version floors name 0.3.2.

## [0.3.1] - 2026-10-21

### Changed
- SKILL.md, Pilot step: before piloting, name the fact the judgment must decide and the state
  field that carries it; a flat pilot can mean the state lacks the deciding signal, not that the
  wording is wrong.
- SKILL.md's version floors name 0.3.1.

### Security
- The dev environment requires `certifi>=2026.10.19` (GHSA-6q48-6c7w-9gw2).

## [0.3.0] - 2026-10-16

### Changed
- The project is named `btx-skill-jev-judge` everywhere the name is not a Python import: the
  distribution name in `pyproject.toml`, the `info` output, the default logging service name, and the
  install commands in the README. PyPI treats both spellings as one project, so installs are
  unaffected. The import package stays `btx_skill_jev_judge`.
- The macOS and Windows configuration folder is now `bitranox/btx-skill-jev-judge`, matching the
  Linux folder. A config file in the old `bitranox/btx_skill_jev_judge` folder is no longer read;
  move it to the new folder.

### Removed
- The `btx_skill_jev_judge` command. The package installs `jev-judge` and `btx-skill-jev-judge`,
  which run the same program; use either instead.

## [0.2.6] - 2026-10-13

### Added
- Python 3.15 is a supported version: declared in the classifiers, so CI and `make test-all` run it.
- `uv.lock` is committed, and `[tool.uv] exclude-newer` sets a cooldown that keeps releases younger
  than it out of the lock. CI installs exactly the locked tree on push and pull request; the nightly
  scheduled run still resolves afresh to catch upstream breakage early.

### Changed
- The install section explains why installing with uv protects against supply-chain attacks and why
  a plain `pip install` from PyPI does not.

## [0.2.5] - 2026-10-12

### Fixed
- **A digit-only `.env` value no longer stops the program.** lib_layered_config 7.1 reads an
  unquoted `.env` or environment value that spells a number losslessly as an int, so
  `LIB_LOG_RICH__SERVICE=2026` or `JUDGE__MODEL=4` reached a text setting as a number and failed
  with `Input should be a valid string`. The logging model and `[judge]` settings now turn such a
  number back into the text the operator wrote. Numeric settings still read as numbers and
  out-of-range values are still refused.

### Changed
- **Requires lib_layered_config 7.1.6.** An unquoted `.env` value now converts like the
  environment layer, so `ENABLED=false` arrives as the boolean `false`; the permission-defaults
  test reads it that way. A `.env` setting still never reaches a deploy.

## [0.2.4] - 2026-10-01

### Changed
- The `jev-judge` skill documents the `summarize` data (`rows`, `answered`, `failed`, `flat`,
  `questions`, where each question's `uncertain` list holds its read-by-hand ids) and that
  `--json-bare` prints that data without the `{ok, command, data, skipped}` envelope, on exit 1
  too.

## [0.2.3] - 2026-10-01

### Changed
- The `jev-judge` skill's `uvx --from 'btx-skill-jev-judge>=X.Y.Z'` floor is now the release
  version itself, so the skill and the package it runs are released as one version. uvx keeps a
  cached install that still satisfies the floor, so with the old `>=0.2.0` a user who had run the
  skill before stayed on 0.2.1 and never got the 0.2.2 fix. A test now fails when a floor in a
  shipped `SKILL.md` or the plugin version differs from the package version.

## [0.2.2] - 2026-10-01

### Fixed
- `run` no longer prints one `HTTP Request: POST ...` line per item on stderr. The `httpx2`
  request loggers now sit at WARNING unless the console level is DEBUG, so a run of hundreds of
  items leaves a summary on stderr rather than a line per item in the agent's context.

### Changed
- Every "no usable key" message names the `.env` source as well as the environment variable and
  the keyfile.

## [0.2.1] - 2026-10-01

### Changed
- The `jev-judge` skill now runs the published CLI through
  `uvx --from 'btx-skill-jev-judge>=0.2.0' jev-judge` instead of a script bundled with the
  plugin. The skill text documents exit code 78, the `.env` key source, where a configuration
  value came from (`config --section judge`), per-machine defaults (`config-deploy --target user`),
  what `value` holds for each question type, and a separate `--out` for the pilot, since `run`
  overwrites its output file. The latency figure is the measured one (about 300 ms per request).

### Removed
- The bundled script `skills/jev-judge/scripts/jev_judge.py`; the package replaces it.

## [0.2.0] - 2026-10-01

### Added
- The Python package `btx-skill-jev-judge` (import `btx_skill_jev_judge`) with the console scripts
  `jev-judge`, `btx-skill-jev-judge` and `btx_skill_jev_judge`. It carries the batch-judging logic
  of the `jev-judge` skill as a tested command-line tool.
- `jev-judge run`: asks the same questions about every item of a JSONL file and writes one result
  row per item as it arrives. `--pilot N` judges only the first N items; `--rate`, `--workers`,
  `--attempts`, `--timeout`, `--cap` and `--model` tune pacing, retries and batch size.
- `jev-judge summarize`: per-question distribution, rows worth reading by hand (`--band`,
  `--min-confidence`) and flat questions, which make the command exit 1.
- `jev-judge check-key`: says whether a usable key is configured and where it came from, without
  printing it.
- `--json` (an `{ok, command, data, skipped}` envelope) and `--json-bare` (the data alone, also on
  failure) on all three commands; diagnostics go to stderr.
- Exit codes: 0 yes, 1 no (a failed row, a flat question, no key), 2 usage or input/IO error,
  78 broken configuration.
- `[judge]` and `[summary]` configuration sections, overridable through configuration files, `.env`,
  `BTX_SKILL_JEV_JUDGE___JUDGE__RATE`-style environment variables, `--set` and command-line flags.
- Key lookup from `TYPESAFE_API_KEY`, else `~/.credentials/typesafe.key`. The key file must have
  mode 600 on POSIX, be non-empty and be printable ASCII. A `judge.api_key` configuration entry is
  refused.
- Redaction of secret patterns and the key literal in every string of an item's state before it is
  sent, and a cap on string length that keeps the head and tail.
- A shared request rate limiter, retries with backoff for rate limits, overloads, 5xx errors,
  timeouts and dropped connections, and `Retry-After` support.
- `JEV_JUDGE_BASE_URL`, honoured only for a loopback host, as the seam for tests against a local
  stub of the API.
- The `info`, `config`, `config-deploy`, `config-generate-examples` and `logdemo` commands of the
  CLI framework.

### Notes
- The Claude Code plugin shipped as 0.1.0 with the skill running a bundled PEP 723 script; this
  release adds the package alongside it.

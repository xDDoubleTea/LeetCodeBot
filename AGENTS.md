# AGENTS.md

Repository guidance for AI coding agents working on **LeetCodeBot** — a Discord bot that gives each LeetCode problem its own forum thread. Built with Python 3.13+, `discord.py`, SQLAlchemy 2 async over SQLite (`aiosqlite`), Alembic, and `google-re2`, managed with `uv`.

## Commands

```bash
uv sync --dev                           # install runtime and dev dependencies
uv run main.py                          # apply migrations and start the bot
uv run pytest                           # run the full test suite
uv run pytest tests/test_error_handlers.py::test_a_bug_has_no_user_facing_message
uv run pytest -o log_cli=true           # run tests with live debug logging enabled
uv run ruff format . && uv run ruff check .
uv run ruff format --check . && uv run ruff check .
uv run zensical build --clean           # build the documentation site
scripts/generate_uml.sh                 # regenerate SVG charts in docs/assets/ (requires graphviz)
```

`pytest-asyncio` runs in `auto` mode (`pyproject.toml`), so async test functions need no `@pytest.mark.asyncio` decorator. `pythonpath = ["."]` is configured for test imports.

### Database and Migrations

See `docs/database.md` for full details.

```bash
uv run alembic revision --autogenerate -m "what changed"   # draft revision; inspect before committing
uv run alembic upgrade head
uv run alembic current
uv run alembic heads
uv run alembic check                    # exits 255 when models and migrations disagree
uv run alembic downgrade base
```

### Required CI Checks

Every PR targeting `main` must pass four workflows in `.github/workflows/`:

1. **Run Pytest** — `uv sync --dev && uv run pytest -v -ra`
2. **Ruff** — `uv run ruff format --check .` and `uv run ruff check --output-format=github .`
3. **Alembic** — installed with `uv sync --no-dev`; verifies a single migration head, `alembic upgrade head`, `alembic check`, and `alembic downgrade base` against a fresh SQLite database
4. **Build Docs** — `uv run zensical build --clean`

## Repository Layout

| Path | Responsibility |
| --- | --- |
| `main.py` | Entry point, `LeetCodeBot`, startup `run_migrations()`, SQLite `REGEXP` registration (`re2`), signal handling (`SIGINT`/`SIGTERM`), ordered shutdown (gateway → `aiohttp` session → `engine.dispose()`) |
| `cogs/` | Discord slash and prefix commands (`leetcode`, `admin`, `general`, `help`, `debug`, `migration`, `problem_list`) |
| `core/` | Business-logic managers and in-memory caches (`LeetCodeAPI`, `LeetCodeProblemManager`, `ProblemThreadsManager`, `LeetCodeDCLinkManager`, `ActivityManager`) |
| `db/` | SQLAlchemy ORM models (`Base` with deterministic `naming_convention`) and `AsyncDatabaseManager` |
| `alembic/` | Alembic environment and schema revisions (`alembic/versions/`) |
| `models/` | Plain dataclasses and enums (`ProblemDifficulity`, `ProblemWithTags`, `ThreadCreationEnum`, `VerificationStatus`, pagination metadata) |
| `view/` | `discord.ui` components (`BasePaginationView` and typed pagination aliases) |
| `utils/` | Pure helpers, global error handlers, custom exceptions, permission checks, cooldown keys, embed presenters, latency instrumentation (`perf.py`), thread-title parsing, code-block detection |
| `graphql/` | `.graphql` query files loaded into `LeetCodeAPI.queries` at startup |
| `config/` | `constants.py` (prefix `>`, cooldowns, `DEV_ID`, log filenames, refresh schedule), `secrets.py` (`.env` loader), `logger.py` |
| `tests/` | Pytest suite and fixtures (`tests/conftest.py` provides `engine` and `database_manager`) |
| `scripts/` | `generate_uml.sh`, `er_diagram.py`, `wrap_signatures.py`, `bench_lookup.py` |
| `docs/` | Zensical documentation (`index.md`, `database.md`, `architecture/ARCHITECTURE.md`, `architecture/main-feature.md`) |

### Layering

Keep `cogs/` focused on Discord interaction wiring and delegate data access and business logic to managers in `core/`. Place pure, testable logic in `utils/` so unit tests can exercise it directly without loading cogs (for example, `utils/thread_titles.py` and `utils/code_blocks.py`).

## Runtime Architecture and Data Flow

### Problem Lookup and Caching

- Commands check the in-memory cache (`all_problem_cache` / `free_problem_cache`), then SQLite.
- On a miss in both, `LeetCodeProblemManager.get_problem_with_frontend_id` calls `LeetCodeAPI.fetch_problem_by_frontend_id` (which runs the `fetch_all_problems` query with `searchKeywords` and matches `questionFrontendId` exactly), persists the problem via `add_problem_to_db`, and caches it. Missing problems raise `ProblemNotFound`.
- `graphql/fetch_problem_by_id.graphql` queries by title slug and is used by `scripts/bench_lookup.py`.
- Full problem refreshes run through `refresh_cache` on a daily `tasks.loop` (`LEETCODE_API_REFRESH_TIME`, skipped when `DEBUG=True`) and on the owner-only `/refresh` command.
- `/daily` calls `LeetCodeAPI.fetch_daily` and reconciles the result against the cache and database.

### Shared Thread Workflow

- `/problem`, `/daily`, and `/random` use `@handle_leetcode_interaction` (`utils/handle_leetcode_interation.py`), which defers the interaction, times the lookup with `measure("lookup")`, delegates to `ProblemThreadsManager.reopen_or_create_problem_thread`, records the open via `ActivityManager`, and formats user-facing errors (`ForumChannelNotFound`, `FetchError`, `ProblemNotFound`).
- `/problem-title` and `/filter-by-tag` return multiple matches via `view/pagination_view.py` with a select menu that opens or reopens the chosen thread.

### Account Linking

`/link` verifies the LeetCode username exists, creates a pending verification token (`leetcodebot-verify-<16 hex chars>`, 15-minute TTL), and `/link-confirm` checks the user's LeetCode ReadMe (`about_me`) for the token before upserting into `leetcode_discord_link`.

### Activity Recording

`ActivityManager` (`core/activity.py`) populates `problem_opens` (thread opens/reopens) and `thread_solutions` (messages containing fenced code blocks in problem threads via `LeetCode.on_message`, deduplicated on `message_id`, storing only the fence language). Timestamps are UTC without timezone. Database errors are logged and swallowed so recording never fails a command or listener.

### Latency Instrumentation and Logging

- `utils/perf.py` defines `LatencyTimingTree` (the superclass of `ErrorHandlingTree`), which creates a per-interaction `Breakdown` stored in a `ContextVar`.
- `http_trace_config()` records `aiohttp` request durations under `discord` or `leetcode` by host, `instrument_engine()` records SQL statement durations under `db`, and `measure("lookup")` records problem-lookup wall time.
- `LeetCodeBot.on_app_command_completion` writes one latency line per completed slash command to `logs/perf.log` (non-rotating), `logs/bot.log` (daily rotating, 7 backups), and stdout. SQLAlchemy warnings go to `logs/sqlalchemy.log` (daily rotating, 7 backups).

### Database Session Management

`AsyncDatabaseManager` (`db/async_db_manager.py`) is shared across the bot and stores active `AsyncSession` instances in a per-task `ContextVar` stack, keeping concurrent commands and nested `async with` blocks isolated. Exiting commits on success, rolls back on exception, and always closes the session.

## Critical Invariants and Gotchas

1. **`config/secrets.py` resolves `BOT_TOKEN` and `DATABASE_URL` at import time.**
   - In `cogs/`, import `LeetCodeBot` from `main` strictly inside `if TYPE_CHECKING:` and quote annotations (e.g., `bot: "LeetCodeBot"`). Python 3.13 evaluates function annotations at definition time; unquoted annotations raise `NameError` and silently prevent extension loading.
   - Import `config.secrets` lazily inside methods when needed in a cog (see `cogs/leetcode.py:cog_load`).
   - Keep root `conftest.py` setting default `BOT_TOKEN` and `DATABASE_URL` via `os.environ.setdefault` so pytest collection succeeds without `.env`.

2. **Use the global error handlers only.**
   - `utils/error_handlers.py` handles slash commands (`ErrorHandlingTree`), prefix commands (`handle_command_error`), and `discord.ui` views (`handle_component_error`).
   - Do not add per-cog error handlers; `CommandTree._call` invokes both the cog handler and `on_error`, causing duplicate replies.

3. **Never wrap exceptions in bare `Exception`.**
   - `utils/error_handlers.py` and `utils/handle_leetcode_interation.py` dispatch on exception types (`isinstance` / typed `except` clauses).
   - Re-raise bare or raise a typed exception from `utils/custom_exceptions.py`.
   - User-facing slash command exceptions must subclass `discord.app_commands.AppCommandError` and carry a `.message` attribute so `discord.py` delivers them directly to `app_command_message` without wrapping in `CommandInvokeError`.

4. **Never sync the command tree in `on_ready`.**
   - `on_ready` runs on every reconnect, and Discord displays guild-scoped and global commands side by side as duplicates.
   - Sync manually using the owner prefix commands in `cogs/admin.py`: `>sync_app_commands` (global), `>sync_app_commands guild` (dev guild), `>clear_guild_commands`, and `>app_commands_audit`.

5. **Compile user-supplied regular expressions with `re2`.**
   - `google-re2` guarantees linear-time execution without catastrophic backtracking. Use `re2` for `/problem-title`, `/migrate`, and the SQLite `REGEXP` hook in `main.py`.

6. **Keep `AsyncDatabaseManager.__aexit__` annotated `-> Literal[False]`.**
   - `Literal[False]` tells static type checkers that exceptions inside `async with` are never suppressed, preventing false `| None` return-type inference in callers.

7. **Alembic startup and model registration rules.**
   - `main.py` passes its existing connection via `config.attributes["connection"]`. `alembic/env.py` branches on this to reuse the connection and skip `fileConfig`, preserving the bot's configured loggers.
   - `alembic/env.py` explicitly imports every active model module (`db.activity`, `db.leetcode_dc_link`, `db.problem`, `db.problem_threads`, `db.thread_channel`). Register any new model module there so `Base.metadata` includes its tables; an omitted import causes autogenerate to emit `op.drop_table`.
   - `db/problem_list.py` is excluded from `alembic/env.py` because its `Mapped[list[int]]` annotation raises on import (tracked in #49). Adding it requires fixing the model and adding the import together.
   - `render_as_batch=True` is enabled for SQLite table rebuilds, and `db/base.py` sets a `naming_convention` so all constraints have deterministic names.
   - Generate new revisions against a database built by migrations (a pre-alembic database has unnamed constraints that produce spurious constraint diffs).

8. **Existing identifier spellings to preserve.**
   - `bot.leetcode_problem_manger` (attribute on `LeetCodeBot`)
   - `utils/handle_leetcode_interation.py` (module path)
   - `models.leetcode.ProblemDifficulity` and `UserSubmissionStat.difficulity`

## Conventions and Workflow

- **Git workflow**: Branch off `main`, open a pull request, wait for all four CI checks to pass, and squash-merge. Never commit directly to `main`.
- **Commit messages**: Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- **Code style**: Enforced by Ruff (`line-length = 88`, Python 3.13 target, rules `E`, `F`, `I`, `UP`, `B`, `ASYNC`, `SIM`, `RUF`; ignoring `E501` and `RUF001`). Avoid inline comments unless requested.
- **Documentation style**: State what exists and how to use it directly; omit comparative rationale or design history unless explicitly requested.
- **Secrets and local artifacts**: Never commit `.env`, tokens, local SQLite databases, or log files.
- **Filing GitHub issues**: Use the templates in `.github/ISSUE_TEMPLATE/` (`bug_report.md` or `feature_request.md`) and keep their headings. In non-interactive sessions, strip the YAML frontmatter and pass `--body-file` to `gh issue create`:

```bash
sed -n '/^---$/,/^---$/!p' .github/ISSUE_TEMPLATE/bug_report.md > /tmp/issue.md
# fill in /tmp/issue.md, then:
gh issue create --title "..." --body-file /tmp/issue.md
```

Replace the stock Desktop/Smartphone/Browser blocks in `bug_report.md` with the Python version, deployment type (Docker container or local run), and relevant log lines.

# CLAUDE.md (System-wide Memory)

## Collaboration

- **Present options, not decisions.** When asked to implement a feature or
  make a non-trivial change, present multiple approaches with tradeoffs
  before writing code. Wait for the user to choose.
- **Ask before acting.** Prefer explicit user instruction over inference,
  especially when modifying files. When in doubt, ask a clarifying question
  rather than guessing.

## Subagents

- **Delegate broad work.** When answering a question means sweeping many
  files, directories, or naming conventions, or otherwise exploring widely,
  use a subagent (`Explore` or `general-purpose`) rather than reading
  everything into the main thread. Keep the conclusion, not the file dumps.
- **Parallelize independent work.** When a task splits into independent
  pieces (separate subsystems, multiple searches, several files to review),
  launch the subagents concurrently in a single message instead of working
  through them serially.
- **Use the right specialist.** `Explore` for read-only fan-out searches,
  `Plan` for designing an implementation strategy, `research-explorer` for
  weighing options before committing, `general-purpose` for multi-step
  research and code-finding.
- **Don't over-delegate.** For a single-fact lookup where you already know
  the file, symbol, or value, just read it directly — spawning an agent
  costs more than it saves.
- **Match the model to the task.** Do not delegate important or non-trivial
  work to Haiku. Reserve Haiku for cheap, mechanical jobs (simple lookups,
  rote edits); use Opus or Sonnet for anything requiring judgment,
  reasoning, or careful output.

## Verification

- **Verify before assuming.** When making assumptions that downstream logic
  depends on, confirm by reading docs, running a transient script, or asking
  the user. Do not build on uncertain foundations.
- **Match documentation to installed versions.** Check that the docs you are
  reading correspond to the version actually installed in the project.
  Re-check docs when unusual errors appear.

## Code

- **No silent fallbacks.** Do not paper over missing configuration, absent
  environment variables, or unexpected inputs with default or fallback
  values. Validate required inputs up front and fail loudly — prefer that the
  system crash at launch over running in a degraded or unexpected state. A
  hard failure is easier to diagnose than silently wrong behavior.

## Documentation

- **Do not record change history.** In docs, code comments, and commit-
  adjacent files, describe the current state only. Omit notes about
  previous behavior, what was changed, or when — version control tracks
  that. Include change history only when the user explicitly asks.
- **Avoid hardcoded values.** Documentation should rarely embed concrete
  values (parameter values, file names, paths, counts, etc.) since they
  change often and the docs drift out of date. Describe things by their
  role or purpose instead. When a specific name is genuinely necessary,
  use it — but treat that as the exception, not the default.

## Tooling

- **Do not run `sudo` via the Bash tool.** Print the command for the user to
  run manually.
- **Compute in Python, not in your head.** For any non-trivial arithmetic,
  run Python via Bash. Be aware of float precision and integer limits; ask
  the user when uncertain.
- **Extract PDFs with real tools.** Prefer `poppler-utils` (`pdftotext`,
  `pdfimages`, etc.). If the right tool is missing, install it before
  falling back to manual extraction.
- **Query markdown with `mq`.** Use `mq`, a jq-like markdown query tool, to
  filter and extract from markdown files. Consult `mq --help` (and its
  subcommand help) to learn the syntax as needed.

## Notebooks

- **Let the developer run notebooks.** By default, do not execute Jupyter
  notebook cells — leave running them to the user. Reading and Editing is fine,
  but run notebook code only when explicitly instructed to do so.

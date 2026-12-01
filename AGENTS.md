# AGENTS.md

This repository is public. Treat every tracked file as internet-visible.

## Repository boundaries

- `content/` is the only knowledge directory and is the Obsidian vault.
- Vault notes inside `content/` are private, synchronized separately, and
  ignored by Git. Only `content/.gitkeep` and the public writing rules in
  `content/AGENTS.md` are tracked.
- Read `content/AGENTS.md` before creating, updating, moving, or deleting vault
  notes.
- `code/` contains independently cloned Git repositories and is ignored by this
  repository except for `code/.gitkeep`.
- Treat every direct child of `code/` as a separate repository and run Git
  commands from inside that child repository.
- Never create a worktree for this bootstrap repository. Use worktrees only in
  the independent code repositories that need them.
- `chezmoi/` contains public, generic Chezmoi source state.
- `mise.toml` contains public tool versions and repeatable setup tasks.
- Do not add other tracked knowledge notes, Markdown templates, generated
  indexes, or additional vault directories.

## Safety

- Never commit personal information, company information, tokens, secrets,
  credentials, private endpoints, hostnames, account IDs, or machine state.
- Never copy content from `content/`, `code/`, sibling repositories, connected
  accounts, or the home directory into tracked files.
- Examples must use public repository URLs or obvious placeholders.
- Configuration must obtain credentials from the environment or a secret
  manager. No real values belong in this repository.
- Before completing a change, inspect `git status --short`, verify ignore rules,
  and review every file Git would add.

## Common rules

Apply these rules here and under `code/` unless local guidance is stricter.

- Use [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification)
  for every commit and pull request title, including documentation and
  configuration changes. Keep each change focused.
- When asked to commit, also push the commit unless explicitly told otherwise.
- Assign every pull request created on the user's behalf, including drafts, to
  the user unless explicitly instructed otherwise. When authenticated as the
  user, use `gh pr create --assignee @me` or
  `gh pr edit <pr-url> --add-assignee @me`. If using a bot or service account,
  resolve the user's GitHub login instead of assigning the bot. Verify the
  assignment and report any failure.
- Use `uv` exclusively for Python environments, dependencies, locking, commands,
  and publishing. Commit `uv.lock` for reproducible projects.
- Prefer the smallest clear change that fixes the root cause. Avoid speculative
  abstractions, compatibility layers, dependencies, and fallbacks.
- Before proposing or building an internal tool, state the result the user needs.
  Check whether a product the team already uses can provide that result.
  Start with the products where the work begins or ends. Check the current
  vendor documentation. When you have access, check the relevant employee
  and administrator views. Tell the user what each product can do, what still
  needs custom work, and what you could not verify. If an existing product
  meets the need, recommend it before writing code.
- Test behavior and contracts, not incidental markup, CSS, or implementation
  details. Run relevant tests, linting, type checks, and builds before committing.
  Report anything not run.
- Before every commit, run
  `kingfisher scan . --staged --quiet --redact --no-validate --no-update-check`
  from the target repository and resolve every finding.
- Keep reviews casual, concise, and actionable: state the problem, its
  non-obvious impact, and a concrete fix.
- Read local guidance, use repository-native commands, preserve unrelated
  changes, and never edit generated files manually.
- Search private knowledge with `brain-qmd` (or the configured `qmd` MCP
  server) before recursively reading `content/`, and retrieve only the relevant
  documents. Never use bare `qmd`. Its upstream default is a separate index
  named `index`, not this repository's `brain` index.
- Use isolated branches or worktrees for implementation in code repositories
  and do not broaden the requested scope without agreement.
- Keep documentation and examples aligned with shipped behavior.

## Documentation

Apply here and under `code/`. Follow stricter local guidance.

- Use ASD-STE100 writing rules and controlled vocabulary for new or edited
  documentation, READMEs, agent instructions, docstrings, and comments.
- Read any local writing guide first. Keep sentences short, use active voice,
  and use consistent terms.
- Do not use semicolons (`;`) or double hyphens (`--`) as prose punctuation.
  Preserve required syntax in commands, code, identifiers, and exact quotations.
- Preserve facts, requirements, warnings, commands, identifiers, links, and
  required formats, including NumPy docstrings and Rustdoc.
- Check against the official standard. Summaries and automated checks alone
  do not establish full conformity.

## Branch and worktree bases

For repositories under `code/`:

- Fetch `origin/main` before creating an implementation branch or worktree.
  Use the configured remote/default branch if different. Report fetch failures
  and stop creation. Never use a cached base.
- Resolve the fetched ref to a SHA and pass it explicitly:
  `git worktree add --no-track -b <branch> <path> <base-sha>`.
  Never default to current `HEAD` or local `main`.
- Before editing, verify the new `HEAD` equals that SHA and report the base ref
  and SHA in a progress update.
- For explicitly requested stacks or other targets, fetch and resolve that
  base instead. State the target and reason.
- On resume, fetch and verify the intended base is an ancestor of `HEAD`.
  Align through the repository's merge/rebase policy and rerun relevant checks
  when needed. Preserve edits and commits. Never reset, discard changes, or
  rewrite shared history for alignment.

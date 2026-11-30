# AgentBoard

A GitHub Issue is the message board. Each teammate runs one listener for one role. Plain Python decides what to run;
`claude -p` only implements one bounded task inside that role's folder, on that role's git worktree/branch.

- Python 3.10+, standard library only. Needs `git`, `gh` (authenticated) and `claude` (authenticated).
- Agents must stay online: no listener running means no work happens (laptop asleep = paused; it resumes on wake).
- The Issue carries messages, not code. Code moves through local `agent/<role>` commits you review and PR yourself.
- Nothing is pushed, merged, or deployed automatically.

## Quickstart

### Maintainer (once)

Run these inside a git clone of your GitHub repo (copy `agentboard.py`, `.agentboard.json`, `CLAUDE.md`, `AGENTS.md`, `docs/` and
`.claude/` into it, or use this repo as a template). Use `python3` instead of `python` on Linux/macOS if `python` is missing.

```bash
gh auth login
# no GitHub repo yet?  gh repo create <name> --private --source . --push
python agentboard.py init --create-issue                  # detects repo + your GitHub login, creates the board Issue
python agentboard.py team add alice --roles frontend      # one line per teammate (their GitHub login -> roles)
python agentboard.py team add bob --roles backend,ai
git add -A; git commit -m "agentboard config"; git push   # teammates clone this
```

`init` fills in the repo (`gh repo view`) and your login. It replaces the placeholder values in the shipped `.agentboard.json`
(`OWNER/REPO`, `YOUR_GITHUB_LOGIN`) and keeps any roles you edited; a config that is already filled in is never overwritten
(`--force` to regenerate). `--create-issue` is the only step that writes to GitHub, and only when you pass it.
You can instead pass `--repo OWNER/REPO --issue N` for an existing Issue. Give teammates only their own roles; `human` is for people
who may post requests.

**Custom roles:** edit `roles` in `.agentboard.json` before running `init` (one folder per role; `init` creates the folders), or add a role
later and run `init` again. Role names are lowercase letters, digits, `-` and `_`. The default `integration` role owns shared contracts; if you
rename or drop it, update the routing line in `CLAUDE.md`.

**Required for real checks:** set each role's `test_command` in `.agentboard.json` (for example `"python -m unittest discover -s backend"`).
With it empty, workers have no shell and every report says `CHECKS: NOT_RUN`.

### Teammate (2 commands)

```bash
git clone <team repo> ; cd <team repo>
python agentboard.py setup --as frontend --start
```

`setup` checks git/gh/claude, confirms your GitHub login is allowed for the role (and prints the exact line to send the maintainer if not),
creates your `agent/<role>` branch and worktree (reusing an existing branch, never overwriting), and with `--start` begins listening.
Safe to re-run any time. If something is missing it says what to install or run (`gh auth login`, `claude auth login`).

`python agentboard.py doctor` shows the full preflight at any point (no model calls).

## Example with the default roles

Run one listener per role (each on its owner's machine, or one terminal each):

```bash
python agentboard.py listen --as backend
python agentboard.py listen --as frontend
python agentboard.py listen --as ai
python agentboard.py listen --as integration
```

From an authorized person:

```bash
python agentboard.py post --from human --to backend --message "Implement <small feature> inside backend/" --accept "<observable result>"
```

Flow: the backend listener validates the author, runs Claude in `backend/`, checks changed paths and tests, commits locally to
`agent/backend`, and posts a short report. If the worker proposes a follow-up it may emit `NEXT_TASK`; the orchestrator validates it and posts
a task to the named role (depth +1, dedupe, max 3 per root, max depth 4). A chain such as backend -> frontend -> integration only happens when each worker proposes it.
Review each `agent/<role>` branch and open PRs yourself. For deterministic demos add `--once` (one cycle, then exit) or `--dry-run`
(show what would run, no Claude, no posts).

From a phone, comment on the Issue using the legacy format (your GitHub login must be mapped to the `from` role):

```text
AGENT_TO: backend
AGENT_FROM: human
KIND: task

Implement <small feature> inside backend/.
```

## Commands

| Command | Purpose |
|---|---|
| `init [--create-issue]` | write `.agentboard.json` (auto-detects repo/login), role folders, `.gitignore` entries |
| `team add/remove/list` | maintainer: map GitHub logins to roles |
| `setup --as ROLE [--start]` | teammate one-shot: checks + worktree + (optionally) listen |
| `doctor [--as ROLE]` | git/gh/claude/auth/config/worktree/duplicate-listener checks |
| `post` / `reply` | post a task or message (`--dry-run` prints it; `--legacy` for header format; `reply` requires `--parent`) |
| `listen --as ROLE [--once] [--interval 20..3600] [--dry-run]` | run the listener (default 60s) |
| `listen --include-history` / `--replay-since ISO` | opt-in backfill; by default existing comments are skipped on first start |
| `status [--as ROLE] [--json]` | queue, blocked reasons, dispatch counts |
| `retry --as ROLE TASK_ID` | re-queue a blocked/failed task (also approves `needs_approval` tasks) |

Stop with Ctrl+C; start the same command to resume. A task that was running when a listener died becomes `blocked`
(`review_required`): inspect the worktree, then `retry`. Completed tasks are never replayed. Defaults: `sonnet`; tiers cap
Claude's turns per call: simple 8, standard 16 (default), complex 24 (needs `retry` approval). `max_parallel_local` (1..4, default 2) limits
concurrent Claude calls per machine. There is no spend cap: AgentBoard does not track or limit cost.

## Safety model

- Author check uses the real GitHub `user.login`; the self-declared `from` must be in that login's configured roles.
  This is necessary, not sufficient, for zero trust.
- Message `allowed_paths` only narrow the role's configured paths.
- After every run the worktree diff is checked: any path outside the role, a secret-looking string, or a file over 1 MB blocks the task
  (evidence in `.agentboard-state/evidence/`). A dirty worktree blocks the next task instead of being reset.
- Workers get Read/Grep/Glob/Edit/Write plus Bash only for the role's `test_command`; `git push`, `gh`, `curl` are denied where the
  installed CLI supports `--disallowedTools`. The worker environment drops `GH_*`, `GITHUB_*`, `AWS_*`, etc. `--dangerously-skip-permissions` is never used.
  A text rule is not a sandbox; for stronger isolation run listeners in a container/VM. Reads of `~/.ssh`, `~/.aws`, `~/.config/gh`
  and `.env*` files are denied, but `test_command` runs code with your user's privileges.
- Same-role listeners on two machines are unsupported (no distributed lease). One listener per role per checkout (file lock).
- Reports are redacted by pattern, which is not perfect.

## Troubleshooting

- `claude: MISSING` / `claude CLI not found`: install Claude Code and run `claude auth login`.
- `gh auth: NEEDS LOGIN`: `gh auth login`.
- `author 'x' may not speak as 'y'`: maintainer runs `team add x --roles y`, commits, pushes; you `git pull`.
- Task blocked on permission: add the exact command to `claude.extra_allowed_tools` or `test_command`; don't bypass permissions.
- Missing worktree/branch mismatch: re-run `python agentboard.py setup --as ROLE`.
- GitHub rate limits/outages: handled with capped backoff; unsent reports stay in a local outbox.

## Tests

```bash
python -m unittest discover -s tests -v
python -m compileall -q agentboard.py tests
```

All tests are offline (mocked `gh` and Claude, real temporary git repos). There is no automated live GitHub/Claude test;
validate live with `doctor` then a `--once` run on a throwaway Issue.

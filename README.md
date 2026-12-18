# tooling

Developer tooling for the `arikkfir-org` hub: a Claude Code bundle for Claude Code on the web, the pull request
reviewer, and the organization pipelines every repository runs.

## Claude Code web bundle

A user-level configuration installed into `~/.claude` of every Claude Code on the web session
([design](docs/tooling/designs/phase-5-tooling.md)):

| File | Purpose |
| --- | --- |
| [`claude/CLAUDE.md`](claude/CLAUDE.md) | User-level instructions: tone, terseness, answer-first responses; then the house rules, `CONTRIBUTING.md` of `docs` whole, which [`scripts/house_rules.py`](scripts/house_rules.py) copies in after each change there |
| [`claude/settings.json`](claude/settings.json) | Registers the hooks; runs the repositories' checks, local git, read-only GitHub tools, the `gke` MCP server's read tools and the Cobranch connector's read tools without a prompt, denies the `gke` MCP server's write tools, and asks before a remote branch deletion or a switch that discards changes or resets a branch |
| [`claude/mcp.json`](claude/mcp.json) | MCP servers: `gke`, GKE's remote MCP server (`https://container.googleapis.com/mcp`), which reads the hub cluster as the environment's Google Cloud credential, `claude-code@` ([design](docs/tooling/designs/claude-code-cluster-access.md)) |
| [`claude/skills/cobranch/SKILL.md`](claude/skills/cobranch/SKILL.md) | Skill `cobranch`: how a session works on cobranch.app through the Cobranch connector alone, Git with a short-lived credential included ([design](docs/tooling/designs/phase-5-tooling.md#cobranch)) |
| [`claude/hooks/guard.py`](claude/hooks/guard.py) | `PreToolUse` (Bash): denies force-pushes/deletions of `main`/`master`, any push to `main` on cobranch.app and recursive deletion of `/` or `~`; asks before deleting any other remote branch and before a `git switch` that discards changes or resets a branch, in any spelling |
| [`claude/hooks/commit_message.py`](claude/hooks/commit_message.py) | `PreToolUse` (Bash): in `arikkfir-org` repositories, denies a `git commit` whose message breaks the commit rules (`CONTRIBUTING.md` in `docs`), and says what to fix |
| [`claude/hooks/format.py`](claude/hooks/format.py) | `PostToolUse` (Edit/Write): runs `gofmt` / `terraform fmt` on the written file and tells Claude when it changed |
| [`claude/hooks/add_repo.py`](claude/hooks/add_repo.py) | `PreToolUse` (`add_repo`, `register_repo_root`): attaches the `arikkfir-org` public repositories it lists without a prompt; the internal `fin`, a public one not listed and other owners' get the normal one |
| [`claude/hooks/git_hooks.py`](claude/hooks/git_hooks.py) | `SessionStart`, and `PostToolUse` after `register_repo_root`: points each `arikkfir-org` repository that commits hooks in `.githooks/` at them (`core.hooksPath`), so they run in cloud sessions too; any other repository's hooks stay off |
| [`claude/hooks/pull_request.py`](claude/hooks/pull_request.py) | `PostToolUse` (`create_pull_request`): after opening an `arikkfir-org` pull request, reminds the session to request `arikkfir-reviewer` and to link the Linear issue and design |
| [`claude/hooks/dockerd.py`](claude/hooks/dockerd.py) | `SessionStart`: in cloud sessions, starts the Docker daemon in the background, pulling from Docker Hub through `mirror.gcr.io` |
| [`claude/hooks/bundle.py`](claude/hooks/bundle.py) | `SessionStart` (async): in cloud sessions, installs the published bundle when it isn't the one installed, so sessions started from a cached environment or resumed after idling catch up |

### Using it

Set the environment's setup script (claude.ai/code → environment settings) to:

```bash
curl -fsSL https://storage.googleapis.com/arikkfir-claude/setup.sh | bash
```

`setup.sh` downloads the bundle it is pinned to, verifies its SHA-256, and installs it into
`${CLAUDE_CONFIG_DIR:-~/.claude}`: `CLAUDE.md` is replaced, hooks live in `hooks/arikkfir/` (replaced as a whole),
each skill in `skills/<name>/` (replaced as a whole, and removed once the bundle drops it), `settings.json` is merged with any existing settings (bundle values win), and `mcp.json`'s servers join Claude Code's
global config (`.claude.json`), replacing servers of the same name. Running it again changes nothing. If anything fails
it warns and exits 0, so a broken download never blocks a session; set `ARIKKFIR_CLAUDE_STRICT=1` to fail instead.

The environment runs its setup script once and starts later sessions from a snapshot of the result for about seven
days, and a resumed session skips it too. So `setup.sh` records the bundle it installed in `hooks/arikkfir/.bundle`, and
at every session start, resume and compaction `bundle.py` runs the published `setup.sh` in the background when it is
pinned to another bundle (log: `/tmp/arikkfir-claude.log`). Installs take turns under a lock and swap the hooks in
whole. Hooks and settings apply at once; Claude Code reads `CLAUDE.md` again at the next compaction or resume.

### Publishing

| Object | Cache | Notes |
| --- | --- | --- |
| `gs://arikkfir-claude/bundles/<sha256>.tar.gz` | immutable | content-addressed; never overwritten |
| `gs://arikkfir-claude/setup.sh` | `no-cache` | pinned to the newest bundle; uploaded after it |

Octomaton runs [`.tekton/ci.yaml`](.tekton/ci.yaml) as `ci` for pull requests and the merge queue, and
[`.tekton/publish.yaml`](.tekton/publish.yaml) as `publish` for pushes to `main` ([`.octomaton.yaml`](.octomaton.yaml)).
Both build and verify the bundle; only `publish` uploads, as ServiceAccount `ci-tooling-publish`, which only `main` may
use. `ci` runs as Tekton's default ServiceAccount and needs no Google Cloud access.
Uploads use `gcloud storage rsync --checksums-only`, so unchanged objects are not rewritten.

### No secrets

The bundle is public. What guards it:

1. `scripts/build.sh` archives committed files under `claude/` only (`git archive`), so untracked files never ship.
2. `scripts/verify.py` allows only `CLAUDE.md`, `settings.json`, `mcp.json`, `hooks/*.py` and, per skill,
   `skills/<name>/SKILL.md` with `.md` and `.py` files beside it, caps the size at 256 KiB,
   and rejects settings keys that exist to carry credentials (`env`, `apiKeyHelper`, …) and MCP servers' credentials
   (`headers`, `headersHelper`, `env`, `oauth`).
3. gitleaks scans the extracted bundle and the repository; any finding fails the pipeline.

## Pull request reviewer

Requesting a review from `arikkfir-reviewer` on a pull request runs an AI review: opencode with DeepSeek reviews the
pull request in its repository's checkout, cloning any other repository it needs, and `arikkfir-reviewer` posts one
review, with a thread per finding. Details are in the
[design](docs/tooling/designs/pr-reviewer.md).

| File | Purpose |
| --- | --- |
| [`reviewer/pipelinerun.yaml`](reviewer/pipelinerun.yaml) | The PipelineRun: its volume, ServiceAccount, sandbox, resources and timeouts, and task `review` |
| [`reviewer/review.task.yaml`](reviewer/review.task.yaml) | Task `review`, which Octomaton inlines: the `github` sidecar and six steps, the last of which, `report`, posts the review |
| [`reviewer/prompt.md`](reviewer/prompt.md) | The reviewer's instructions, with the `findings.json` schema |
| [`reviewer/opencode.json`](reviewer/opencode.json) | opencode's configuration: the model, no sharing, every tool allowed but subagents |
| [`reviewer/brief.py`](reviewer/brief.py) | Writes the model's first message: the prompt, then what every review reads first (the pull request, the house rules, the repository's rules, the changed files), so its turns go to the review |
| [`reviewer/state.py`](reviewer/state.py) | Writes `pr.json`: the pull request, its files, and the conversation, reviews and threads of people with write access only |
| [`reviewer/findings.py`](reviewer/findings.py) | Checks `findings.json` against the diff and the earlier findings |
| [`reviewer/report.py`](reviewer/report.py) | Posts the review as `arikkfir-reviewer`, through [`reviewer/github.py`](reviewer/github.py) |
| [`reviewer/github_proxy.py`](reviewer/github_proxy.py) | The review task's `github` sidecar: serves GitHub's API (reads only) and git fetches to the model on `127.0.0.1:8080`, adding the run's token, which the model never sees |

Pipeline `review` is an organization pipeline, declared once in this repository's `.octomaton.yaml` (below), so every
repository has it. Octomaton reads `reviewer/pipelinerun.yaml` and its Task from this repository's default branch, and the scripts
and the prompt run from the default branch too: the `clone` step extracts `reviewer/` from it, and the `report` step
clones its own copy, in its own container. So no pull request, here or elsewhere, changes its own review; a change here
takes effect once merged.

Every step, the model's included, runs in the reviewer image, `me-west1-docker.pkg.dev/arikkfir/images/reviewer`
(opencode and the tools the [design](docs/tooling/designs/pr-reviewer.md#opencode) lists), built from
[`reviewer/image`](reviewer/image) and published by `reviewer-image` ([`.tekton/reviewer-image.yaml`](.tekton/reviewer-image.yaml))
on a push to `main` that changes it; `reviewer-image-check` builds it for a pull request that changes it.
Task `review` runs its `main` tag and pulls it for every pod, so a change there reaches the next review. Octomaton mints the run's token for every repository of the organization, reading code and pull
requests only. In `review`, only the `clone` step, which runs before the model and also writes `pr.json`, and the
`github` sidecar mount it, so the model reads other repositories' code and pull requests (an internal one's too) through the sidecar,
never with the token. `arikkfir-reviewer`'s token is in the `report` step's container alone, which starts its work once
the model's steps are done and takes nothing from the volume but `findings.json`.

## Docs site

`docs.dev.kfirs.com` is one URL space composed from every repository: the `docs` repository's whole tree and every other
repository's `docs/` directory, each published to its own layer of `gs://arikkfir-docs/.layers/<repository>/`. Details
are in the [design](https://docs.dev.kfirs.com/hub/designs/docs-site-composition.md).

| File | Role |
| --- | --- |
| [`docs-site/check.yaml`](docs-site/check.yaml) | Pipeline `docs` (check `Docs`), as `docs-reader`: composes the change's docs with the other layers and checks them |
| [`docs-site/publish.yaml`](docs-site/publish.yaml) | Pipeline `docs-publish`, as `docs-publisher` (`main` only): mirrors the repository's layer, then runs the same checks |
| [`docs-site/compose.py`](docs-site/compose.py) | Maps the repository's files to site paths, reports reserved names and collisions, and writes the composed site |
| [`docs-site/links.lua`](docs-site/links.lua) | Checks that relative links resolve in the composed site (`pandoc lua`) |

Both are organization pipelines; their runs take `docs-site/` from this repository's default branch, never from the
change under test.

## Linear check

Check `Linear` passes a pull request that Linear links to an issue, or that carries the label `skip-linear`, and fails
any other; every repository's default branch requires it ([design](docs/tooling/designs/linear-check.md)).

| File | Role |
| --- | --- |
| [`linear/check.yaml`](linear/check.yaml) | Pipeline `linear` (check `Linear`), in a sandboxed pod: takes `linear/` from this repository's default branch, then runs the check with Secret `linear-api-key` |
| [`linear/check.py`](linear/check.py) | Reads the pull request's labels from GitHub and asks Linear for the issues attached to its address, again every 10 seconds for up to 2 minutes; passes merge groups without asking |

It never fetches the pull request's code. Its runs take `linear/` from this repository's default branch, like the docs
site's.

## Organization pipelines

This is the hub's organization repository: Octomaton's `OCTOMATON_ORGANIZATION_REPOSITORY` names it. The pipelines
under `organization.pipelines` in [`.octomaton.yaml`](.octomaton.yaml) run in every repository of `arikkfir-org`, this
one included. Octomaton reads them from `main`, so a pull request can't change them, and no repository can replace one.
Their runs belong to the repository they run for: its namespace, checks and token.

| Pipeline | Check | Runs when |
| --- | --- | --- |
| `review` | `AI Review` | a review is requested from `arikkfir-reviewer` |
| `docs` | `Docs` | pull requests and merge groups |
| `docs-publish` | `docs-publish` | pushes to `main` |
| `linear` | `Linear` | pull requests: opened, reopened, new commits, edits and label changes; merge groups, which pass without asking |

`organization.commands` enables Octomaton's built-in `/rerun [check...]` for every repository without a `commands`
section of its own: a commenter in its allow-list (`arikkfir`) re-runs a pull request's failed checks, or the named
ones ([comment commands](https://docs.dev.kfirs.com/octomaton/designs/comment-commands.md)).

## Development

```bash
python3 -m unittest discover -s tests   # hook and reviewer tests (format tests need gofmt)
sh scripts/build.sh                      # needs a commit: the bundle is built from HEAD
python3 scripts/verify.py
bash tests/test_setup.sh                 # end-to-end install test against a local HTTP server
sh tests/test_links.sh                   # docs-site/links.lua against a composed site (needs pandoc)
shellcheck setup/setup.sh scripts/build.sh tests/test_setup.sh
```

# Phase 5: Claude Code tooling

**Goal**: every Claude Code on the web session starts with the same user-level configuration: response style and the
house rules (`CLAUDE.md`), safety and quality hooks, and permissions for routine commands. It is published publicly from
[arikkfir-org/tooling](https://github.com/arikkfir-org/tooling), and no secrets can enter it.

## Design

```mermaid
flowchart LR
  HR[arikkfir-org/docs<br/>CONTRIBUTING.md] -- "scripts/house_rules.py,<br/>in a pull request" --> C
  subgraph repo[arikkfir-org/tooling]
    C[claude/<br/>CLAUDE.md, settings.json,<br/>mcp.json, hooks/*.py, skills/]
    S[setup/setup.sh]
  end
  repo -- push to main --> SB[Octomaton] --> TK[Tekton publish<br/>build, verify,<br/>gitleaks, upload]
  TK --> B[(gs://arikkfir-claude<br/>bundles/&lt;sha256&gt;.tar.gz<br/>setup.sh)]
  E[Claude Code on the web<br/>environment setup script] -- "curl …/setup.sh | bash" --> B
  E --> H["~/.claude<br/>CLAUDE.md, settings.json,<br/>hooks/arikkfir/, skills/"]
```

## Bundle

| File | Purpose |
| --- | --- |
| `CLAUDE.md` | The response style: lead with the answer; answer only what was asked; one to three lines by default; "Yes" or "No" first; findings without their evidence, in plain terms; terse, plain language; no preaching or hedging; Linear keys as links. Then the house rules, whole ([below](#house-rules)) |
| `settings.json` | Registers the hooks. Allows the repositories' checks, local git, the read-only GitHub tools, the `gke` MCP server's read tools and the Cobranch connector's read tools (`get_*`, `list_*`, `read_*`, `count_*` and a few named ones) without a prompt, denies that server's write tools, and asks before a push that deletes a branch or a switch that discards changes or resets a branch |
| `mcp.json` | MCP servers: `gke`, GKE's remote MCP server, which reads the hub cluster ([cluster and docs access](claude-code-cluster-access.md)) |
| `skills/cobranch/SKILL.md` | Skill `cobranch`: how a session works on cobranch.app through the account's Cobranch connector alone, with no API key ([below](#cobranch)) |
| `hooks/guard.py` (`PreToolUse`, Bash) | Denies force-pushes and deletions targeting `main`/`master` (explicit, `HEAD`, or the checked-out branch), any push to `main` of a repository on cobranch.app, and recursive deletion of `/` or the home directory. Asks, even where an allow rule matches, before deleting any other remote branch and before a `git switch` that discards changes or resets a branch, however its options are spelled |
| `hooks/commit_message.py` (`PreToolUse`, Bash) | In `arikkfir-org` repositories, denies a `git commit` whose message breaks the commit rules of `CONTRIBUTING.md`, listing what to fix |
| `hooks/add_repo.py` (`PreToolUse`, the remote-session server's `add_repo` and `register_repo_root`) | Allows attaching one of the `arikkfir-org` public repositories it lists without a prompt; `fin` and any repository not listed still ask |
| `hooks/format.py` (`PostToolUse`, Edit/Write) | Formats the written `.go` / `.tf` file with `gofmt` / `terraform fmt` when installed, and tells Claude if the file changed or failed to parse |
| `hooks/pull_request.py` (`PostToolUse`, `create_pull_request`) | After an `arikkfir-org` pull request opens, reminds the session to request `arikkfir-reviewer` and to link the Linear issue and design |
| `hooks/git_hooks.py` (`SessionStart`; `PostToolUse`, `register_repo_root`) | In cloud sessions, points each `arikkfir-org` repository that commits hooks in `.githooks/` at them (`core.hooksPath`); any other repository's hooks stay off, as git leaves them |
| `hooks/dockerd.py` (`SessionStart`) | In cloud sessions, starts the Docker daemon in the background, pulling from Docker Hub through `mirror.gcr.io` |
| `hooks/bundle.py` (`SessionStart`, async) | In cloud sessions, runs the published `setup.sh` in the background when it is pinned to a bundle other than the installed one (`hooks/arikkfir/.bundle`), so sessions started from a cached environment or resumed after idling catch up |

Hooks are stdlib-only Python, fail open (a bug never blocks the session) and are covered by tests.

`commit_message.py`, `add_repo.py`, `pull_request.py`, `git_hooks.py`, `dockerd.py`, `guard.py`'s questions, the permissions and the new `CLAUDE.md` rules come with ENG-51 (arikkfir-org/tooling#11 to #17): each is live once its pull request merges and a session installs the new bundle.

`bundle.py` comes with arikkfir-org/tooling#21.

`rm -r` stops asking with arikkfir-org/tooling#31.

Skills (`claude/skills/<name>/`, installed to `~/.claude/skills/<name>/`) come with arikkfir-org/tooling#53, with `octomaton-release`, the first; that skill went away in the next pull request, since a Claude Code session may not create GitHub releases, and Octomaton's release notes are GitHub's generated ones. `cobranch` comes with ENG-435.

### Cobranch

Sessions reach cobranch.app through the account's Cobranch connector alone: its tools for everything but Git, and for Git a password from its tool `create_git_credential`, for one repository and an hour at most. Skill `cobranch` says how. A credential helper, configured once per session, reads each repository's credential from a file of its own, so the password never sits on a command line, in a remote URL, in Git's config or in a commit, and `git push` stays the plain command the allow list covers.

```mermaid
sequenceDiagram
  participant S as Session
  participant C as Cobranch connector
  participant F as ~/.cobranch-git/ORG/REPO
  participant G as Cobranch Git server
  S->>C: create_git_credential(org, repo, access)
  C-->>S: url, username, password, for an hour at most
  S->>F: Write tool, then chmod 600
  F-->>S: Git's credential helper reads it
  S->>G: git clone, fetch or push url, with it
  G-->>S: accepted, as the person who connected the connector
  Note over S,G: once it expires, Git is refused: ask again and overwrite the file
```

The connector acts as the person who connected it, and so does every credential it gives: the owner accepted that a session's branches, pushes and reviews are recorded as theirs, as on GitHub. It replaces the organizations' API keys that sessions read from Secret Manager before.

A `write` credential carries that person's rights, and where they may bypass `main`'s merge requirements, as the owner may, cobranch.app takes a push straight into `main`. So `guard.py` denies any push to `main` of a repository on cobranch.app: a refspec naming it (`main`, `HEAD:main`, `x:refs/heads/main`) or matching it (`refs/heads/*`, `:`), a push of a checked-out `main`, `--all`, or a push naming no refspec where the remote's push refspecs or `push.default=matching` send `main`, to a remote or URL with any push URL on cobranch.app, after `pushurl`, `insteadOf` and `pushInsteadOf`. A dry run passes.

## House rules

The house rules, [`CONTRIBUTING.md`](../../CONTRIBUTING.md) of `docs`, are the second half of `CLAUDE.md`, under `# House rules`, so a session has them in context from its first turn instead of fetching the page, and one file holds both. `docs` stays their source: a change merged there is followed by a pull request here that copies in the page of its merge commit, from GitHub, since `docs` is public.

```bash
curl -fsS https://raw.githubusercontent.com/arikkfir-org/docs/<commit>/CONTRIBUTING.md | python3 scripts/house_rules.py -
```

Not from the docs site's bucket, which `docs-publish` updates only after the merge: a copy made before then finds the old page, and the script reports nothing to change.

`scripts/house_rules.py` keeps `CLAUDE.md` up to `# House rules` and replaces the rest with the page: its title becomes `# House rules`, a comment says where to change it, and its relative links, which mean nothing outside the site, become the site's URLs (`https://docs.dev.kfirs.com/<path>.md`), as the house rules link a page from outside it. Links to its own headings stay, and so do code spans and blocks. Running it again on the same page changes nothing. The style's review-thread notes went away with the copy: the house rules' "Answering a review" says all of them.

The house rules name the docs site and its bucket, which the rest of the bundle never does. Their names are public already, in the public `docs` repository's copy of the page; the site and the bucket themselves stay private. `CLAUDE.md` grows to about 34,000 characters, under 40,000, the least size at which Claude Code warns that a `CLAUDE.md` is large (more with a larger context window).

The house rules in `CLAUDE.md` come with ENG-227 (arikkfir-org/tooling#59).

## Installation in a session

The environment's setup script runs before Claude Code starts:

```bash
curl -fsSL https://storage.googleapis.com/arikkfir-claude/setup.sh | bash
```

Claude Code in cloud sessions is started with the launcher's settings file and all default setting sources, so the
user-level files written into `~/.claude` are loaded like on a workstation.

`setup.sh` is pinned at build time to one content-addressed bundle. It downloads it, checks the SHA-256, installs
`CLAUDE.md`, replaces `hooks/arikkfir/` as a whole and each skill's `skills/<name>/` as a whole (recording their names in
`hooks/arikkfir/.skills`, so a skill the bundle drops is removed), merges `settings.json` into any existing settings (bundle values
win), adds `mcp.json`'s servers to Claude Code's global config (`.claude.json`), replacing servers of the same name,
and records the bundle it installed in `hooks/arikkfir/.bundle`. Running it twice changes nothing. On any failure
it warns and exits 0, because a failed setup script would stop the session from starting; `ARIKKFIR_CLAUDE_STRICT=1`
makes failures fatal.

The environment runs its setup script once and starts later sessions from a snapshot of the result for about seven
days, and a session resumed after idling skips it too, so sessions would keep the bundle their environment was cached
with. `bundle.py` closes that gap: at every session start, resume and compaction it reads the bundle the published
`setup.sh` is pinned to and, when that isn't the recorded one, runs that `setup.sh` in the background. Because installs
now run in live sessions, `setup.sh` holds a lock (`hooks/.arikkfir.lock`) from its first write until it exits, so
overlapping installs take turns, and it stages the new hooks and swaps them in, so a hook that fires meanwhile finds the
old set or the new one. New hooks and settings apply at once; Claude Code reads `CLAUDE.md` again at the next
compaction or resume.

## Publication

| Pipeline (`.octomaton.yaml`) | PipelineRun | Trigger | Steps |
| --- | --- | --- | --- |
| `ci` (check `Continuous Integration`) | `.tekton/ci.yaml` | pull requests, merge queue | `build`; `lint` (shellcheck); `test` (unit tests, `verify.py`, the end-to-end install test); `links` (`docs-site/links.lua` against a composed site); `scan` (gitleaks over the bundle and the repository) |
| `publish` | `.tekton/publish.yaml` | push to `main` | `build`; `verify`; `scan` (gitleaks over the bundle); `upload`, as `ci-tooling-publish` |

Uploads go bundle first, then `setup.sh`, so the published setup script never points at a bundle that isn't there.
Bundles are immutable (`Cache-Control: immutable`); `setup.sh` is `no-cache`. Both use
`gcloud storage rsync --checksums-only`, so re-publishing unchanged content is a no-op.

## No secrets

| Guard | Stops |
| --- | --- |
| `git archive` of committed `claude/` only | Untracked or ignored local files |
| `verify.py` allowlist (`CLAUDE.md`, `settings.json`, `mcp.json`, `hooks/*.py`, `skills/<name>/SKILL.md` with `.md` and `.py` beside it), 256 KiB cap | Unexpected files, binaries, archives |
| `verify.py` rejects `env`, `apiKeyHelper` and other credential-bearing settings keys, and MCP servers' `headers`, `headersHelper`, `env` and `oauth` | Credentials configured through settings or MCP servers |
| gitleaks over the extracted bundle and the repository | Tokens and keys in allowed files |

## Access

Bucket `arikkfir-claude` and its grants are `kfirs/infra`'s ([root gcp, Buckets](https://cobranch.app/kfirs/infra/blob/main/docs/terraform/gcp.md#user-content-buckets)):

| Principal | Role | On |
| --- | --- | --- |
| `allUsers` | `roles/storage.legacyObjectReader` (no listing) | `arikkfir-claude` |
| `ci-tooling/ci-tooling-publish` (Workload Identity; `main` only, see Octomaton's [tenancy and identity](../../octomaton/designs/phase-2-octomaton.md#tenancy-and-identity)) | `roles/storage.objectUser`, `roles/storage.legacyBucketReader` | `arikkfir-claude` |

## Decisions

| Decision | Why | Rejected |
| --- | --- | --- |
| Content-addressed bundles + pinned `setup.sh` | Atomic updates: no window where the script and the bundle disagree | Overwriting `bundle.tar.gz` and a checksum file |
| Fail-soft setup | A broken download must not block every session | Fail hard by default |
| Python hooks | Reliable JSON and shell tokenizing without `jq` | Bash hooks with `jq` |
| Hooks in `hooks/arikkfir/` | The bundle can replace its own hooks without touching others | Mixing with user hooks |
| Permissions in the bundle | Routine commands stop prompting in every session at once, and a test keeps every command the repositories forbid out of the allow list | A `.claude/settings.json` per repository, one copy each to keep in step |
| `rm -r` runs without asking | Sessions run in throwaway sandboxes, where whatever a recursive delete removes can be rebuilt; `guard.py` still denies deleting `/` or the home directory | Ask rules for `rm -r` |
| Commit rules checked before the commit runs (`PreToolUse`) | The session rewrites the message while that is free, in every `arikkfir-org` repository, with nothing installed per repository | A `commit-msg` git hook copied into every repository; a CI check, whose fix needs a force-push |
| `add_repo.py` keyed to the remote-session server's exact tool names and the organization's public repositories it lists | It grants permission: a same-named tool from another server, `fin`, or another organization's repository keeps the normal prompt. The hooks that only remind or configure match the tool from any server | A broad `mcp__.*__add_repo` matcher, or every `arikkfir-org` repository |
| Work-losing git commands also asked about by `guard.py` | A glob can't tell `git switch -qf` from `git switch -c feature`, and a rule ending in `:*` is a trailing wildcard, not a literal colon; `guard.py` parses the command, clusters and `:branch` refspecs included. The ask rules stay for when the hook fails open | Ask rules alone |
| `dockerd` started without waiting for it | Session start stays as fast as before; the first `docker` command waits instead | Waiting for the daemon in the hook |
| The house rules copied into `CLAUDE.md` by a script, in a pull request after each change to them | A session starts with every rule in context; the copy is reviewed like any change to the bundle, and the bundle stays the content of one commit | Linking the page and trusting sessions to read it, which they skipped; fetching the page in `build.sh`, which would ship what no pull request showed and still wait for a push here; a `SessionStart` hook fetching it, which fails open into a session without them; a check comparing the copy with `docs`'s `main`, which would turn every open pull request here red at each change to the rules |
| Git's password for cobranch.app in a file per repository, read by a credential helper | The connector answers the password into the session, which has to hand it to Git somehow; a file of mode 0600 outside every repository keeps it off command lines, remote URLs, Git's config and commits, and `git push` stays plain | `GIT_ASKPASS` on each command, which the allow list's `git push *` doesn't cover; the password in the remote URL, which Git keeps in `.git/config`; an organization API key in Secret Manager, as before: long-lived, shared by every session and rotated by hand |
| The Cobranch connector's read tools allowed without a prompt: `get_*`, `list_*`, `read_*`, `count_*`, `find_files`, `blame_file`, `check_username` and `whoami` | Cobranch marks a tool read-only when its REST operation is a GET, and these are all the GETs but the `admin_*` tools; they only read, as the GitHub and `gke` read tools the bundle already allows. The rules name the tools `mcp__cobranch__*`: a client prefixes a connector's tools with the connector's name on the account, `cobranch`, so a connector saved under another name matches none of them, and the rules follow a rename Every other tool asks: `create_git_credential`, the writes, and `admin_*`, which run the installation | Allowing the whole connector; allowing `admin_*`'s reads too |
| `guard.py` denies pushes to `main` on cobranch.app only | There a session's credential may carry a bypass of `main`'s merge requirements. On GitHub, `arikkfir-org`'s `Merge commits` ruleset, which nobody bypasses, already refuses any push to the default branch outside a pull request; elsewhere a push to `main` may be how a repository works | The skill's instruction alone, which nothing enforces; denying pushes to `main` on every host |
| Skills shipped in the bundle, one directory each | A procedure every session may be asked to run lives in one place, updated with the bundle; a skill's files are allowlisted like the hooks, so the public bundle stays free of secrets | A skill committed in `octomaton`, which a session would have to attach first; a slash command |

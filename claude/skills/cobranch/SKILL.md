---
name: cobranch
description: Work on cobranch.app (Cobranch) through the Cobranch connector, with no API key - clone, fetch and push its repositories with a short-lived Git credential, and read or change its branches, reviews, issues, jobs and deliveries with the connector's tools.
---

# Cobranch

Sessions reach cobranch.app through the account's Cobranch connector alone (tools `mcp__cobranch__*`: the prefix is the connector's name on the account, `cobranch`). There is no API key: don't look for one, and don't ask for one.

## Who you act as

The connector acts as the person who connected it, and so does every Git credential it gives. Every branch, push, message and review a session makes there is recorded as theirs.

## Operations

- Everything but Git goes through the connector's tools. Those that only read run without a prompt: `get_*`, `list_*`, `read_*`, `count_*`, `find_files`, `blame_file`, `check_username` and `whoami`. The rest ask first: `admin_*`, which run the installation, and every tool that changes something.
- No tool writes a file or a commit: code changes go through Git, below.
- A refused call answers a problem whose `code` names what went wrong. `organization.not_found` and `repository.not_found` also mean the caller may not see it.

## Git

`create_git_credential` answers a repository's Git `url`, a `username` and a `password` for its Git over HTTPS, acting as the caller, for an hour at most. Ask with `access` `read` to clone and fetch, and `write` only to push. It is one repository's alone, and the connector's tools and the REST API refuse it.

Once per session, have Git read each repository's credential from a file of its own:

```bash
git config --global credential.https://git.cobranch.app.useHttpPath true
git config --global credential.https://git.cobranch.app.helper '!f() { test "$1" = get || return 0; p=$(sed -n "s/^path=//p"); cat "$HOME/.cobranch-git/${p%.git}"; }; f'
```

Then, for each repository:

1. `(umask 077 && mkdir -p ~/.cobranch-git/<org>)`, and call `create_git_credential` with its `org` and `repo`.
2. Write the answer with the Write tool to `~/.cobranch-git/<org>/<repo>`, then `chmod 600` it:

   ```text
   username=<username>
   password=<password>
   ```

3. Clone, fetch and push the answer's `url` as it is, such as `git clone https://git.cobranch.app/<org>/<repo>.git`.
4. When Git refuses (`Authentication failed`, or `403` on a push with a `read` credential), ask for another and overwrite the file.
5. Delete the file once the work is done.

Never print the password, and never put it on a command line, in a remote URL, in Git's config, in a commit or in a file inside a repository.

## Branches

- Every change is a branch, pushed to the repository and merged into `main` by Cobranch. Never push to `main`: a `write` credential carries the person's own rights, and those may let a push skip `main`'s merge requirements. The bundle's `guard.py` hook denies such a push, however it is spelled.
- Give every branch a description right after its first push, and keep it true as the branch changes: `set_branch_description`, with the description's `version` from `get_branch` as `ifMatch`. Shape it like a pull request's description: what changes and why, what merging it does, its risks.
- Link a branch as `https://cobranch.app/<org>/<repo>/branches/<branch>`.
- `get_branch` answers its checks, reviews and what a merge still needs. To wait for a change, pass its `etag` as `ifNoneMatch` with `waitSeconds`.

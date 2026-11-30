---
name: git
description: Run task-scoped Git commit, alias.codex maintenance, branch, force-create, push, and recovery workflows. Use for commits, alias.codex install, uninstall, or doctor, branch creation or switching, explicit git switch -C, current-branch or exact refspec pushes, and partial Git workflow recovery; not for incidental read-only Git inspection.
---

# Git Workflow

Apply the current user and repository instructions before changing Git state. Run the requested branch, commit, and push steps in order. Each step needs its own authorization.

## Commit

Inspect the working tree and index. Stage one related unit of work by path, then verify the final status and staged diff.

```sh
git status --short --branch
git diff
git diff --staged
git add -- <path>...
git status --short
git diff --staged
```

Commit only when the staged scope matches the request. Preserve unrelated changes. Run the narrowest additional check the change needs. If a check fails, fix it or report what blocks the commit. Skip a check only with user approval or when it is disproportionate to the change. Explain unavailable or skipped checks and proceed only when the remaining risk permits. Recheck status and staged scope if intervening work may have changed them.

Follow the applicable commit-message rules. Use a subject under 120 characters or the repository's stricter limit. By default, choose the most specific of `feat`, `fix`, `refactor`, `docs`, `test`, `perf`, `style`, `build`, `ci`, or `chore`. Write `type: detailed subject` and a bullet body describing the change and checks. Omit literal `\n`, shell syntax, delimiter text, and unnecessary blank lines.

Once verified, create the message and commit in one shell execution.

```sh
message_id=$(git codex message create --stdin <<'EOF'
fix: describe the staged change

- Describe the change and verification evidence.
EOF
) &&
  printf 'message_id=%s\n' "$message_id" &&
  git codex commit "$message_id"
```

Creation validates the message and must succeed before commit. Keep the printed ID for recovery if the draft remains. If `git codex` is unavailable, report it and ask for installation authority or a manual workflow. Read [message lifecycle](references/message-lifecycle.md) for manual edits, retained drafts, and exit codes.

## Branch

Use the requested branch name and start point.

```sh
git switch -c <branch> <start-point>
git switch <branch>
```

Use `git switch -C <branch> <start-point>` only with explicit force-create authority. Check the branch, start point, existing target ref, working tree, and other worktrees first. Preserve uncommitted changes and other refs. Read [branch conventions](references/branch-conventions.md) for naming rules, collisions, or a force-create.

## Push

Use the authorized push form. Use `-u` to set upstream when requested and an explicit refspec when source and destination differ. Ask before choosing a refspec that the request or repository rules leave unresolved.

```sh
git push -u <remote> <branch>
git push <remote> <local-source>:<remote-destination>
```

Keep `wip` as a temporary local branch name. Publish its commits only to an approved remote branch with a different name, using an explicit refspec such as `git push origin wip:refs/heads/feature/review`. If the destination is missing, ask before pushing. Never push to the remote branch `wip`. Preserve the local `wip` name.

Run a resolved, permitted target directly. Use the exit status and output when they clearly identify the result.

## Maintenance and recovery

- For an explicit alias install, uninstall, or doctor request, follow [alias maintenance](references/alias-codex.md) and use its command result.
- After failure, interruption, or an unclear result, use [recovery](references/recovery.md). Identify which steps completed and inspect the state needed to resume. Preserve completed work and report each requested step separately.

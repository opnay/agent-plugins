# Branch conventions

Read this reference when a prefix, ticket, repository rule, or branch collision affects the requested branch operation.

## Apply the owning rule

Apply the repository rule and any explicit user override allowed by instruction priority. When no rule decides the name, use the user's exact name or a documented environment convention. Preserve the spelling of an exact supplied name.

Derive a name only when the owning rule supplies its prefix, identifier, slug rule, and collision behavior. If a required input is missing, ask for it.

## Existing branches

Before switching to, reusing, or force-creating an existing branch, inspect only the relevant state:

```sh
git branch --all --verbose --no-abbrev
git status --short --branch
git worktree list --porcelain
```

- Existing local branch: confirm its commit and working-tree compatibility.
- Remote-tracking branch only: confirm the requested local name before creating a tracking branch.
- Another commit or worktree owns the name: report the conflict. Do not reset, rename, delete, or force-create it without explicit authority.
- `git switch -C`: confirm the exact branch and start point; retain the existing object ID before an authorized reset.

`git switch -C` does not authorize `--force`, `--discard-changes`, branch deletion, or force push.

## Push policy

A prefix does not choose a start point or push destination. Run a supplied push form or exact refspec directly when it complies with the applicable rules.

For local `wip`, use an explicit refspec to an approved branch name other than `wip`. `git push origin wip:main` publishes to `main` and leaves local `wip` in place. Use that form only when the request or repository rules select `main` and permit publishing there. If a routine push from `wip` has no destination, ask for one rather than applying a same-name or default mapping.

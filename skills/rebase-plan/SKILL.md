---
name: rebase-plan
description: Rebase the draft plan for a local issue tracked in `git vibe` onto the current tip of the branch it was made for, given its issue number — updates the base commit, paths, and line numbers in `.gitvibe/plans/<N>-plan.md` in the repository's primary checkout without planning the issue again. Use when the base branch has moved since the plan was drafted, or when asked to rebase a plan, update its base, or refresh a stale plan. Never implements the plan and never rebases git branches.
---

# rebase-plan

Move an existing draft plan to a newer base commit. The plan's intent stays the same: carry over every target that still applies, and replan only what the new commits affected.

**This skill only updates the draft plan.** Its sole output is the plan file `$tracker_root/.gitvibe/plans/<N>-plan.md` (see "Locate the working checkout and the draft plan"). Do not edit any other file in the repository, do not create, move, merge, or rebase branches, do not commit, do not fetch, and do not post comments to the issue.

## Issue number is required

The skill must be invoked with a git-vibe issue number (e.g. `/gitvibe:rebase-plan 42`). If the request does not include one, tell the user the issue number is required and stop. Do not ask which plan to rebase and do not pick one from `git vibe list`.

## Preflight — is git-vibe available here?

This plugin can be installed globally, so it may run in a repo that has nothing to do with git-vibe. **Before any other step**, run `git vibe list`. Every failure below exits 1; match on the message:

- **`git: 'vibe' is not a git command. See 'git --help'.`** — the git-vibe CLI is not installed. Tell the user git-vibe is not available and stop.
- **``error: gitvibe not initialised — run `git vibe init` first``** — the CLI is installed but this repo has no git-vibe database. Tell the user, mention that `git vibe init` would set it up, and stop. Do **not** run `git vibe init` yourself.
- **`error: not inside a git repository`** — say so and stop.
- **Exit 0** — git-vibe is available; continue. (`No issues found.` is a valid exit-0 result, not an error.)

Then run `git vibe plan check --help`:

- **`error: unrecognized subcommand 'plan'`** (exit 2) — this git-vibe is too old to check plans. Tell the user to update git-vibe and stop.
- **Exit 0** — continue.

In every failure case, stop and report. Do not fall back to GitHub issues, a TODO file, or any other tracker, and do not guess at issue content.

## Locate the working checkout and the draft plan

After preflight, run `git rev-parse --show-toplevel` and `git worktree list --porcelain` to identify the current checkout and any checkout already assigned to issue `N`. Use the worktree selected for this run or explicitly assigned to the issue, including one set up manually. If you started in a different checkout and can identify the issue's worktree, run subsequent commands from that worktree. If several worktrees could be the assigned one and the session does not identify which to use, ask the user to choose.

Resolve the shared tracker root from this checkout:

```sh
common_dir=$(git rev-parse --path-format=absolute --git-common-dir)
common_dir=$(cd "$common_dir" && pwd -P)
tracker_root=$(dirname "$common_dir")
```

This is the same root GitVibe uses for its database and the GUI's draft plan lookup — the primary checkout, even when you work in a linked worktree. For issue `N`, use the absolute path `$tracker_root/.gitvibe/plans/N-plan.md` (`$plan_file` below) for every draft plan operation. Keep running commands from the working checkout and pass the absolute file path to commands that read the draft.

## Rebasing the plan for issue #N

0. Run the **Preflight** above. If git-vibe is unavailable, stop.
1. **Load the draft.** Run `git vibe show N`, then read `$plan_file` in full, and read `../fix-issue/templates/fix-plan.md` for the plan's structure and block rules.
   - If the file does not exist, stop. If the issue already has an accepted plan, explain that its base is fixed and it cannot be rebased. Otherwise say there is no draft and suggest the `plan` skill (`/gitvibe:plan N`).
   - If the draft has no `gitvibe-plan` block (the older format), stop and suggest refining it with the `plan` skill, which converts it.
   - Run `git vibe plan check "$plan_file"`. If it does not exit 0, report the output and stop: coordinates that are wrong at the old base cannot be carried to a new one.
2. **Resolve the new base.** The old base is the block's `base_commit`.
   - Use the block's `base_branch`. If the user named a different branch for this rebase, use that one and record it as the new `base_branch`. If the block has no `base_branch` and the user named none, ask which branch the plan is for and record the answer. Do not infer it from the checked-out branch.
   - Resolve the full commit ID with `git rev-parse --verify '<base_branch>^{commit}'`, where `<base_branch>` is the full `refs/heads/…` ref. If it does not resolve, report it and stop. This is the local branch; do not substitute its remote-tracking branch.
   - Use this commit ID for the rest of the run, even if the branch moves again.
   - If it equals the old base, tell the user the plan is already current and stop. Leave the file as it is.
   - Run `git merge-base --is-ancestor <old> <new>`. Exit 1 means the branch's history was rewritten or a different branch was chosen; continue, but say so in the report. On any other non-zero exit, report the error and stop.
3. **Classify every target** as kept, shifted, or a conflict, following "Carrying targets over".
4. **Review what else changed.** Read `git log --oneline <old>..<new>` and the diff between the two commits for changes that affect the plan outside its targets: changed signatures or types it relies on, callers it did not account for, code it planned to add that now exists, or tests it depends on. Treat an item whose approach no longer holds as a conflict even if its coordinates carry over cleanly.
   - If the new commits appear to have fixed the whole issue already, show the evidence, leave the draft untouched, and ask the user how to proceed.
5. **Resolve conflicts with the user.** For each one, show what the plan intended, what changed, and the revision you propose. Replan only the affected items, reading code at the new base, and wait for the user's agreement. Do not guess, and do not drop an item without agreement. If there are no conflicts, continue without asking.
6. **Build the rebased plan in a temporary file** outside the repository (`mktemp`), leaving `$plan_file` untouched:
   - Set `base_commit` to the new base and update every path and coordinate together. Never mix coordinates from two commits.
   - Keep item ids and target ids stable while they describe the same work. Give new targets fresh ids and never reuse the id of a dropped target.
   - Update prose, excerpts, and diagrams that describe code the new commits changed, including the current state, edge cases, and verification. Leave the rest of the wording alone.
   - Every P-item in the prose must be in the block with the same meaning, and the other way round.
7. **Check, then replace.** Run `git vibe plan check <temporary file>` from the working checkout (see "Checking the plan"). Once it exits 0, confirm `$plan_file` still has the contents you read in step 1; if it changed in the meantime, stop and tell the user. Then replace its contents with the temporary file's and delete the temporary file.
8. **Report and stop.** Give the user:
   - the old and new base commits and the branch;
   - which targets were kept, shifted, replanned, or dropped, and any check warnings;
   - whether the issue's checkout contains the new base (see "The issue's branch").

   If the rebase was requested while working in the `plan` or `fix-issue` skill, return to its discussion step with the rebased plan. Otherwise tell the user the plan is at `$plan_file` (the absolute path) and that `implement-plan N` will implement it. A rebase is not acceptance of the plan: do not start implementing.

## Carrying targets over

List the files that changed, with renames detected:

```sh
git diff --no-ext-diff --find-renames --name-status <old> <new>
```

If a target's file is not listed, keep the target as it is. For a file that is listed, use the target's operation:

| Operation | Carries over when | Otherwise |
|---|---|---|
| `modify` | The target's lines or insertion point are untouched (see below). Update `path` if the file was renamed. | Conflict |
| `modify_binary`, `delete` | The file was only renamed, with identical content. Update `path`. | Conflict |
| `rename` | `path` still exists and `new_path` is still free. | Conflict |
| `add` | `path` is still free. | Conflict |

Rename detection is a guess based on similarity. Before following one, confirm that the new file is the old one's successor.

For a `modify` target in a changed file, read the hunks without context, giving both paths if the file was renamed:

```sh
git diff --no-ext-diff --no-color --find-renames -U0 <old> <new> -- <old path> [<new path>]
```

Each hunk header is `@@ -a,b +c,d @@`; an omitted count is 1. With `b` above 0, the hunk replaces old lines `a` to `a+b-1`. With `b` equal to 0, it inserts lines after old line `a`.

- **`lines` S–E** — a conflict if a hunk replaces any line in S–E, or inserts after a line from S to E−1.
- **`point` after A** — a conflict if a hunk replaces line A or A+1, or inserts after A.
- **Otherwise** — add `d − b` to the coordinates for every hunk that comes before the target. If the result is unchanged the target is kept; if not, it is shifted.

Then verify each result against the code. For `lines`, the text at the new coordinates must be identical to the old text. For a `point`, the lines on either side must be the same as before. Compare the output of `git show <old>:<old path>` and `git show <new>:<new path>`, never the working tree. Update `anchor` if the symbol it names has changed.

A conflict means the target needs a decision, not that the plan is wrong. Often the revision is only a new range.

## The issue's branch

Rebasing the plan does not move the issue's own branch. Run `git merge-base --is-ancestor <new> HEAD` in the issue's checkout:

- **0** — the checkout contains the new base; nothing to do.
- **1** — it does not. Warn the user that the branch must be brought up to date with the new base before the plan is implemented, because the review diff would otherwise include unrelated changes. `implement-plan` refuses to start until then. Leave the update to the user.
- **Any other status** — report the error.

If the issue has no assigned branch yet, `HEAD` is the current checkout; say which branch you checked.

## Checking the plan

`git vibe plan check <plan-file>` validates the plan's `gitvibe-plan` block against the format rules and against the repository at `base_commit`. Run it from the working checkout, with an absolute file path. It reads file contents from git objects and changes nothing. Act on its exit status:

- **0** — the plan is valid. If it prints warnings (overlapping targets in different items), split the ranges where you can, and mention any you keep to the user.
- **1** — the plan has errors (`error: P2.3: …`). For the rebased plan, fix them in the temporary file and run the check again.
- **2** — the check could not finish (for example, `base_commit` is not in this repository). Report the message and stop; do not guess whether the plan is valid.

The check confirms that the coordinates exist, not that they still point at the right code, so it never replaces the comparison in "Carrying targets over". Never skip the check or validate the block by hand instead.

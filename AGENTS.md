# Checking changes to the skill

Use `git diff --check` and inspect the rendered Markdown. Compare the
instructions in `SKILL.md` with a fresh copy of `template/knowledge/`.
Keep examples and placeholders intact in the source template.

- Check the skill name and description in the YAML header. Each concept
  needs a `type`. Keep `index.md` free of frontmatter.
- Follow links beginning with `/` from the bundle root. Check that each
  example concept appears in the index and has an incoming link.
- Check the log heading and bold category format. Keep the template date
  placeholder for new bundles.

This repository has no automatic PR checks. Record the revision, local
checks and any gaps before handoff. Test changes in a temporary directory
without installing the skill into an active agent profile.

If automation becomes useful, run a quick read-only template check on an
owned runner for each PR revision, including drafts. Avoid duplicate branch
pushes and metadata reruns. Verify the exact candidate before distribution.

<!-- canonical-worktrees:v1:begin -->
## Local repository checkout and worktree policy

On Doug's development Macs, use one canonical checkout per Git remote. For every additional development, review, test, or integration branch, use a linked Git worktree of that checkout. **Do not create a second clone, copy a repository directory, or initialize an independent Git repository for an existing project.** This applies to Claude, Codex and delegated agents, including temporary work.

Before creating a workspace, identify the canonical checkout by its origin and inspect `git worktree list`. Reuse an appropriate existing worktree when safe; otherwise run `git -C "<canonical-checkout>" worktree add -b "<unique-branch>" "<new-path>" "<base-ref>"` (or attach an existing branch if unused). On Magrathea, use `/Volumes/Heart of Gold/codex/worktrees` or an approved project-specific directory on that mounted volume. Verify the new path shares the canonical repository's Git common directory and is a registered worktree. If the canonical checkout or volume is missing, stop and ask rather than silently creating another clone. A first-ever canonical checkout is allowed only when a repository is genuinely not present locally, after checking existing locations.

Never move, overwrite, or delete existing clones or worktrees without checking for active work, uncommitted changes, unpushed commits, and obtaining any required authorization. This local development policy does not prohibit isolated CI runner checkouts on disposable machines.
<!-- canonical-worktrees:v1:end -->

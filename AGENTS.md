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

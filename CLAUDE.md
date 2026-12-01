# KOR Website

## Branching workflow

Always work on a feature branch — never commit directly to `main`.

Before starting any design review, bug fix, or feature work:

```bash
git checkout main && git pull origin main
git checkout -b <type>/<short-description>
# e.g. design/article-contrast-fixes
#      fix/nav-overflow
#      feat/personal-plans-page
```

When the work is done, push the branch and open a PR:

```bash
git push -u origin <branch-name>
gh pr create
```

This keeps `main` clean and lets changes go through code review before landing.

## Autofix pipeline approvals

For `autofix/issue-*` pull requests opened by the scheduled autofix run:

1. Mason adds `agent-ready` to an issue. This approves the work. Autofix checks the label again at the start of every run and never takes an issue without it.
2. Autofix opens a draft pull request without waiting for plan approval.
3. Mason marks it Ready for review. This approves the approach.
4. The reviewer treats the approach as approved. A missing plan approval is not a finding. Reviewer feedback may be fixed and pushed without asking.
5. Once the reviewer approves, Mason merges.

Reviewer mode: automatic. `.github/workflows/claude-review.yml` reviews every pull request on open and on each push, so Autofix fixes review feedback while the pull request is still a draft, for at most 3 rounds.

The `autofix/` branch prefix is the accepted exception to the `<type>/<short-description>` branch rule. A skipped issue gets one `claude-skipped` comment with a reason: `needs-human` (waits until Mason comments or edits the issue), `scope` (blocks for 14 days) or `blocked` (clears when the blocker closes). The rules live in the multi-agent-workflow skill in masontuft/Skills.

Agents never add `agent-ready`, mark one of these pull requests ready, or merge it. All other work follows the usual rules.

## Skill routing

When the user's request matches an available skill, invoke it via the Skill tool. When in doubt, invoke the skill.

Key routing rules:
- Product ideas/brainstorming → invoke /office-hours
- Strategy/scope → invoke /plan-ceo-review
- Architecture → invoke /plan-eng-review
- Design system/plan review → invoke /design-consultation or /plan-design-review
- Full review pipeline → invoke /autoplan
- Bugs/errors → invoke /investigate
- QA/testing site behavior → invoke /qa or /qa-only
- Code review/diff check → invoke /review
- Visual polish → invoke /design-review
- Ship/deploy/PR → invoke /ship or /land-and-deploy

## Design System

Always read `DESIGN.md` before making any visual or UI decisions.
All font choices, colors, spacing, and aesthetic direction are defined there.
Do not deviate without explicit user approval.
In QA mode, flag any code that doesn't match `DESIGN.md`.

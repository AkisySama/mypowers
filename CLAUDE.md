# Mypowers — Personal Agent Guidelines

This repository is Akisy's personal Superpowers fork. Optimize for day-to-day personal use, not for upstream acceptance.

## Repository Intent

- Treat this repo as a personal customization workspace.
- Do not prepare, open, or optimize for PRs to `obra/superpowers` unless Akisy explicitly asks for an upstream contribution.
- If Akisy asks to push, push to this personal repository's `origin` unless told otherwise.
- If Akisy asks for an upstream PR, pause first and explain that upstream requires its own branch target, template, duplicate-PR search, eval evidence, and human review.

## Default Communication

- Use Chinese by default.
- Keep explanations concise and practical.
- Prefer making reasonable assumptions and acting. Ask only when ambiguity would materially change the result or risk data/work loss.
- Do not turn small requests into formal process narration.

## Task Scale

Classify work before choosing a workflow:

| Tier | Examples | Default workflow |
|------|----------|------------------|
| Light | Style tweaks, copy edits, typo fixes, docs wording, simple config values, localized mechanical edits | Edit directly, then run proportional verification |
| Standard | Small feature, small bug fix, localized behavior change, 2-5 related files | Briefly inspect, implement, use targeted tests, commit only if asked |
| Strict | Architecture changes, multi-step features, data/security/auth/persistence/concurrency/dependency/build changes, unclear failures | Use brainstorming, planning, TDD, review, and broader verification |

If a request satisfies every Light condition, skip heavyweight workflow skills such as brainstorming, writing-plans, subagent-driven-development, executing-plans, and requesting-code-review unless Akisy explicitly asks for them.

## Git Workflow

- Light tasks may be done directly on the current branch, including `main`.
- Standard tasks should use a `codex/` branch when the current branch should stay stable or the change spans multiple files.
- Strict tasks should use a dedicated branch or isolated worktree.
- Do not push unless Akisy asks.
- Do not create PRs unless Akisy asks.
- Prefer merging into this repo's `main` for personal use. Upstream PRs are an explicit special case, not the default.

## Verification

Use evidence scaled to risk:

| Tier | Verification |
|------|--------------|
| Light | Inspect diff, validate touched syntax/frontmatter, run a focused lint/check if available |
| Standard | Run targeted tests or commands covering changed behavior |
| Strict | Run targeted tests plus relevant full suites/builds and review requirements against the plan |

Always verify before claiming work is complete, but do not run heavyweight suites for tiny non-behavior edits unless they are cheap and clearly relevant.

## Skill Customization

- Brainstorming is for ambiguous or creative product work, not direct mechanical edits.
- Writing plans is for strict multi-step work, not every change.
- TDD is required for behavior-changing code, bug fixes, and risky refactors. It is not required for visual-only, copy-only, docs-only, or non-runtime config edits.
- Code review is optional for Light tasks, useful for Standard risky tasks, and expected for Strict tasks.
- Finishing work should default to personal repo integration, not upstream PR preparation.

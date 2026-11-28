---
trigger: always_on
---

# Engineering Workflow and Delivery Discipline

- **Discuss and plan before editing:** During discussion, auditing, or strategy sessions, report findings or plans first and wait for explicit approval before modifying code.
- **Research before settling:** When facing technical constraints, library limitations, or awkward UX behavior, consult official documentation and established patterns before accepting suboptimal defaults or workarounds.
- **Branch and release governance:** Treat `staging` as the integration branch and work on feature branches for non-trivial changes. Never push or merge directly to `main`; production releases go through a Pull Request from `staging` to `main` after all CI checks pass. Delete merged local and remote feature branches once landed.
- **Commit hygiene and environment separation:** Group related changes into focused commits. Never commit secrets, tokens, passwords, or environment credentials. Keep environment variable templates, resources, and secrets cleanly separated per mode (`local + docker`, `local + remote`, `staging`, `production`) with usage comments.
- **Tooling alignment:** Respect each repository's established runtime, package manager, formatter, and linters without introducing conflicting tooling or duplicating global skills/plugins into the repository.
- **Infrastructure access:** Prefer designated project MCP servers before falling back to CLI profiles, and never run unprofiled mutating cloud CLI commands.
- **Live staging development and test isolation:** Build and verify new CRUD features directly against the live staging environment rather than isolated mock APIs so production adaptation stays seamless, then clean up any test records created during verification. Keep automated unit and CI test suites isolated from remote databases.
- **Multi-file coordination:** For large features or cross-cutting refactors, break the work into conflict-free parallel tasks with disjoint file ownership before executing.
- **Mandatory quality gate:** Before committing or opening a PR, ensure formatting, linting (including CSS/utility class checks when configured), typechecking, tests, and builds all pass cleanly.

# Claude Code repository guide: Take-2

**Status:** Experimental clean-room research kernel; not working ICC authority.

Start with [README.md](README.md) and [Knowledge Web.md](Knowledge%20Web.md). Use the Knowledge Web to find the smallest relevant authoritative file, then inspect its actual source, linked owners and verification evidence. Do not treat this onboarding file as a substitute for specifications or earlier conversation history.

## Contextual navigation rule

For every actionable reference to a source file, procedure, test, owner, or evidence register, link directly to its canonical file or exact section where the reference appears. Repeated verified links are welcome; duplicated governing rules are not. Preserve the repository's current authority and privacy boundaries. Validate links and anchors before declaring navigation work complete.

## Task-specific context
- [SYSTEM_AUTHORITY.md](SYSTEM_AUTHORITY.md): Authority and native Take-5 source boundaries.
- [MIGRATION.md](MIGRATION.md): Migration policy.
- [KERNEL.yaml](KERNEL.yaml): Kernel configuration.
- [DUMP_INTERFACE.md](DUMP_INTERFACE.md): Dump ingestion and byte preservation.
- [SEARCH_INTERFACE.md](SEARCH_INTERFACE.md): Search and retrieval interface.

## Safety and continuity
- Never infer promotion from copied file counts or source mirrors. Keep Take-5 as the working ICC authority; do not auto-restore historical mirrors.
- Search narrowly and inspect affected files before editing; preserve existing interfaces, provenance, tests, links and ownership.
- Verify the actual change, report untested claims explicitly, and distinguish committed code from published or activated behaviour.
- **Computing authorization:** For assigned work, freely use my computer or GitHub Actions on public repositories when execution is free. Never use paid computing or consume limited computing allowances without my explicit permission for that specific task. References: [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions), [GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners), [Self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners). Check workflow triggers, `runs-on`, permissions and side effects before execution; protect private files and secrets.
- Earlier ChatGPT conversations are not automatically available to Claude. Use tracked decisions, and request a focused handoff for unrecorded context. Never copy private repository content into a public repository.

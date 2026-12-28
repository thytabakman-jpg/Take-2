# Claude Code repository guide: Take-2

**Status:** Experimental clean-room research kernel; not working ICC authority.

Start with [README.md](README.md) and [Knowledge Web.md](Knowledge%20Web.md). Use the Knowledge Web to find the smallest relevant authoritative file, then inspect its actual source, linked owners and verification evidence. Do not treat this onboarding file as a substitute for specifications or earlier conversation history.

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
- Runner options: use suitable local checks or a verified self-hosted runner, including the owner's computer when available. Standard GitHub-hosted runners in public repositories are free for Actions compute; private hosted runners draw from included usage and may incur charges, while larger runners and storage may cost extra. GitHub-hosted runner minutes require explicit permission for the specific task. Before a push, pull request or dispatch, inspect workflow triggers, `runs-on`, permissions, side effects and applicable costs. For an authorized manual run, open Actions, select a workflow with `workflow_dispatch`, choose the branch and inputs, run it, then inspect the actual job and logs. Do not expose private files or secrets to public repositories. See https://docs.github.com/en/actions/concepts/billing-and-usage and https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow.
- Earlier ChatGPT conversations are not automatically available to Claude. Use tracked decisions, and request a focused handoff for unrecorded context. Never copy private repository content into a public repository.

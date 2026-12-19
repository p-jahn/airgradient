# Entire

This repository is mirrored to Entire. Local agent hook files (`.agents/hooks.json`, `.amp/plugins/entire.ts`) are gitignored, so on a fresh clone set up Entire for your agent before committing:

- **Antigravity (agy):** run `entire enable --agent antigravity` (or `entire agent add antigravity`) to install git hooks and generate `.agents/hooks.json`.
- **Amp:** run `entire enable --agent amp` (or `entire agent add amp`, requires `entire-agent-amp` on `PATH`) to install git hooks, enable `external_agents` in `.entire/settings.local.json`, and generate `.amp/plugins/entire.ts`.

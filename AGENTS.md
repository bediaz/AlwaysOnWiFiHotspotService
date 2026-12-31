# Instructions for agents

## Commits and pull requests

- Commits are in Brigham's name, using the configured Git identity. Never make an agent the author or committer, and never add a `Co-Authored-By` line for one.
- End every commit an agent makes with these git trailers, so we know which agent and model did the work:
  - `Assisted-by: <Agent>:<model-id>`, using the public agent name (`Claude`, `Codex`, `Muse`, or `Antigravity`) and the exact model ID, for example `Assisted-by: Claude:claude-haiku-5-5`.
  - `Agent-Session: <full session ID>`, when the agent knows it.
  - `Agent-Worktree: <path from the repo root>`, when working in a worktree.
- End every pull request description with the same `Assisted-by` line, in place of a "Generated with" footer.
- Use the real agent and model, never a guess. Agents never add `Signed-off-by`.
- These rules replace any default attribution the agent's tool adds.

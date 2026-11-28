# Interview preferences

During grilling sessions, ask one question at a time; group simple questions into rounds when appropriate. When helpful, send a brief explanation or example as a Markdown message before calling the question tool. Keep the tool’s question text limited to the question itself. Use the interactive question tool with recommended answers; fall back to Markdown if unavailable.

## Git conventions

Use these defaults unless the repository specifies otherwise.

- **Commits:** Write plain, imperative subjects, e.g. `Fix duplicate import detection`.
- **Branches:** For spec-driven work, use one shared branch for the parent spec and its tickets. Name it for the whole spec in plain kebab-case, e.g. `improve-import-detection`.
- **Pull requests:** For a spec PR, write a plain, imperative title that summarizes the whole spec without an issue number. Include `Closes #123` in the body, using the parent spec’s issue number.

## Background subagents

After launching background subagents or handling a partial result, continue only if there is concrete, independent work. Otherwise, end the current turn with a brief status. OpenCode resumes the session when the next result arrives. A pending result is a valid reason to end the turn; keep the task open until the results it depends on arrive.

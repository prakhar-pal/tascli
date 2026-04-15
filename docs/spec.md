# Spec: tascli

## Assumptions

1. `tascli` is a personal command line task manager, not a shared or cloud-synced system.
2. The first release should focus on core local task management, not collaboration, reminders, or integrations.
3. The preferred user experience is a simple subcommand-based CLI such as `tascli add` and `tascli list`.
4. The initial command set should include `add`, `list`, `done`, and `delete`.
5. A local storage backend is acceptable for the first version.
6. Machine-readable output is useful for scripting, so `--json` should be considered.

## Objective

Build a command line tool that lets a user manage personal tasks quickly from a terminal.

Primary user:
- A single developer or terminal-heavy user who wants fast local task tracking.

Success looks like:
- A user can create, inspect, complete, and remove tasks from the terminal without opening another app.
- The CLI is predictable enough for daily interactive use and simple shell scripting.
- The implementation is structured so new commands can be added without reworking the whole tool.

## Tech Stack

Open questions:
- Runtime: Node.js, Python, or Go
- Packaging target: npm package, standalone binary, or both

Provisional default until approved:
- Language/runtime: Node.js 20+
- Module system: ESM
- Testing: built-in `node:test`
- Packaging: executable CLI entry through package metadata

## Commands

Open questions:
- What runtime/package manager commands should be the canonical project commands?

Provisional defaults:

```bash
npm test
node ./bin/tascli.js help
node ./bin/tascli.js add "Write release notes"
node ./bin/tascli.js list
```

User-facing CLI shape under consideration:

```bash
tascli add <title> [--priority low|medium|high] [--due YYYY-MM-DD] [--notes TEXT]
tascli list [--status open|done|all] [--json]
tascli done <id>
tascli delete <id>
tascli help
```

## Project Structure

Provisional structure:

```text
bin/    -> executable entrypoint
src/    -> CLI parsing, task domain, storage, formatting
test/   -> command and storage tests
docs/   -> specification and design notes
```

## Code Style

Goals:
- Small modules with clear ownership
- Explicit validation of CLI inputs
- Predictable output formatting
- Minimal abstraction until requirements justify more

Illustrative style:

```js
export async function markTaskDone(id) {
  const task = await store.findById(id);

  if (!task) {
    throw new Error(`Task ${id} was not found`);
  }

  task.status = "done";
  return store.save(task);
}
```

Conventions:
- Prefer descriptive function names over generic helpers.
- Keep CLI argument parsing separate from task persistence.
- Keep storage concerns isolated behind a narrow module boundary.

## Testing Strategy

Provisional approach:
- Unit tests for task storage and state transitions
- Command-level tests for CLI behavior and output
- Isolated temp-directory storage in tests

Coverage expectations for the first release:
- Core commands covered: `add`, `list`, `done`, `delete`
- Error handling covered for invalid ids and invalid flags
- No end-to-end browser or UI tests because this is a CLI-only tool

## Boundaries

- Always:
  - Validate user input for flags and ids
  - Keep the CLI usable without network access
  - Add tests for each shipped command
  - Document the user-facing command syntax
- Ask first:
  - Add third-party dependencies
  - Change runtime choice from the approved stack
  - Add persistent data migrations or change storage format incompatibly
  - Add commands beyond the approved v1 scope
- Never:
  - Commit secrets or machine-specific credentials
  - Hide breaking CLI changes without updating the spec
  - Remove tests to make the build pass

## Success Criteria

- The approved v1 command set is implemented and documented.
- A user can add, list, complete, and delete tasks from the terminal.
- Command behavior is covered by automated tests.
- Packaging is clear enough that another developer can install or run the tool locally.
- The codebase has a clean boundary between CLI parsing, business logic, and storage.

## Open Questions

1. What runtime should `tascli` target: Node.js, Python, or Go?
2. Is this strictly a personal local tool, or should shared/team use be part of the design?
3. For v1, are the only required commands `add`, `list`, `done`, and `delete`, or do you also want `edit`, `show`, `search`, `tag`, or `priority` workflows?
4. What task fields are required in v1: title only, or also due date, priority, notes, tags, project?
5. Should `list` default to open tasks only, or all tasks?
6. Do you want JSON output for scripting in v1?
7. What packaging outcome matters most: local development use, npm publish, or standalone binary distribution?

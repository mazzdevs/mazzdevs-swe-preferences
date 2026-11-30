# 0001. Build feature-flagged changes to make the flag-removal PR trivial

Status: Accepted

## Context

Every LaunchDarkly rollout flag ends with a cleanup PR. If the flagged change interleaves flag logic with the existing code, that cleanup needs careful editing, a full review and its own risk. Flags get left behind when cleanup is annoying.

## Decision

Write the flagged change so that removing the flag is a mechanical delete, with no rewriting. Optimize for the cleanup PR, even when that makes the rollout PR slightly larger.

- **Keep the two paths separate.** Flag-on and flag-off behavior live in distinct code, not blended through parameters or conditionals.
- **Do not pass the flag into SQL.** Use a separate flag-on query instead of a flag parameter or a `CASE` on a flag value. Leave the flag-off query untouched.
- **One decision point per path.** A single `if (flag) { ... }` that selects the new path. Do not scatter flag checks.
- **Leave the existing path byte-for-byte as it is.** Removing the flag then means deleting the old path, not editing the new one.
- **No post-processing to emulate the new behavior** (for example, mutating results in C# after the old query). Put the new behavior in the new path itself.
- **Name new code after the behavior, not the flag.** Cleanup keeps the name; only the dead branch goes.

## Consequences

- The rollout PR is larger (duplicated queries or methods).
- The cleanup PR is small and low-risk: delete the `if`, the old path and the flag constant.
- Flags are less likely to linger.
- Duplication is deliberate and temporary. Do not refactor it away while the flag exists.

## Example

`GetDutchie/leaflogix#26825` (POS-22945). Two opt-in status methods each get a flag-on SQL constant. Original queries are unchanged. One `if` swaps the query. Cleanup deletes the `if`, the original query and the flag constant, and the new constant becomes the query.

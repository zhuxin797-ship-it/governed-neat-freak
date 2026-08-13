# Public Test Release Notes

## Identity

```text
name: governed-neat-freak
product: host-neutral controlled-handoff decision tool
version: 0.1.5-public-test.2
status: public-test-candidate
mode: read-only by default unless the current user message explicitly requests a reversible documentation change
```

## Relationship to the tested private baseline

This package is a privacy-sanitized and workspace-neutral adaptation of a v0.1.5 semantic baseline. It preserves the mechanisms that separate current authorization, current-turn execution, historical business continuation, evidence roles, state ownership, and stopping conditions.

It intentionally removes or generalizes:

- user names and personal branding;
- local absolute paths and usernames;
- session and subagent identifiers;
- internal project, incident, governance-roadmap, and trial names;
- workspace-specific authority filenames and workflow names;
- private hashes, ports, tokens, credentials, and state snapshots.

Because names and authority references were generalized, this public package is a derived test artifact rather than a byte-identical copy of the private baseline. Its public behavior must be evaluated in each host workspace. The host must provide the current user message separately from readable project materials; the tool does not infer current authorization from historical material when that distinction is unavailable.

## Upstream

Mechanisms were adapted from the public `neat-freak` skill in `KKKKhazix/khazix-skills`, distributed under the MIT License. See `LICENSE` and `NOTICE.md`.

## Claims not made

This package does not claim universal superiority, production certification, or authority over a host project's rules, business state, formal handoff, long-term state, publication, or business completion status.

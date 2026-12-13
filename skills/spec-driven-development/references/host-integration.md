# Host integration

## Contents

- Portable contract
- Discovery and paths
- Slash-command adapters
- Specialist-agent fallback

## Portable contract

The skill is an Agent Skills directory: `SKILL.md` plus optional `scripts/`, `references/`,
`assets/`, and host metadata. Hosts load `name` and `description` for discovery, then the full
instructions only when relevant. Keep behavior in the portable package and host adapters thin.

## Discovery and paths

Install the whole directory, not only `SKILL.md`. Resolve relative references from the skill root.
Do not copy runtime state into the installed skill; each project stores its own change session.
Project-level skill copies may override user-level copies, so report which path is active when
diagnosing drift.

## Slash-command adapters

`/spec new`, `check`, `status`, `review`, `approve`, `revise`, `apply`, `verify`, and `complete` are
semantic messages. A native host command may forward its arguments to the skill, but must not
duplicate lifecycle logic or bypass guards. If native routing is absent, ordinary text must behave
the same.

Expose only `new` and `check` in user-facing help. Keep approval and apply separate even if a host
supports one-click actions, and keep `check-authorize` separate from producing the brief. Never
claim a native command exists unless discovery proves it.

## Specialist-agent fallback

Where the host supports isolated agents, a separate agent is worth its start-up cost only for a
piece that is independent and sizeable, such as risk passes over unrelated subsystems. A package
that fits one context is cheaper to work through directly. Agents are synchronous inputs to one
coordinator and cannot approve, broaden scope, weaken constraints, or bypass state gates.

When isolated agents are unavailable, run the passes they would have taken one after another in
fresh mental/contextual sections. Preserve artifacts, traceability, human gates, and verification requirements. Do not
imply asynchronous work or reduced safety.

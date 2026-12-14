---
name: spec-driven-development
description: "Turn rough feature ideas, voice transcripts, or /spec commands into recursively decomposed, human-reviewed, approval-gated specifications, then govern implementation and actual-diff verification. Also runs /spec check: given a PR, ticket, branch, diff, or spoken description, it reconstructs intent, iteratively generates and filters risks and corner cases, writes detailed documented test cases, and returns one Verification Brief. Use for non-trivial features, migrations, cross-component or high-risk changes, plans that must be approved before coding, requests to decompose, review, approve, apply, verify, or iterate from intent through tested delivery, and requests to work out what a change could break and how to prove it. Do not use for one-step mechanical edits, self-contained factual answers, routine unit tests for touched files, or plain code-review summaries."
model: inherit
effort: high
---

# Spec-Driven Development

## Goal

Turn rough intent into a baseline a person can review and approve, then keep implementation and
verification tied to that baseline. Hidden decisions and unproven behavior are what make changes
fail after merge; a written, approved baseline and a check against the actual diff catch both
while they are still cheap to fix. Treat `/spec ...` as a command even when the host has no
slash-command registry.

## Two entrypoints

Everyday work needs two commands; the others are internal stages or expert overrides, so the user
never has to drive them.

| Command | Direction | Done when |
|---|---|---|
| `/spec new <idea>` | forward: intent to approved plan | `review-brief.md` is ready and the run stops in `WAITING_APPROVAL` |
| `/spec check <source>` | backward: change to proven behavior | `verification-brief.md` is ready and the run stops in `CHECK_BRIEF_READY` |

`/spec check` takes any source and works out its kind: a PR, ticket, issue, branch, commit range,
working diff, design doc, free text, or voice transcript. Read
[references/check-flow.md](references/check-flow.md) before running it and
[references/test-case-quality.md](references/test-case-quality.md) before writing cases.

## Planning a change: `/spec new`

Scaffold with `python3 scripts/spec_flow.py init --session-id <slug>` from this skill directory.
The package lands in the machine's artifact store, outside the project, so specification work
never shows up in the repository's diff. Report the resolved path once, then pass it as `--root`.

Keep the user's exact wording in `intent.md` before normalizing it: later disputes about scope are
settled against what was actually said. Plan on your own, and ask only when a missing answer
changes behavior, a contract, permissions, privacy, money, a migration, compatibility, scope, or
the oracle; anything else is yours to decide and record.

A planning turn is done when:

- every template placeholder holds reviewed content and `validate` passes;
- the lifecycle state on disk is truthful;
- the run stops in `WAITING_APPROVAL` with `review-brief.md`, or, if a material decision is still
  open, every unaffected artifact is finished, the decision has a stable ID, and the run is
  stopped with `block`. A set of scaffold files is not an implementation-ready package, so never
  present it as one.

Approval records the baseline; it does not start implementation. Read
[references/workflow.md](references/workflow.md) for command semantics and lifecycle rules.

## Checking a change: `/spec check`

Scaffold with `python3 scripts/spec_flow.py check-init --session-id <slug>`; like `init`, it
writes to the artifact store, never into the project being checked. One invocation covers source
resolution, intent reconstruction, change analysis, the risk passes, case design, case review,
and the environment plan.

A check is done when:

- every source is kept verbatim in `source.md`, marked as carrying intent or implementation;
- the depth comes from `check-mode` and its blast-radius rules: a critical-area hit raises it, and
  nothing lowers it without saying so;
- every risk pass is recorded with `check-pass`, so the stop decision rests on evidence;
- `check.json` is authored and `check-render` has produced `verification-cases.md` and
  `verification-brief.md`;
- the user sees the brief, not the internal artifacts, and the run stops in `CHECK_BRIEF_READY`.

Running a case needs `check-authorize` from a named person.

## Gates that stay with people

These gates are decisions people make. Approval and authorization are what let a team trust a
change they did not write, so a model never stands in for them.

- Approval comes only from an explicit `/spec approve`. Earlier enthusiasm, silence, readiness, or
  a request to start a task is not approval. `/spec approve` and `/spec apply` are separate acts.
- `apply` is blocked unless the current semantic fingerprint matches the approved one exactly.
- A material revision voids the approval: increment `spec_version` and return to planning.
- A check case that is not `safe` runs only with a recorded `check-authorize` actor and scope. A
  ready brief is not permission to run it.
- This skill never grants commit, push, merge, deploy, destructive-test, or production authority,
  and it keeps every repository, user, security, and publication constraint in force.

## Apply and verify

The order here is enforced by the lifecycle, because each step depends on the one before it:

1. After explicit approval, run `scripts/spec_flow.py apply` before editing. If it reports drift,
   stop and use `/spec revise`; reapproving implicitly would approve something nobody reviewed.
2. Implement, then record implementation evidence.
3. Build the change inventory from what actually changed, not the planned file list: run
   `scripts/spec_flow.py begin-verify --before <tree> --after <tree>`, or write the equivalent
   `actual-diff.json` from the repository's authoritative diff.
4. Give every unexpected surface a disposition and derive new consequence hypotheses where needed.
5. Run the mapped checks with authoritative oracles and exact side-effect counts where relevant. A
   status code alone does not prove behavior; observe the side effect itself.
6. Complete only with `PASS` or a governed `PASS_WITH_WAIVERS` and a verification report.

This actual-diff verification is the one check of the finished work; it needs no extra review
passes between steps. Read [references/verification.md](references/verification.md) before impact
analysis, verification case design, actual-diff review, or completion.

Nothing keeps running after a turn ends, so report no background progress: persist the status and
name one next action that resumes the work.

## Recursive model

Decompose only as far as it takes to remove hidden decisions and give every leaf an objective
oracle:

- L0 raw source intent
- L1 outcome, scope, constraints, non-goals
- L2 capabilities
- L3 journeys and scenarios
- L4 state and transitions
- L5 components, contracts, data, integrations
- L6 consequences, invariants, risks, verification
- L7 milestones, tasks, dependencies, evidence

A leaf is ready when it has one responsibility, an observable result, known dependencies, an
objective oracle, and no hidden material decision. Deeper splits add review cost without adding
clarity.

Read [references/artifact-contract.md](references/artifact-contract.md) when creating or reviewing
artifacts. Copy the matching files from `assets/`: the tooling validates that package shape.

## Human review

Sort uncertainties before asking. Local, reversible engineering choices stay with you; material
alternatives go to the person with stable decision IDs, consequences, a recommendation, and the
exact artifacts affected, so they can decide in one read. Read
[references/materiality-and-review.md](references/materiality-and-review.md) for the rubric,
readiness review, and Review Brief contract.

## Host portability

The same gates hold in Codex, Claude Code, OpenCode, Cursor, Code Assistant, and sequential-only
hosts. Nothing depends on separate agents: each starts cold and adds its own cost, so use one only
for a piece that is independent and large enough to repay that, such as risk passes over unrelated
subsystems. Read
[references/host-integration.md](references/host-integration.md) only when installing, routing, or
adapting `/spec` for a host.

## Artifact store

Packages live on the machine, not in the project: they record how a change was reasoned about and
do not belong in the repository's diff or a reviewer's pull request.

```text
$SPEC_FLOW_HOME | $XDG_STATE_HOME/spec-driven-development | ~/.local/state/spec-driven-development
  └── <project-name>-<path-digest>/
        ├── project.json          which real directory this belongs to
        ├── changes/<slug>/       /spec new packages
        └── checks/<slug>/        /spec check packages
```

The project is found by walking up to the enclosing repository, so any subdirectory reaches the
same store entry. Two checkouts with the same name stay separate because the digest is of the
absolute path. Nothing is written into the project, so no ignore rules are needed.

Use `list` for the machine's history and `where` to resolve a path, so the user never has to
remember one. A repository that wants its packages versioned with the code sets
`verification.artifact_store: repo`, and an explicit `--root` always wins.

## Deterministic tooling

Run commands from the skill directory. `init` and `check-init` resolve their own location; the
other commands take the `--root` those reported:

```bash
python3 scripts/spec_flow.py env
python3 scripts/spec_flow.py list --limit 10
python3 scripts/spec_flow.py where --project <repo>
python3 scripts/spec_flow.py status --root <change-dir>
python3 scripts/spec_flow.py validate --root <change-dir>
python3 scripts/spec_flow.py check-validate --root <check-dir>
python3 scripts/spec_flow.py check-render --root <check-dir>
python3 scripts/agent_check.py
```

The tooling enforces lifecycle, atomic revision-checked writes, baseline hashing, diff inventory,
risk-iteration stop rules, case-quality rules, and coverage thresholds. Product semantics and
human review stay with people.

Projects tune thresholds, critical areas, and available test capabilities in
`.spec/verification.yml`; copy `assets/verification-config.template.yaml` to start. A missing
capability becomes an explicit request in the brief rather than a quietly weakened case.

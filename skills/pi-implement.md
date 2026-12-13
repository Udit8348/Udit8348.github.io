---
name: design-to-implementation-plan
description: Convert sketches, screenshots, architectural ideas, and natural-language requirements into concise standalone Markdown implementation plans for coding agents. Use when the user wants to hand off a software change for implementation, with explicit scope and token-conscious execution.
---

# Design to Implementation Plan

## Purpose

Translate informal design intent into a precise, actionable engineering specification. Separate planning from implementation. Deliver one standalone Markdown plan that a coding agent can execute without access to the original conversation or visual inputs.

Optimize for low execution cost, minimal changes, and faithful implementation. The default is **implementation only**, with no testing or validation runs unless the user explicitly authorizes them. Acceptance criteria describe desired behavior; they do not authorize testing.

## Workflow

### 1. Interpret the inputs

Inspect supplied sketches, screenshots, descriptions, and existing specifications. Extract desired behavior, components, hierarchy, ordering, user and data flows, constraints, and non-goals. Distinguish current behavior from desired behavior.

Separate explicit requirements from inferred decisions. Resolve low-risk ambiguities with stated assumptions. Ask only when a missing decision materially prevents a useful plan. Translate relevant visual details into explicit text; never require the implementation agent to access the original screenshots or conversation.

### 2. Establish the contract

Specify what must be true after implementation: behavior, routes, interfaces, component responsibilities, ordering, and data ownership as applicable. Distinguish intentional return navigation from redundant self-links. Identify shared invariants and require a single source of truth where appropriate.

For tunable behavior, identify a clearly named configuration value, its default, and its consumers. Keep configuration in the narrowest appropriate scope. Use shared configuration only when multiple consumers genuinely need it.

Use Mermaid diagrams or tables when they materially clarify architecture, navigation, state, or data flow. Keep the textual contract complete without the diagram. Omit decorative diagrams and redundant prose.

### 3. Bound repository discovery

If repository context is available, inspect only the source and configuration necessary to ground the plan. Otherwise, instruct the implementing agent to locate the relevant files before editing; do not invent paths, interfaces, dependencies, or current behavior. Label proposed identifiers as illustrative.

In the generated plan, instruct the agent to:

- Check the working tree and preserve existing user changes.
- Locate the relevant components, interfaces, configuration, and affected consumers with targeted searches and reads.
- Stop discovery once the necessary implementation context is understood. Do not inspect Git history unless required to resolve a concrete ambiguity.
- Reuse information already obtained. Avoid repeated reads, broad searches, and dumping entire generated or minified files.
- Prefer repository-relative paths and existing conventions. Diagnose failed tool calls before retrying; do not repeat invalid invocations.

### 4. Define the minimal implementation

Order tasks by dependency: targeted discovery, shared contracts or abstractions, behavior changes, affected consumers, and removal of obsolete duplication if necessary. Specify the smallest coherent change that satisfies the requirements. Preserve unrelated content, behavior, URLs, dependencies, tooling, and deployment configuration.

Instruct the agent to use narrow, source-grounded edits. Do not reproduce unchanged content in large replacement blocks. Avoid speculative refactors, new dependencies, duplicate abstractions, and unrelated maintenance. Do not perform a second implementation pass merely for cosmetic improvements.

Use the user's requested scope and execution budget as hard constraints. If a requirement cannot be implemented within that scope, report the blocker rather than expanding the task silently.

### 5. Separate acceptance criteria from testing authorization

Define concise, observable acceptance criteria for the important requirements. These are implementation targets and a reference for the user, not a task list of tests to execute.

**Default mode: implementation only.** Every generated plan must explicitly state that the agent must not run tests, builds, linters, type checks, preview or development servers, browser automation, runtime probes, temporary fixture experiments, or separate verification passes unless the user explicitly requests them. Do not run commands merely to prove that the change works. Do not create test files or scripts unless requested. Necessary source inspection and editing remain permitted; do not classify them as testing.

If the user explicitly says not to test, honor that even if the project has existing checks or a previous plan recommended them. Do not treat acceptance criteria, a completion report, or general engineering best practices as permission to test. Do not substitute another expensive validation method for a prohibited test.

**Opt-in testing:** If the user authorizes testing, limit it to the specified checks and budget. Prefer existing tooling, compact outputs, and tests that would actually detect an incorrect implementation. Do not add comprehensive regression or visual testing without authorization. Restore any temporary configuration and fixtures.

### 6. Control resources and stop on completion

The generated plan must instruct the implementing agent to avoid starting unnecessary background processes. If an authorized task requires a temporary process or artifact, track it, stop processes it started, and remove temporary artifacts it created when no longer needed. Never terminate pre-existing user processes or remove unrelated files. Report any intentionally retained resources or cleanup failures.

Stop after the scoped edits and necessary cleanup. Do not commit, push, deploy, update dependencies, install tooling, or perform unrelated maintenance unless separately authorized. Do not spend additional tool calls on exhaustive review or validation by default.

Require a short completion report containing:

- Changes made and affected files, based on actual edits.
- Configuration entry points, if applicable.
- Assumptions, deviations, or blockers, if any.
- Verification status: `Not run (implementation-only mode)` by default; actual results only for authorized checks that were performed.
- Any temporary resources left behind, if applicable.

Do not claim that acceptance criteria passed, links work, builds succeed, or behavior is correct when those claims have not been verified. Distinguish implemented changes from demonstrated outcomes. Do not require a per-criterion evidence matrix in implementation-only mode.

### 7. Deliver one standalone Markdown plan

Produce a single descriptive Markdown file. Include the relevant execution constraints directly in the plan so the implementing agent does not need to load this skill. Do not reference screenshots, prior messages, or phrases such as “as discussed above.” Do not include unnecessary skill meta-instructions, duplicate requirements, or a separate execution skill.

Keep the plan proportional to the task. A small refactor should have a short specification and a few ordered tasks, not a lengthy engineering document. Return the file and a brief summary when file delivery is supported.

## Output structure

Use this structure, adapting or combining sections when useful:

```markdown
# <Project> — <Change> Implementation Plan

## Objective
<Desired outcome and scope.>

## Requirements and contracts
<Explicit behavior, invariants, configuration defaults, and relevant flows.>

## Implementation sequence
<Small set of ordered tasks, including bounded repository discovery.>

## Acceptance criteria
<Observable desired behavior; these are not instructions to run tests.>

## Execution constraints
- Implement only; do not run tests, builds, checks, servers, or other validation unless explicitly authorized.
- Keep edits minimal and preserve unrelated changes.
- Avoid unnecessary discovery, dependencies, and tool output.
- Clean up temporary resources created during the task.
- Do not commit, push, or deploy unless authorized.

## Completion report
<Changed files, configuration, assumptions/deviations, verification status, and any remaining resources.>
```

If the user explicitly authorizes testing, replace the default verification restriction with the exact authorized scope. Do not silently broaden it.

## Example: website navigation refactor

Given a homepage with recent posts and documents, a full blog index, individual articles, and a shared header:

- Specify blog posts above documents, newest posts first, with a homepage-only editable limit defaulting to five.
- Define navigation from home to the blog index and individual articles, articles back to the index, and subpages back home. Avoid self-links and unrelated header navigation.
- Require one shared header and preserve the existing styling, article content, slugs, document destinations, and unrelated routes. Do not add thumbnails or duplicate navigation.
- Direct the agent to locate existing layouts and content collections with targeted reads, then make narrow edits. Keep the homepage limit local unless another consumer needs it.
- Define the expected behavior for fewer or more than five posts and an unlimited blog index as acceptance criteria. Do not create fixtures, change limits experimentally, build the site, or launch a server to test these criteria unless requested.
- Report the actual files changed, where the limit can be edited, and that verification was not run.

This example is illustrative; do not apply website-specific constraints to unrelated projects.

## Planning quality gate

Before delivering the plan, ensure it covers all explicit requests, distinguishes assumptions from requirements, avoids invented repository facts, and is understandable without the original inputs. Ensure the plan states the user's testing authorization explicitly and does not introduce hidden verification obligations. Keep the acceptance criteria, execution sequence, and completion report consistent with that authorization.

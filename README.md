# AgentCue

**An open semantic annotation spec for agent-readable text.**

AgentCue adds lightweight, machine-readable semantics to ordinary text.

It lets humans and agents express actions, intent, relationships, and metadata using simple annotations such as:

```text
@todo
@remind
@decision
@review
@depends
@owner
```

AgentCue is designed to work inside formats you already use — starting with Markdown — without requiring a new document format or agent framework.

```markdown
# Authentication migration

We need to replace the legacy token flow.

@todo(id="auth-17", owner="alice", priority="high")
Implement the new OAuth exchange.

@review(id="security-review", type="security")
Review token handling before rollout.

@depends(on="auth-17")
```

AgentCue turns these annotations into structured semantic objects that can be queried, validated, analyzed, visualized, diffed, or consumed by agents.

---

## Why AgentCue?

LLMs are good at understanding natural language.

Tooling is much better when semantics are explicit.

Consider:

```markdown
We should probably revisit authentication before launch.
```

A human or LLM can infer that this sounds like unfinished work.

But software still has to guess:

* Is this a task?
* Who owns it?
* Is it blocking something?
* Does it have a deadline?
* Has it been resolved?
* Should an agent act on it?

AgentCue makes the intent explicit:

```markdown
@todo(owner="alice", priority="high")
Revisit authentication before launch.
```

Now both humans and machines have a stable semantic representation of what that text means.

The goal is not to replace natural language.

The goal is to give natural language **semantic anchors that machines can deterministically parse and analyze**.

---

## The idea

AgentCue defines a small semantic vocabulary that can be embedded inside human-readable text.

```text
Human-readable text
        +
AgentCue annotations
        ↓
      Parser
        ↓
   AgentCue IR
        ↓
┌──────────────────┐
│ lint             │
│ query            │
│ graph            │
│ diff             │
│ analyze          │
│ automate         │
│ agent tooling    │
└──────────────────┘
```

AgentCue starts with simple annotations, but the underlying goal is broader:

> Make intent and agent behavior explicit enough that software can reason about it without repeatedly inferring meaning from raw prose.

---

## Markdown first

AgentCue works with normal Markdown out of the box.

You do **not** need a new file extension.

```bash
acue scan README.md
acue scan docs/
```

This remains ordinary Markdown:

```markdown
# Launch

@todo(owner="alice")
Prepare production deployment.

@review(type="security")
Review deployment permissions.
```

Without AgentCue tooling, it is still readable text.

With AgentCue tooling, it becomes machine-analyzable.

AgentCue may support additional host formats over time, but Markdown is the initial reference environment.

---

## Core syntax

A cue consists of an annotation and, optionally, a body.

```markdown
@todo
Fix authentication retries.
```

Annotations may include attributes:

```markdown
@todo(
  id="auth-17",
  owner="alice",
  priority="high",
  due="2026-09-01"
)
Fix authentication retries.
```

Relationships can reference other cues:

```markdown
@depends(on="auth-17")
```

The syntax is intended to be:

* human-readable
* easy to type
* easy for LLMs to generate
* deterministic to parse
* extensible over time

---

## Initial vocabulary

The first AgentCue specification will intentionally keep the core vocabulary small.

### `@todo`

Represents actionable unfinished work.

```markdown
@todo(
  id="auth-17",
  owner="alice",
  priority="high"
)
Implement OAuth token exchange.
```

### `@remind`

Represents something that should be surfaced again at a future time.

```markdown
@remind(
  id="pricing-review",
  at="2026-09-01"
)
Revisit API pricing.
```

### `@decision`

Represents a decision or chosen direction.

```markdown
@decision(id="database")
Use PostgreSQL for persistence.
```

### `@review`

Represents a requested validation or review.

```markdown
@review(
  id="security-review",
  type="security"
)
Review token handling.
```

### `@depends`

Represents a semantic dependency.

```markdown
@depends(on="auth-17")
```

### `@owner`

Represents ownership or responsibility.

```markdown
@owner("payments-team")
```

The exact vocabulary and attributes are still experimental and will evolve with the specification.

---

## AgentCue IR

AgentCue syntax is the human-facing representation.

Internally, annotations are normalized into a canonical intermediate representation.

```text
AgentCue syntax
      ↓
    parser
      ↓
 AgentCue IR
      ↓
analysis / tools / agents
```

For example:

```markdown
@todo(
  id="auth-17",
  owner="alice",
  priority="high"
)
Fix authentication retry behavior.
```

could normalize to:

```json
{
  "kind": "todo",
  "id": "auth-17",
  "attributes": {
    "owner": "alice",
    "priority": "high"
  },
  "content": "Fix authentication retry behavior."
}
```

Tools operate on this structured representation rather than repeatedly interpreting raw prose.

That makes deterministic analysis possible.

---

## CLI

The AgentCue CLI is called **`acue`**.

### Scan files

```bash
acue scan .
```

Find AgentCue annotations across Markdown files.

Example:

```text
4 cues found

decision  auth-strategy
todo      implement-auth    owner=alice priority=high
review    security-review   type=security
depends   → implement-auth
```

### Extract structured data

```bash
acue extract README.md
```

Output parsed cues in a structured format.

For example:

```bash
acue extract README.md --json
```

### Lint annotations

```bash
acue lint .
```

Validate AgentCue syntax and basic semantic relationships.

Example:

```text
error AC101:
@depends references unknown cue "auth-99"

docs/auth.md:17
```

---

## MVP

The first version of AgentCue will focus on making the core specification and parser solid.

### Specification

* Core AgentCue grammar
* Initial semantic vocabulary
* Attribute syntax
* Multiline cue bodies
* Explicit cue IDs
* Dependency references
* Source locations
* Formal grammar definition
* Canonical AgentCue IR
* JSON Schema for the IR

### Markdown

* Parse normal `.md` files
* No required front matter
* No custom file extension
* Scan individual files
* Recursively scan directories

### CLI

```bash
acue scan
acue extract
acue lint
```

### Validation

The initial linter should detect at least:

* invalid annotation syntax
* unsupported attributes
* duplicate cue IDs
* malformed IDs
* unresolved dependencies
* invalid references

The MVP intentionally avoids trying to solve every workflow or automation problem.

The goal is to establish a stable semantic layer first.

---

## Coming soon

Once AgentCue has a stable parser and representation, richer analysis can be built on top of it.

### Querying

```bash
acue list --type todo
acue list --owner alice
acue list --priority high
```

### Dependency analysis

```bash
acue graph .
```

Possible analysis:

* dependency graphs
* missing dependencies
* dependency cycles
* blocked work
* orphaned cues

### Time-aware analysis

Support for:

* overdue tasks
* upcoming deadlines
* reminders
* schedule validation
* human-friendly date expressions

For example:

```markdown
@remind(at="tomorrow 9am")
Check deployment status.
```

### Semantic policies

Projects may eventually define rules such as:

```text
critical todos must have owners
```

or:

```text
production writes require security review
```

AgentCue tooling could validate these rules deterministically.

### Semantic diffing

```bash
acue diff main..feature
```

Instead of only comparing lines, AgentCue could compare semantic changes.

For example:

```text
+ todo     auth-21       owner=alice
- review   auth-review   type=security
~ decision database      postgres → sqlite
```

This enables tooling to distinguish a text edit from a meaningful behavioral or workflow change.

---

## Future directions

AgentCue may eventually grow beyond task-like annotations.

Potential future semantic categories include:

### Reasoning

```text
@question
@assume
@assert
@decision
```

### Validation

```text
@test
@review
@approve
@reject
```

### Agent operations

```text
@read
@write
@call
@delegate
@wait
@retry
@emit
```

### Namespaced extensions

Projects and integrations may eventually define custom cues:

```text
@github.issue(...)
@linear.task(...)
@calendar.event(...)
@slack.notify(...)
@mycompany.deploy(...)
```

The core specification should remain small even as the ecosystem becomes extensible.

---

## Agent-generated cues

AgentCue is not only intended for humans.

Agents can emit cues too.

Instead of an execution trace consisting only of:

```text
LLM output
→ tool call
→ LLM output
→ tool call
```

an agent could emit semantic events:

```text
@read(file="auth.py")

@decision(id="retry-policy")
Use exponential backoff.

@write(file="auth.py", reason="retry-policy")

@review(type="security")

@test(suite="auth")
```

This creates a semantic trace:

```text
READ
 ↓
DECISION
 ↓
WRITE
 ↓
REVIEW
 ↓
TEST
```

Once behavior is represented semantically, it becomes possible to analyze it.

---

## Semantic analysis

The longer-term goal of AgentCue is not simply to parse annotations.

It is to make semantic metadata analyzable.

For example, a future analyzer could detect:

### Missing ownership

```markdown
@todo(priority="critical")
Rotate production credentials.
```

```text
warning:
critical todo has no owner
```

### Broken dependencies

```markdown
@depends(on="missing-task")
```

```text
error:
unresolved dependency "missing-task"
```

### Cycles

```text
task-a
  ↓
task-b
  ↓
task-c
  ↓
task-a
```

```text
error:
dependency cycle detected
```

### Missing validation

Version A:

```text
@decision
@call
@review
@write
```

Version B:

```text
@decision
@call
@write
```

A semantic diff could report:

```text
Behavioral change:

a review step was removed before a state-changing operation.
```

That is more meaningful than simply reporting that a line disappeared.

---

## Host-language independent

Markdown is the first host format, but AgentCue itself should not be fundamentally tied to Markdown.

The same semantics could eventually appear in source comments.

### Python

```python
# @todo(owner="alice") Remove deprecated authentication path
```

### TypeScript

```typescript
// @review(type="security") Validate token permissions
```

### Markdown

```markdown
@decision(id="db")
Use PostgreSQL for persistence.
```

All of these could compile into the same AgentCue IR.

This separation is important:

```text
Markdown ───────┐
Python comments ├──→ AgentCue IR ──→ analysis
TypeScript ─────┤
Agent output ───┘
```

The syntax may appear in many environments.

The semantics stay consistent.

---

## Design principles

AgentCue aims to be:

### Human-readable

Annotations should remain understandable without specialized tooling.

### Machine-deterministic

The same valid AgentCue input should produce the same semantic representation.

### Incrementally adoptable

Adding a single `@todo` to an existing Markdown file should require no migration.

### Framework independent

AgentCue should not require a particular LLM, agent framework, orchestration system, or model provider.

### Host-language independent

Markdown is the starting point, not the permanent boundary.

### Extensible

The core vocabulary should remain small while allowing richer or namespaced semantics later.

### Analyzable

AgentCue should enable deterministic tooling to reason about semantic relationships rather than repeatedly guessing intent from natural language.

---

## What AgentCue is not

AgentCue is not an agent framework.

It does not define:

* which LLM to use
* how agents reason
* how tools are executed
* how memory works
* how agents are orchestrated
* how applications should store state

AgentCue defines a semantic layer that can sit between humans, agents, and tooling.

```text
Agent Framework A ─┐
Agent Framework B ─┼── AgentCue ── analysis / tooling
Agent Framework C ─┘
```

---

## Relationship to existing ideas

AgentCue takes inspiration from concepts such as:

* Markdown
* todo.txt
* Org mode
* source-code `TODO` / `FIXME` annotations
* compiler ASTs and intermediate representations
* structured logging
* semantic event streams
* agent instruction formats such as `AGENTS.md`

AgentCue focuses specifically on portable **semantic actions, intent, and relationships embedded in text**.

---

## Project structure

An early repository may look like:

```text
agentcue/
├── README.md
├── SPEC.md
├── LICENSE
├── grammar/
│   └── agentcue.ebnf
├── schemas/
│   └── agentcue.schema.json
├── packages/
│   ├── parser/
│   ├── ir/
│   └── analyzer/
├── cli/
│   └── acue/
├── examples/
│   ├── tasks.md
│   ├── decisions.md
│   └── dependencies.md
└── tests/
```

---

## Status

AgentCue is experimental.

The initial focus is intentionally narrow:

1. define the grammar
2. define the initial vocabulary
3. define the canonical IR
4. parse Markdown reliably
5. build `acue scan`
6. build `acue extract`
7. build `acue lint`
8. validate semantic references

Expect the syntax and vocabulary to evolve while the specification is still young.

---

## Contributing

AgentCue is intended to be an open specification.

Early contributions are especially useful around:

* annotation grammar
* vocabulary design
* semantic relationships
* Markdown parsing
* IR design
* validation rules
* interoperability
* examples and edge cases
* ideas for future semantic analysis

If you have opinions about what a common semantic layer for agents should look like, open an issue or start a discussion.

---

## License

AgentCue is open source under the **MIT License**.

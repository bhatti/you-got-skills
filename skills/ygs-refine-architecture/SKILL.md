---
name: ygs-refine-architecture
description: "Use when a larger change spans multiple components and its architecture needs challenging for module depth and seam boundaries. Best with reasoning model (Opus-class)."
---

# Refine Architecture
Read `~/.claude/skills/you-got-skills/skills/shared/engineering-principles.md`. Data first, model the domain, subtract before adding.

For shared refinement protocol (questioning, challenges, CONTEXT.md, ADRs), read `~/.claude/skills/you-got-skills/skills/shared/refine-scaffold.md`.

## Approach

Interview the user relentlessly about their architectural vision until reaching shared understanding. Challenge shallow designs, push for deep modules, and resolve ambiguity at system boundaries.

Follow the questioning protocol from `shared/refine-scaffold.md`.

For distributed systems patterns, read `references/distributed-systems.md`.
For deepening strategies and dependency classification, read `references/deepening.md`.

## Architecture vocabulary

Use these terms precisely:

- **Module** — anything with an interface and an implementation (function, class, package, service)
- **Interface** — everything a caller must know: types, invariants, error modes, ordering, config
- **Depth** — leverage at the interface. **Deep** = lots of behavior behind a small interface. **Shallow** = interface nearly as complex as implementation (avoid)
- **Seam** — where an interface lives; a place behavior can be altered without editing in place
- **Adapter** — a concrete thing satisfying an interface at a seam
- **Leverage** — what callers get from depth
- **Locality** — what maintainers get from depth: change/bugs concentrated in one place

### Key principles
- **Deletion test**: imagine deleting the module. If complexity vanishes, it was a pass-through. If complexity reappears across N callers, it was earning its keep.
- **Deep over shallow**: prefer modules with small interfaces and rich implementation
- **One adapter = hypothetical seam. Two adapters = real seam.**

## Step 1: Find existing architecture docs

```bash
ls docs/architecture/*.md 2>/dev/null
ls docs/adr/*.md 2>/dev/null
```

Read existing docs. If none exist, ask the user for their architectural vision.

## Step 2: Explore codebase

Understand current system boundaries, dependencies, module depth. Note where you experience friction:
- Where does understanding one concept require bouncing between many small modules?
- Where are modules **shallow** (interface nearly as complex as implementation)?
- Where do tightly-coupled modules leak across their seams?
- Which parts are untested or hard to test through their current interface?

## Step 3: Refine through questioning

### Module boundaries
- What are the key modules? Are their interfaces small or large?
- Apply the deletion test: would deleting this module concentrate complexity or disperse it?
- Is there depth here (lots of behavior hidden) or is it pass-through?

### Seams and testability
- Where are the natural seams between modules?
- Can each module be tested through its interface with real implementations?
- If mocks are required internally, what design change would eliminate that need?

### Data flow & state
- How does data move through the system? Are transformations at clear boundaries?
- Where is state created, stored, and destroyed?
- Is data immutable as it flows? Or mutated in place (aliasing risk)?
- Can you trace a request end-to-end through the architecture?
- Are state transitions explicit (FSM) or implicit (boolean flags)?
- Can invalid states be represented? If so, how to make them impossible?

### Functional architecture
- Is there a clear functional core (pure logic) vs imperative shell (I/O)?
- Are side effects pushed to the edges?
- Can pipelines be composed from independent, stateless stages?
- Are errors values in the type system (Result types), not exceptions?

### Failure and recovery
- What happens when each module fails? Blast radius?
- Where are single points of failure?
- Can the system degrade gracefully?

### Evolution
- Which parts of this will change frequently? Are those behind stable interfaces?
- What would break if you needed to swap a component?
- Is there a migration path from current state to this architecture?

Follow the challenge patterns from `shared/refine-scaffold.md`.

Additional architecture-specific challenges:
- "This component has 12 methods but each just delegates. That's a pass-through, not depth. What would it look like to collapse those callers into the implementation?"
- Is the complexity justified by the problem size? Could a simpler design work? (YAGNI signal)

## Step 4: Design It Twice

When a module's interface is contentious or the first design feels forced, explore alternatives in parallel. Based on Ousterhout's principle: your first idea is unlikely to be the best.

### When to invoke
- The deepening candidate has multiple plausible interfaces
- User is unsure which approach to take
- The interface "feels wrong" but nobody can articulate why

### Process
1. Frame the problem space: constraints, dependency categories, rough sketch
2. Propose 3+ **radically different** interfaces (not variations on the same theme):
   - **Minimal** — 1-3 entry points max, maximize leverage per call
   - **Flexible** — support many use cases and extension
   - **Common-case optimized** — make the default trivial, push complexity to rare paths
   - **Ports & adapters** — (if cross-seam dependencies exist) design around injection
3. For each, state: interface shape, usage example, what's hidden, dependency strategy, trade-offs
4. Compare by **depth** (leverage), **locality** (where change concentrates), and **seam placement**
5. Recommend one with reasoning, or propose a hybrid

## Step 5: Inline documentation updates

Follow CONTEXT.md and ADR rules from `shared/refine-scaffold.md`.

Additional architecture-specific CONTEXT.md rules:
- Show relationships between concepts
- Keep implementation details out — this is a glossary, not a spec

## Step 6: Write

Ensure directory exists:

```bash
mkdir -p docs/architecture
```

Write to `docs/architecture/<slug>.md`.

Read `~/.claude/skills/you-got-skills/templates/design-doc.md` for structure.
Read `~/.claude/skills/you-got-skills/templates/adr.md` for recording key decisions.

## Step 7: Completion

Report **DONE** with the file path.
Suggest: `/ygs-review-architecture` for critique.

# Workflow

This document defines the working method and architectural discipline enforced
across all work in this project. It is written for any participant — human or
agent — resuming from the project record alone.

---

## The Method

Every unit of work, regardless of size, follows the same shape:

1. **Observe.** Read the current state from the code, tests, and project record.
   Reconcile what is documented with what is actually true.
2. **Declare current state.** State it plainly. Do not interpret or editorialize.
3. **Define the expected outcome.** What will be true when the work is done that
   is not true now? Keep it concrete and checkable.
4. **Derive stop conditions.** Stop conditions come from the gap between current
   state and expected outcome. Each one must be verifiable by a command, a test,
   or direct observation — not by feel.
5. **Define steps.** The ordered path from current state to stop conditions.
   Steps are small. Each step leaves the project in a valid, committable state.
6. **Define constraints and out-of-scope.** What is explicitly excluded from this
   unit of work. Scope creep is refused here, not discovered later.
7. **Pause for approval.** Declare the plan; do not begin implementation until
   the participant who owns the work confirms it.
8. **Implement.** Build only what was declared. Do not expand scope because the
   code is warm.
9. **Consolidate.** Remove accidental complexity, temporary scaffolding, and
   anything that drifted in during implementation.
10. **Verify.** Run the stop conditions. If a stop condition cannot be met, name
    the limitation — do not adjust the condition to fit the result.
11. **Review.** Look for bugs, frailties, stale assumptions, and missed small
    improvements inside scope. Fix what is found; reverify.
12. **Document.** Update any project record that reflects the area touched.
    Documentation reflects the resulting state, not the process of getting there.
13. **Park.** Record the outcome, evidence, limitations, and deferrals. The next
    provisional step must be derivable from the parked record alone.
14. **Reorient.** Read the parked state before declaring the next unit of work.
    Do not carry forward assumptions from memory.

These fourteen steps can be understood as five phases:

| Phase | Steps | Question |
|---|---|---|
| **Establish** | Observe → Declare current state | What is actually true? |
| **Determine** | Expected outcome → Stop conditions → Steps → Constraints | What needs to become true? |
| **Authorize** | Pause for approval | Is this the work we intend to undertake? |
| **Execute** | Implement → Consolidate → Verify → Review | Make it true and demonstrate it. |
| **Conclude** | Document → Park → Reorient | Preserve the resulting state and resume from evidence. |

---

## Addendums

- Keep units of work small. Tightly scoped work is easier to test, easier to
  park, and easier to resume.
- Approval is explicit. Proposals are made in words; implementation begins only
  after the approving participant confirms in words.
- Do not expand feature scope to get unstuck. Stop, name the question, and ask.
- Future steps are provisional. Evidence from completed work may change the
  planned path, and that is correct behavior. The plan serves the project. The
  project does not serve the plan.
- Proof over vibes. If a claim matters, capture a command and its result.
- Keep user-facing documentation plain. It should help someone understand what
  this is without sounding like a generated product brochure.

---

## Parking

Parking is a lifecycle transition, not a completion claim. A unit of work may
be parked because it is complete, because it is blocked, or because continuing
it is no longer justified. The parked record must distinguish these:

| Lifecycle | Active, Parked |
|---|---|
| **Outcome** | In progress, Verified complete, Incomplete, Blocked |

A parked entry records: the outcome state, the commit identifier at closure,
verification evidence (commands and their results), named limitations, deferrals,
and the next provisional step.

A unit of work is parked only when all of these are true:

- The outcome state is recorded honestly.
- Scope and non-goals remain intact, or any deviation is recorded.
- All stop conditions have been verified, or skipped conditions explain why.
- A commit identifier anchors the parked state.
- Verification evidence supports the recorded outcome.
- No background process required by this work is still running.
- Temporary files are removed or classified as deliberate runtime artifacts.
- Documentation reflects the resulting state.
- The next step is short, concrete, provisional, and derivable from the record.

---

## Implementation vs. Experimentation

Not all units of work are implementations. Some are experiments.

**Implementation** has a known expected behavior. Stop conditions are concrete
and verifiable before work begins. Success means the stop conditions are met.

**Experimentation** has an initially unknown result. The expected outcome is an
observation, not a behavior. Stop conditions describe the faithful recording of
findings — not a predetermined answer. An experimental result that disproves a
hypothesis is not unsuccessful work. Failing to record it faithfully is.

Declare which kind of work is being undertaken at the start. The method is the
same; the success criteria are different.

---

## Architectural Discipline

The layers below describe responsibilities and permitted dependency directions.
They are not a mandatory checklist. A sufficiently simple application may
consist of an entry point and a small number of components. It should not
acquire intermediary layers merely to satisfy the model.

Introduce a layer only when its responsibility is genuinely required. Do not
manufacture machinery to satisfy the diagram.

What the model does enforce:

- Dependency direction flows downward. Lower layers do not import from higher ones.
- No circular dependencies.
- No hidden coupling between unrelated peers.
- Responsibilities are located at the appropriate layer, not wherever is convenient.

```
Composition Root
  └── Harness
        └── Application
              └── Orchestrator / Entry Point
                    └── Domain Manager
                          └── Component
```

### Layer definitions

**Composition Root** constructs and connects the participants. It is the only
place where application code is imported and wired together. This is not an
architectural violation — it is the designated location for that responsibility.
Placing it here explicitly prevents future builders from solving a perceived
problem with dynamic discovery, plugin registries, or other unnecessary
machinery.

**Harness** owns the process: the runtime lifecycle, shared infrastructure
(event systems, UI roots, communication channels), and the bridge between
the platform and the application layer. It knows about registered applications
through a defined protocol (identity + event surface) and nothing else. The
harness implementation itself never imports application code.

**Application** satisfies the harness protocol. It owns the application's
event surface, creates and tracks its windows or views, and manages the
application lifecycle. It does not implement domain logic — it delegates to
surfaces and to the layers below.

**Orchestrator / Entry Point** determines the sequence of operations for a
given entry path (UI event, CLI argument, API call). It coordinates managers
without implementing their internal logic.

**Domain Manager** owns a functional domain: its state, its rules, and the
coordination of the components it governs. It does not perform low-level
operations itself — it delegates to components.

**Component** performs a specific, self-contained operation. It exposes a clear
interface and has no knowledge of the layers above it. It is independently
testable.

### Functional reuse

Before introducing a capability, investigate whether an equivalent capability
already exists in the project. Reuse it through its appropriate interface.

If reuse requires inappropriate coupling — importing across application
boundaries, inverting dependencies, or acquiring unrelated responsibilities —
investigate the smallest justified extraction rather than duplicating or
generalizing speculatively.

Reuse functionality without inheriting unrelated application responsibilities.

### Boundaries enforced in practice

- Surfaces depend only on the persistence and acquisition layers below them.
  No surface imports from a sibling application's internals.
- Security constraints (credential handling, access restrictions, secret
  management) are enforced at the component boundary, not the surface.

### Illustrative application structure

The table below is an example of how the architecture has been applied in
practice. It is not a template to copy — it demonstrates the pattern of
distinct applications sharing a common harness, each owning a vertical slice
of functionality and registering through a shared protocol.

| Application | Role |
|---|---|
| **Harness** | Process owner, event bus, UI root, bridge |
| **App A** (e.g. source scanner) | Scans a domain, compiles snapshots, exports context |
| **App B** (e.g. design journal) | Structured append-only records — register schemas, browse entries |
| **App C** (e.g. data capture) | Acquires external data into local storage; browse and inspect |

The pattern to notice:

- Each application registers with the harness through a common protocol.
- Each is independently testable without the harness running.
- Each owns its own storage, its own UI surface, and its own domain logic.
- The harness does not know what any application does — only that it
  satisfies the protocol.

---

## Reference Patterns

The sections below are concrete, proven implementations of the architecture
above. They are defaults to reach for — not requirements to satisfy. When
the technology or domain changes, translate the shape; do not discard it and
start from scratch.

### Pattern: Tkinter Harness (default desktop surface)

This pattern has been used successfully for multi-application desktop tools.
It can be adapted to other UI toolkits by translating the platform-specific
details while preserving the structural relationships.

**Composition Root** — a single entry point (e.g. `src/app/main.py`) that
imports and wires every participant. Example responsibilities:

```python
# main.py — composition root
# Creates the Tk root, the event store, the event bus, and the bridge.
# Instantiates each application.
# Registers each application with the harness.
# Starts the Tk main loop.
```

**Harness** owns: the Tk root window, the event store, the event bus, and the
bridge that delivers callbacks to the UI thread. It knows about registered
applications through a protocol like:

```python
class AppProtocol(Protocol):
    name: str
    def event_handlers(self) -> dict[str, Callable]: ...
```

The harness never imports application code. It calls `event_handlers()` to
wire up events and nothing more.

**Application** satisfies the protocol. It owns its windows (Tk `Toplevel`
instances), its event surface, and its lifecycle (`close()`). It delegates
domain logic downward — it does not implement business rules itself.

**Thread bridge pattern** — Tk is single-threaded. Long-running work executes
in background threads and delivers results to the UI thread through the
bridge (e.g. `root.after()` or a queue). This is a platform constraint, not
an architectural choice — but it must be respected at the harness level so
individual applications do not each solve it differently.

**Boundary rules for this pattern:**

- Surfaces depend only on the persistence and acquisition layers below them.
  No surface imports from a sibling application's namespace.
- Security constraints (GET-only acquisition, key-from-file, no credentials in
  logs or outputs) are enforced at the component boundary, not the surface.
- Each application registers with the harness via the shared protocol.
- Each is independently testable without the harness running.

**Worked example — application roster:**

| Application | Namespace | Role |
|---|---|---|
| **Harness** | `mapper/` | Process owner, event bus, Tk root, bridge |
| **ProjectMapper** | `projectmapper/` | Scans source trees, compiles SQLite snapshots, exports Markdown context |
| **SchemaToucher** | `schematoucher/` | JSONL design-journal tool — register schemas, append entries, browse spines |
| **DataMapper** | `datamapper/` | Captures REST API asset data → SQLite; browse companies → assets → fields |

This roster demonstrates the variety: a scan-and-snapshot tool, an append-only
journal, and a data-capture browser — each structurally identical from the
harness's perspective, each completely different in domain.

### Appendix I: Translating to other surfaces

The Tkinter pattern above maps onto other UI technologies:

| Tkinter concept | Web equivalent | CLI equivalent |
|---|---|---|
| Tk root window | Server / framework instance | Process entry point |
| `Toplevel` windows | Routes / pages | Subcommands |
| Event bus | Message broker / pub-sub | Signal handlers / hooks |
| `root.after()` bridge | Event loop / async dispatch | Async task queue |
| `MapperApp` protocol | Plugin interface / middleware | Command registry |

The structural relationships are the same. The harness owns the runtime. The
applications register through a protocol. Each application owns its vertical
slice. The dependency arrow always points downward.

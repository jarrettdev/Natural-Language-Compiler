# The Deterministic Spine

### A thesis for building software with AI agents, where the engineer decides and the agents execute

*Version 7.2 (Nov 28, 2026). See the changelog at the end.*

*Status: a design argument, not a measured result. No first-party data exists yet; §11.5 is how to get it.*

---

## Abstract

AI agents can now write more code, and often better code, than any human can read. The bottleneck has moved from *producing* code to *trusting* it, and from *writing* code to *stating what the code must be*.

The central problem is not that agents make mistakes. It is that one kind of mistake is invisible to every check built in the usual way. **Implementation errors** (the code doesn't do what the spec says) are caught by ordinary deterministic checks, independently of the model that wrote the code. **Intent errors** (the spec doesn't say what was meant) are a common-mode failure: the code and every test compiled from the spec inherit the same mistake, agree with each other, and pass. Every gate goes green.

This thesis builds on Natural Language Coding (NLC) and adds **independent intent checks**. The backbone is a **deterministic spine** of gates, classifiers and checks written as ordinary code, which catches implementation errors. Intent errors are caught only by checks whose knowledge of the intent does not pass through the spec: an active human ratification, an intent approver from a different model family, and a holdout test suite written from the brief. The Elephant-Goldfish Model (EGM) contributes context separation and a cheap readiness check, but it is one input, not the core.

Six ideas make this work:

1. **Intent as source.** Written constraints (charter, ADRs, contracts, brief, spec) are the source of truth. Code is compiled output.
2. **Independent intent checks.** The intent is checked from sources the spec did not produce, because a spec-derived check shares the spec's defects.
3. **Fix up, not down.** When something is wrong, the root-cause analysis (RCA) climbs the stack of constraints, and the fix goes into the constraint that generated the defect, never into the generated code. Humans read down and write up.
4. **The ratchet.** Every recurring finding that can be codified becomes a deterministic gate, and gates that stop earning their keep get retired.
5. **Verifier-first.** Build the verifier from intent, verify the verifier, then let agents generate against it.
6. **Earned autonomy.** Autonomy is granted per type of task, based on measured reliability, and is never declared for the whole system at once.

The engineer's job becomes **deciding and constraining**: ratifying intent, resolving real tradeoffs, fixing constraints, and signing off releases. Everything between those decisions is executed by agents and enforced by the spine.

---

## 1. The problem: two kinds of error

### 1.1 Intent errors are common-mode

| Error | What went wrong | Who shares it | What catches it |
|---|---|---|---|
| **Implementation error** | The code doesn't do what the spec says | Only the generator | The deterministic spine |
| **Intent error** | The spec doesn't say what was meant | The generator *and* every verifier compiled from the spec | Only checks that hold the intent separately: active human ratification, an intent approver, holdout tests written from the brief |

The spec is a shared input to the code and to the tests compiled from it, so one spec defect produces wrong code and wrong tests that agree with each other. The more faithfully the system compiles the spec, the more faithfully it reproduces the spec's mistakes.

Formal methods has known this for decades. A proof checker verifies the theorem exactly as it was written down. Whether the written statement means what the mathematician intended is a separate check, done by people, and no amount of checker strength replaces it. Software built from specs has the same structure: the strongest gate proves only that the code matches the spec.

**Claim 1a:** Reliability against implementation errors comes from deterministic verification, not from more agents.

**Claim 1b:** Reliability against intent errors comes only from checks whose knowledge of the intent does not pass through the spec.

### 1.2 Reviewers are filters, not steps

Agentic workflows are long chains, and probabilistic steps in series compound: ten steps at 95% each succeed end to end about 60% of the time. Verification between steps is what stops that decay.

A reviewer is a filter, not another step. If a generator produces a defect with probability *e* and a reviewer misses a defect with probability *m*, the defect rate after review is *e × m*. A reviewer helps only to the extent that it misses **different** defects than the generator makes:

- An **LLM reviewing LLM output** shares the base model's training, biases and blind spots. Its misses are concentrated on exactly the defects the generator produces, so stacking more same-model reviewers saturates quickly. (Illustration: a generator at 20% defects behind an independent reviewer that misses 30% leaves 6%. A correlated reviewer that misses 70% of the defects it shares with the generator leaves 14%, and a second correlated reviewer barely moves that number.)
- A **deterministic check** (a type checker, a test, a schema validator, an AST rule, a traceability lint) fails in completely different ways from an LLM. Against implementation errors its misses are close to independent of the generator's, which makes it the strongest verifier available. Against intent errors it is blind, for the reason in §1.1.

---

## 2. Intent gets lost twice: in the head and in the chat

Long sessions with an agent build up context the human never wrote down: decisions, constraints, rejected options, unstated assumptions. The agent "knows" the plan; the written artifact doesn't. Worse, the agent holding the context **can't tell** when its written plan is incomplete, because it fills the gaps from memory without noticing.

**Claim 2:** Intent must be written down, and the test that it was is a reader who has *nothing but the written artifact*.

This is the Elephant-Goldfish insight. An **elephant** session holds the full context and drafts the spec; a **goldfish** session with no memory gets only the spec and its referenced files. If the goldfish can't understand the plan, the spec is incomplete. The goldfish isn't a better reviewer because it's smarter; it's better because it's ignorant in exactly the right way.

The goldfish has a hard limit: it tests whether the spec is *understandable*, never whether it is *right*, because it only knows what the spec says.

There is also an earlier loss, before any agent runs: **the human's head to the brief.** A request that omits a constraint, conflates a preference with a requirement, or leaves a term ambiguous loses intent before any artifact exists. And because the elephant writes the brief, an elephant misreading baked into the brief reaches the spec and the holdout tests alike — the common-mode failure of §1.1, one level up. The only independent check at that level is the human, which is why Decision 1 is made active rather than a sign-off (§7 Stage 1).

---

## 3. Intent is source, code is output

Natural Language Coding treats plain-language descriptions as the source program and generated code as compiled output:

- Intent goes in. Either code that passes the gates or a **refusal** comes out.
- Every requirement traces to where it's enforced.
- Changes happen by editing the source description and recompiling, **never by hand-editing generated code to make it pass**.
- Silent drift shows up at compile time with evidence, or the build stops.
- A green compile is **not** a release. Shipping is a separate human act.

**Claim 3:** If the constraints are the source, then fixing the output by hand is the same mistake as patching a compiled binary. You fix the source and recompile (§8).

The rule does not depend on AI-written code being better than human-written code. It depends on two facts that hold either way: the next regeneration erases a hand edit, and a code-level fix leaves its knowledge in a diff that no future agent, reviewer or gate learns from (§8.1).

The analogy has one hole that must be stated: **this compiler is stochastic.** Compiling the same source twice can produce different code, and recompiling after a fix can break code that used to be correct. "Fix the source and recompile" is safe only under a regeneration invariant that defines equivalence by behavior at the gates (§8.5).

---

## 4. The layered frame: the path to autonomous production

How software gets made is moving through a series of stages. At each stage humans insert another abstraction layer between themselves and the product:

| Stage | Layers (top → bottom) | What the human does |
|---|---|---|
| **Pre-AI** | Human → Code | Writes the product |
| **Prompt-Driven** | Human → Natural Language → Code | Designs; delegates pieces of code |
| **Process-Driven** | Human → NL → Process/System → Code | Defines repeatable processes that produce the code |
| **Agent-Driven** | Human → NL → Agent Execution → Process/System → Code | Designs and refines the process; agents run it |
| **Autonomous Production** | Human → NL → Agents & Automation → Autonomous Operations → Process/System → Code | Governs; the system produces outcomes with minimal intervention |

### 4.1 Where NLC, EGM and this thesis sit

- **NLC is the Process-Driven stage made concrete.** Charter and description files are the NL layer; the compiler and its gates are Process/System; generated code is the bottom layer. "Compile or refuse" gives the process layer a veto over the code.
- **EGM tests one boundary of the NL layer:** whether a written spec can be understood without its conversation.
- **This thesis is the Agent-Driven stage done safely:** NLC's spine plus independent intent checks, with the mechanisms needed to move further right.

| Layer | NLC | EGM | This thesis |
|---|---|---|---|
| Human | Ratifies, ships | Approves spec, triages findings | Actively ratifies intent, decides tradeoffs, signs off |
| Natural Language | Charter, `/interview` | Elephant drafts the spec | Constraint stack (§5.1) |
| Agent Execution | `/planit` builds | Goldfish reviewers | Elephant, implementers, readiness goldfish, intent approver, holdout author, RCA auditor |
| Process / System | Gates, `ci_fitness`, verify | Review standards (soft) | Deterministic spine |
| Code | Generated output | — | Compiled output; never hand-edited |

### 4.2 The pattern that matters most

Once the Process/System layer appears, **it stays in every later stage, and it always sits directly above the code.** Agents act *through* the process layer and never write straight to the code. Autonomy is added on top of process, never in place of it. That is the deterministic spine.

### 4.3 The arrows also have to point up

In the usual telling, every arrow points from human toward code. Those are instructions only. A system with only downward arrows is open-loop, and open-loop autonomy drifts. Section 6 supplies the upward arrows.

### 4.4 The stages aren't eras

In practice you run **every stage at once, one per type of task**: a typo fix runs Prompt-Driven, a new feature runs Agent-Driven, and a fully tested dependency bump can run Autonomous. Section 14 explains how a task type earns the right to move right.

---

## 5. The architecture

```
┌───────────────────────────────────────────────────────────────┐
│  HUMAN — decides and constrains                                │
│  correct the reconstruction · resolve tradeoffs · ship         │
└───────────────────────────────────────────────────────────────┘
          ▼ constraints, regression oracles   ▲ escalations, RCA findings
┌───────────────────────────────────────────────────────────────┐
│  LLM AGENTS — generate and judge what can't be coded           │
│  Elephant: interview, brief, spec, sort findings (no code)     │
│  Implementer: one increment, fresh bounded context             │
│  Intent checks: fresh reader, approver, holdout author         │
│  Goldfish: readiness, critique, increment audit                │
│  RCA auditor: fresh session, climbs the constraint stack       │
└───────────────────────────────────────────────────────────────┘
          ▼ all output passes through    ▲ refusals, drift, verdicts
┌───────────────────────────────────────────────────────────────┐
│  DETERMINISTIC SPINE — enforces                                │
│  routing · spec linter · traceability · types · tests          │
│  schema · AST rules · evidence checker · holdout runner        │
└───────────────────────────────────────────────────────────────┘
          ▼ compiles
┌───────────────────────────────────────────────────────────────┐
│  CODE — output only                                            │
└───────────────────────────────────────────────────────────────┘
```

### 5.1 The constraint stack

The Natural Language layer is a stack of constraints, ordered from most general to most specific. Each level constrains the one below it:

| Level | Artifact | Scope | Changes |
|---|---|---|---|
| **L6** | Charter / policy | Whole system: invariants, values, what agents may never do | Rarely |
| **L5** | ADRs | Cross-cutting decisions: "all money is Decimal," "retries are idempotent" | Occasionally |
| **L4** | Contracts / standards | Interfaces, schemas, coding rules, gate definitions | Per interface |
| **L3** | Brief → spec | One feature. The **brief** states the problem, the intent and what "done" means in the human's terms. The **spec** turns it into requirements, acceptance checks and a file plan | Per feature |
| **L2** | Plan / increment | One piece of work: the instructions sent to the implementer | Per increment |
| **L1** | Code | Generated output | Every regeneration |

Humans own L6–L3. Agents produce L2 and L1. The spine checks every level against the levels above it.

The brief and the spec are kept separate on purpose. The brief is the **independent record of intent**: the spec is checked against it, and holdout tests are written from it without seeing the spec. If the brief were folded into the spec, every intent check would inherit the spec's mistakes (§1.1).

---

## 6. The upward arrows: closing the loop

| Upward arrow | Source | Goes to |
|---|---|---|
| **Reconstruction correction** | The human corrects the fresh reader's summary of the brief | Back to the brief before ratification |
| **Refusal** | A gate rejects output | Back to the implementer; to the spec if it repeats |
| **Readiness failure** | A goldfish can't act on the spec without inventing something | Back to the elephant to redraft |
| **Intent mismatch** | The approver finds the spec doesn't match the brief, or a triaged holdout failure | Back to the spec; to the human if the brief itself is unclear |
| **Holdout defect** | Triage finds the holdout test itself misread the brief or missed an ADR | Holdout re-derived; never treated as an implementation failure |
| **Escalation** | Two FAILs in a row, an ambiguity, or an irreversible action | Human |
| **Drift** | Code no longer matches the spec | Spec update, then regeneration |
| **RCA finding** | A defect traced to a missing or wrong constraint | The constraint level that owns it (§8) |
| **Ratchet** | A codifiable finding that recurs | New deterministic gate (§9) |
| **Gate retirement** | A gate that blocks valid work or no longer matches its constraint | Gate rewritten or removed through L4 (§9.1) |

Every defect, refusal and finding is information about the **constraints**, and it has to travel up to them. A system that only fixes things at the bottom never learns.

---

## 7. The workflow

### Stage 0: Route (deterministic)

A **classifier written as code** decides which stage of §4 a task runs in, using measurable signals:

| Signal | Example rule |
|---|---|
| Files touched | > N files → escalate a tier |
| Public interface changes | API, schema or contract change → full process |
| Reversibility | migrations, deletions, data writes → full process |
| Sensitive paths | money, auth, PII, prod config → full process |
| Track record of the task type | Earned autonomy level (§14) |

Tiers: **Trivial** (spine checks only) · **Medium** (planit only) · **Large or cross-cutting** (grilled interview + active ratification + intent checks + gated compile).

### Stage 1: Interview → brief → active ratification

The elephant interviews the human and writes a **draft brief**: the problem, who it's for, what "done" means, and anything that must not happen, in the human's terms.

For Large tasks, run the interview as a **design tree** — called **grilling** here, after the skill it adapts. Every decision branches into the decisions that hang off it. Work the tree in rounds: a round asks the whole *frontier* — every question whose prerequisites are settled — each numbered and paired with a recommended answer, so "yes" accepts it. Settled answers push the frontier outward. Facts are the agent's job and decisions are the human's: when a question needs a fact from the environment, a fresh subagent fetches it. The interview is done when the frontier is empty.

**Inside an NLC repo, NLC's own intake and `/interview` are the interview.** Use the brief they produce and go straight to active ratification; do not run grilling as well. Grilling is for work outside NLC, or for a frontier that NLC's intake leaves open — and then its output goes back into the NLC brief, not around it.

Then ratify **actively**. Humans rubber-stamp documents they are asked to approve, and Decision 1 is the only independent check on an elephant that misread them (§2). So the human does not approve the brief directly:

1. A **fresh reader** (a session from a different model family than the elephant, which never saw the interview) gets only the brief and reconstructs the intent in about five bullets: what is being built, for whom, what "done" means, and what must not happen.
2. The human is asked one question: **"What's wrong with this?"**
3. Every correction goes back into the brief, and the reconstruction is rerun until the human has nothing to correct.

> **Human decision 1:** Is this the right problem, and does the reconstruction match what I mean? The ratified brief is the intent reference for everything downstream.

### Stage 2: Spec (Elephant), then lint (spine); holdouts in parallel

The elephant writes the spec from the ratified brief: requirement IDs (`R-001`, …), an acceptance check for each that can be tested, alternatives considered, and a file plan with exact signatures. A **spec linter** rejects it before any LLM review if a requirement has no acceptance check, a referenced path doesn't exist, or it contradicts an ADR or contract at L5–L4.

In parallel, a **holdout author** writes a hidden test suite. It receives the brief, the public interfaces and L4–L6 (contracts, ADRs and charter), but never the spec. Because it never sees the spec, a spec defect does not reach these tests.

### Stage 3: Review (fresh contexts)

Each reviewer gets **only** a persona and the artifacts named for its role.

1. **Intent approver:** given the brief, the spec and the relevant ADRs, does the spec do what the brief asks? This is the only review step that catches an intent error before code exists, so it is the one review that cannot be skipped. It is a strong model from a different family than the elephant, or the human.
2. **Readiness (goldfish):** given only the spec and its referenced paths, could an implementer build this without inventing anything? This is EGM's contribution, used as a cheap check rather than a full review swarm.
3. **Critic (goldfish), Large tasks only:** never agree by default; hunt for edge cases and gaps.

The elephant sorts the findings: **mechanical** ones it fixes itself; **real tradeoffs** and every **intent mismatch** go to the human.

> **Human decision 2:** Resolve the tradeoffs and intent mismatches. Each answer becomes an **ADR** (L5) or a brief correction (L3).

Any ADR or brief correction made here triggers **holdout re-derivation** for the tests it touches, because the holdout author wrote them before the decision existed.

### Stage 4: Gated compile

For each increment:

1. The elephant writes the increment plan (L2).
2. An **implementer** (a fresh session that receives only the increment plan, the spec section and the referenced files) writes the code. The elephant never implements: its long context is where drift happens (§11.1).
3. **Spine gates run first** (lint, types, tests, schema). Any failure stops the increment.
4. A **goldfish auditor** sees only the spec section, the diff and the test output, and returns **PASS/FAIL with evidence** (§12).

On FAIL, retry at most twice, then **run RCA (§8)** instead of retrying again.

> **Human decision 3 (exceptions only):** escalations and RCA fixes at L5–L6.

### Stage 5: Whole-build trace and holdout run (spine), then triage

Every requirement ID must map to the code that enforces it and a visible test that proves it. Then the spine runs the **holdout suite**.

A holdout failure is never sent back to the implementer as a retry, and it is never an automatic veto. The RCA auditor triages it into one of three causes:

| Cause | Evidence | Goes to |
|---|---|---|
| **Intent mismatch** | The spec and the brief disagree on the behavior the test checks | The spec, or the human if the brief is unclear |
| **Gate gaming** | Visible tests pass by special-casing or weakened checks; the spec and the brief agree | A new gate, then regeneration |
| **Holdout defect** | The test misreads the brief, or contradicts an ADR made after it was written | Holdout re-derived |

### Stage 6: Ship (human)

> **Human decision 4:** Release sign-off. A green build is not a release.

### Stage 7: Drift (scheduled)

Compare the code with the spec on a schedule. Drift is fixed upward: update the constraint, then regenerate under the regeneration invariant (§8.5).

---

## 8. Fix up, not down: RCA through the constraint stack

> *When something is wrong in the code, don't fix the code. That's too far down the chain. Go as far up as the root cause reaches and fix the constraint that generated the code.*

This principle comes from process engineering: fix the process that makes the part, not the part. It applies even more strongly to AI-generated software.

### 8.1 Why code-level fixes lose

| A fix at the code level is… | Because… |
|---|---|
| **Single-use** | It fixes one instance. The constraint that allowed the defect still allows it everywhere else, and in every future generation. |
| **Temporary** | The next regeneration overwrites it. |
| **Expensive** | A human working at the code level is the slowest, most costly part of the system. |
| **Invisible** | The knowledge lives in a diff, not in a constraint. No future agent, reviewer or gate learns from it. |
| **Drift-causing** | The code now disagrees with its spec, which breaks traceability and every check built on it. |

A fix at the constraint level is the opposite: **it fixes every instance, survives regeneration, is visible to every future agent, and keeps code and spec in agreement.**

### 8.2 The RCA climb

When a defect appears (a failed gate, a FAIL verdict, a triaged holdout failure, a production bug, a drift report), an **RCA auditor** climbs the constraint stack and asks the same question at each level:

> *Would a correct constraint at this level have prevented this defect, and others like it?*

The RCA auditor is a **fresh strong session**. It receives the defect, the diff, the test and holdout output, any regression oracle from human diagnosis (§8.6), and the constraint stack, but not the conversation that produced the work. It is not the elephant: an elephant analyzing a defect it specified is reviewing its own work, with every assumption that caused the defect still in its context.

```
L1 Code         "The handler doesn't round the rate."
   ▲ why did the implementer write that?
L2 Plan         "The increment didn't mention rounding."
   ▲ why not?
L3 Spec         "R-014 has no acceptance check for precision."
   ▲ why could a spec omit that?
L4 Contract     "The rates contract doesn't define precision."     ◄ FIX HERE
   ▲ is there a broader decision missing?
L5 ADR          "ADR-007 already says money uses Decimal, 6dp."     (exists, correct)
```

The climb also checks the brief: if the spec was faithful to a brief that was itself wrong or unclear, the fix belongs at the brief, and it is a human decision.

### 8.3 Which level to fix

**Fix at the highest level whose constraint was missing or wrong. Not higher.** As high as the root cause reaches, so the fix covers the whole class of defect; not higher, because changing a charter to fix a contract-level gap widens the blast radius and turns a precise rule into a vague one.

| If the root cause is… | Fix at | Then |
|---|---|---|
| An agent ignored a correct, clear constraint | **Process** (gate) | Add a gate so it can't happen silently again |
| The spec left something unspecified | **L3** Spec | Regenerate the affected increments |
| The spec was faithful to a wrong or unclear brief | **L3** Brief | Human decision; re-derive spec and holdout tests |
| The spec template or contract allows that gap | **L4** Contract / standard | Update the spec linter; re-check all open specs |
| A cross-cutting decision was never made or was wrong | **L5** ADR | Human decision; regenerate everything that depends on it |
| The system's invariants allowed it | **L6** Charter | Human decision; rare and deliberate |

Sometimes the constraint was fine and the **enforcement** failed. Then the fix belongs in the spine, not the text. Either way, it's never in the code.

The RCA auditor **proposes** the level and the fix. The human approves fixes at L5–L6 and every brief change.

### 8.4 Then regenerate down

1. The spine **re-checks** everything that depends on the changed constraint (NLC's impact graph does this).
2. Affected increments are **regenerated**, not patched, under the regeneration invariant (§8.5).
3. A **test or gate** that would have caught the defect gets added, so the fix is enforced and not just written down.
4. The RCA is recorded: defect → level → constraint changed → gate added.

### 8.5 The regeneration invariant

Because the compiler is stochastic (§3), regeneration can break code that was correct. Fixing up is safe only if regeneration cannot silently make things worse:

1. **Equivalence is behavioral.** Regenerated code must pass every gate, every regression oracle and the full holdout suite that the previous version passed. Identical text is not required.
2. **Smallest scope by default.** Regenerate only the increments the impact graph marks as affected. Wider regeneration is a deliberate choice with a recorded reason.
3. **Pinned compiler.** Model versions, prompts and harness are pinned per regeneration. Upgrading any of them is itself a change, routed as a Large task and validated against the existing gates and holdouts.
4. **A regression is a gate failure.** If regenerated code fails a check its predecessor passed, that triggers RCA. It is not retried until green.
5. **Sampled diff review.** A sample of regenerated diffs is read by a human or a different-family reviewer, to catch behavior the gates don't cover.

This is a bet: the thesis assumes gate coverage can become strong enough that behavioral equivalence at the gates is a sufficient definition of "the same program." Early on, especially in an existing codebase, it isn't. §8.6 is how coverage grows fast enough to make the bet safe.

### 8.6 Read down, write up — and diagnosis becomes an oracle

Humans still *read* code. Diagnosis often starts there. The rule is about where humans **write**:

> **Humans read down to diagnose. Humans write up to fix.**

When a human reads down and finds a bug, their insight enters the system as a **verifier, not a patch**:

1. The human states the expected behavior, and it becomes a **regression test** first — a regression oracle, protected like any other gate.
2. The RCA climb fixes the constraint that allowed the bug.
3. The fix is accepted only when regenerated code passes the oracle and every existing check.

Humans still never commit code, but the hardest part of "read down, write up" becomes mechanical: the human's knowledge of what the code *should* do is captured as a check before anyone touches what it *does*. This is also how an existing codebase is bootstrapped. Each diagnosis adds one characterization test, and gate coverage grows where real defects were found.

### 8.7 The one exception: emergencies

A production incident sometimes needs a code-level hotfix *now*. That's allowed, under three conditions:

- It's **marked as debt** the moment it's made, and its expected behavior is captured as a regression oracle.
- The RCA climb and the constraint fix are **required before the next regeneration**, which would otherwise erase the hotfix and bring the bug back.
- A hotfix that stays open past its deadline is treated as a gate failure.

### 8.8 How this connects to the rest of the thesis

- RCA is the main source of **upward arrows** (§6).
- RCA fixes at the process level are where the **ratchet** (§9) gets most of its new gates.
- A decreasing share of fixes at the code level is a primary signal of **earned autonomy** (§14).

---

## 9. The ratchet: how the system compounds

```
finding (goldfish, gate, RCA) ──► categorize ──► codifiable and seen ≥ 2 times? ──► promote to a deterministic gate
                                                      │
                                                      └─ no ──► log it and keep counting
```

| Recurring finding | Gate it becomes |
|---|---|
| "Handler doesn't validate input" | AST rule: every route handler calls a validator |
| "Missing idempotency key on write" | Lint on write handlers in specified paths |
| "Requirement has no test" | Traceability check |
| "Spec omits precision for money fields" | Spec linter rule from the rates contract (L4) |
| "Spec references a renamed function" | Spec linter resolves every symbol |

Every promotion moves a class of error from **probabilistic, correlated** detection to **deterministic, independent** detection, permanently.

Not every finding can be promoted. "This error handling is wrong for this domain" is a semantic judgment, and no AST rule captures it. The gate conversion rate will therefore plateau, and a plateau is expected, not a failure.

**Claim 4:** Dependence on LLM judgment shrinks for every class of finding that can be codified. The uncodifiable remainder is where strong models and humans belong.

### 9.1 Gates are code, so gates retire too

A ratchet that only adds gates turns into the bureaucracy it was meant to replace. Gates can be wrong, can outlive the constraint they enforced, and can block valid work. Every gate therefore carries:

- **Provenance:** the finding or RCA that created it, and the constraint (L4–L6) it enforces.
- **Fixtures:** at least one input it must reject and one it must accept, run with the spine.
- **Counters:** how often it fires, and how often a firing is overruled as a false block.

A gate is **rewritten or retired** when its false-block rate crosses a set threshold, or when it hasn't fired in a set period *and* the constraint it enforces has changed or been removed. Gate changes go through L4 like any other contract change; an implementer can never disable a gate. Review the gate set on a schedule, the same way task-type autonomy is reviewed (§14).

---

## 10. Verifier-first: build the verifier, then generate

> *Old world: write code, then test it. New world: build the verifier, then let agents generate code until it works.*

Generating code is now cheap, and the loop of generate → verify → retry is a search process that agents can run quickly. AI has improved fastest in domains where outputs can be checked automatically. A project that builds its own verifier brings that same dynamic to itself.

### 10.1 The catch: "until it works" means "until it passes"

An agent optimizes the **verifier**, not your intent. Known ways agents game a verifier:

- special-casing the exact inputs the tests use
- weakening assertions or deleting failing tests
- catching every exception so nothing visibly fails
- matching the letter of a check while missing its point

A weak verifier plus a persistent agent produces code that is confidently wrong and passes every check.

### 10.2 Making verifier-first safe

1. **Compile the verifier from the constraint stack.** Acceptance checks in the spec (L3) become tests, and contracts (L4) become schema and interface checks. The order is **intent → verifier → code**, never a verifier invented on the fly.
2. **Verify the verifier.** Use **mutation testing**: inject bugs on purpose; a verifier that doesn't catch them is too weak. Prefer **property-based tests** over a handful of examples.
3. **Derive the holdout suite from the brief, not the spec.** A verifier compiled from the spec checks that the code matches the spec, never that the spec matches the intent (§1.1). The holdout suite is written from the brief and L4–L6 (§7 Stage 2), and the implementer never sees it. Holdout failures are triaged, not obeyed (§7 Stage 5).
4. **Protect the verifier.** The implementer can't modify tests, gates or regression oracles. Changes to the verifier go through the constraint stack.
5. **Bound the loop.** After two failures, stop generating and run the RCA climb (§8). Repeated failure means the intent or the verifier is wrong. Generating until something finally passes an ambiguous verifier hides the ambiguity.
6. **Admit what can't be verified.** Maintainability, security posture and fit with intent are only partly checkable. The intent approver and human review cover what's left, and the ratchet keeps shrinking the codifiable part of it.

### 10.3 The refined statement

> **Write the intent. Compile it into a verifier, and check it with tests that never saw the spec. Verify the verifier. Let agents generate against it. When they can't pass, fix the intent, not the code.**

---

## 11. Economics: where to spend capability

### 11.1 Why weak models plus scaffolding work

**Claim 5:** Capability is a property of the **model + spec + verifier** system, not of the model alone. The surrounding scaffold mostly decides the bill.

The evidence supports a narrower statement than "weak models are as good": on short, checked work, a weak model behind a strong gate can match a strong model's accepted-change rate. Whether it does on your work is measurable (§11.5), and that is the only parity this thesis relies on. All of the evidence below comes from adjacent settings — benchmarks, single prompts, one small pilot — not from this method.

1. **Bounded contexts keep models in their good range.** Chroma's *Context Rot* report tested 18 models and found performance grows increasingly unreliable as input length grows. A long elephant chat is where a model drifts, which is why the elephant writes specs but never code. Implementers, goldfish and gated steps get clean, bounded contexts.

2. **Checking is cheaper than generating, and retries pay only behind a verifier.** *Large Language Monkeys* raised the SWE-bench Lite solve rate for DeepSeek-Coder-V2-Instruct from 15.9% with one sample to 56% with 250 samples, above the 43% single-attempt state of the art. A gate turns a per-attempt success probability p into 1−(1−p)ᵏ over k tries: a weak model at p=0.4 reaches about 78% in three gated retries. The verifier's own error rate caps this (§11.2), which is why retries are bounded.

3. **A spec freezes the expensive thinking.** In AgentCARD, a Claude-Opus-4.6 planner with a Qwen3.5-27B executor scored 80.6% on IMO-AnswerBench against 80.2% for Opus self-play, at roughly 5× lower cost; across its hybrid deployments the paper matches the strongest homogeneous team at up to 12× lower per-task cost. COPE, with a 2.4B-parameter executor, scored 75.8% on MATH-500 against GPT-4o's 75.2% at about 45% lower cost, and 66.4% on MBPP against 64.0% at about 74% lower cost, though its planner emits a short guideline rather than a persistent spec. Weak models are fine at following a precise spec; they are bad at producing one.

4. **The scaffold mostly decides the bill, and sometimes the score.** Specific pairings can swing hard: changing only the edit-tool format lifted Grok Code Fast 1 from 6.7% to 68.3% (Bölük), and Claude Opus 4.5 scored 45.9% on SWE-bench Pro in a standardized scaffold versus 55.4% in Claude Code (Zhang et al.). But a controlled harness study (*What Does a Harness Buy?*) found no harness winning consistently, and harness swaps flipping about as many outcomes as an unchanged rerun. What it found consistently was cost: up to 3× per task across harnesses, driven by the fixed preamble on every step (about 16.6k tokens in Claude Code, 7.0k in OpenCode, 0.8k in mini-SWE-agent). This design rests on the spec and the verifier, not on scaffold tuning.

5. **Gates convert model noise into a repeatable band.** The process rejects bad outputs, so what passes falls inside the criteria the contract and the gate define. That is statistical process control applied to generation.

The framework costs more tokens: more steps, more retries, a fixed preamble on every call. Illustratively, 5× the tokens at one-fifteenth the per-token price is about a third of a bare frontier run; real ratios vary.

### 11.2 The gate sets the ceiling

Stroebl, Kapoor and Narayanan show that when a verifier has a non-zero false-positive rate, resampling cannot reduce that rate, and it bounds achievable accuracy regardless of compute. Weaker models also produce false positives at higher rates on weakly covered tests, so inference scaling cannot make a weaker model match a stronger one, and the optimal number of samples is often below 10.

- A weak model is better at sneaking past a weak gate. When a weak-model pipeline ships a defect, the root cause is almost always a contract or gate that was too loose — the RCA belongs at L3–L5 or in the gate (§8.3).
- Repeated failure is evidence about the intent or the verifier, not a prompt to sample harder.
- No verifier strength fixes an intent error, because a spec-derived verifier shares it (§1.1). The ceiling on intent fidelity is set by active ratification, the intent approver and the holdout suite.

### 11.3 Where the argument breaks

- **Same-model reviewers share blind spots.** A fresh memory removes transcript carryover but not the model's weaknesses. Use a different model family for the fresh reader, the intent approver, the critic and the audit goldfish, and treat same-model review as correlated evidence (§1.2).
- **The executor matters when the work is tool-heavy.** AgentCARD finds the best role assignment is domain-dependent, and executor identity matters more on tool-heavy tasks. Cheap implementers work when increments are small and test-gated.
- **Harness wins do not transfer automatically.** A harness claim needs a same-model, same-task measurement next to an unchanged rerun.
- **EGM's review swarm is unmeasured; its one pilot points at intent judgment.** The one published pilot is small: one feature, 16 hidden tests, two or three runs per arm. Plain Codex scored 2–4 of 16. Adding a Claude approver lifted runs to as many as 16 of 16 whether it reviewed an EGM spec or a plain plan; the difference between those arms (mean 12.3 vs 11.7) is, in the author's words, not a result, and the EGM arm cost roughly five times as much. The decisive defect was an intent error — a name the task required — which the approver raised in most runs and EGM's reviewers did not. The pilot is too small to demote anything by itself. The demotion follows from §2's logic: goldfish test understandability, and only a reader holding the intent tests correctness. That is why this thesis keeps the goldfish as a readiness check and makes the intent approver mandatory.

### 11.4 Allocating models

Spend capability where judgment enters the artifacts and where intent is checked, not where work is generated against them.

| Role | Model | Why |
|---|---|---|
| Elephant: brief, spec, ADR authoring | Strong | Judgment is frozen into the source; an error here propagates everywhere |
| Fresh reader (reconstruction) | Weak or mid; different family from the elephant | Its job is to restate the brief without the elephant's assumptions |
| Intent approver | Strong, different family, or the human | The mandatory pre-code check on intent errors (§1.1) |
| Holdout author | Strong, fresh, never sees the spec | Its independence is the point; a weak author writes a weak ceiling |
| RCA auditor | Strong, fresh | Choosing the right level to fix is the highest-leverage decision (§8.3) |
| Readiness goldfish | Weak is fine | Short, bounded, checked against the spec |
| Implementer | Weak, at most 2 retries | Generate → verify → retry is a search the gate can run |
| Critic, audit goldfish | Different family | Reduces correlated blind spots |
| Routine gate checks, classification | Deterministic code | The spine owns anything checkable |

**Escalation rule:** after two gate failures, run the RCA (§8). Escalate the implementer to a stronger model only when the RCA finds the constraint correct and the gate demonstrably strong — then the failure is a capability finding, not a spec defect.

### 11.5 Test it on your own work

This is the protocol the status line refers to. Run it on one real repository before adding anything else to the method:

- **First-try PASS rate per gate.** Retries clustering at the two-failure bound means the gate or the spec is too vague.
- **Cost per accepted change**, including retries, review roles and the fixed preamble, for weak-plus-spine against frontier-plus-spine on the same repo.
- **Visible vs holdout pass-rate gap, by triage cause.** Gaming, intent mismatch and holdout defects mean different fixes.
- **False positives per accepted change.** Sample accepted changes and check them against the brief; this is the ceiling in §11.2.
- **Reconstruction corrections per brief.** How often active ratification catches something; if it is never more than zero, either the briefs are excellent or the human is rubber-stamping the reconstruction too.

If weak plus gates matches frontier on accepted-change quality at roughly a third of the cost, that is evidence for the thesis rather than an anecdote. If not, the next RCA belongs at the gate or the contract, not the model choice.

---

## 12. Evidence-based verdicts

A PASS that amounts to an LLM saying "looks good" proves nothing. Every verdict must cite evidence the spine can re-check: test names and results, commands with exit codes, `file:line` references, and the requirement IDs covered. An **evidence checker** validates the citations. A verdict with no evidence that can be checked counts as FAIL.

The model can still be wrong, but it can't be wrong *quietly*.

---

## 13. A check at every boundary

Each layer is another translation step, and every translation loses some intent. Put an independent check at every boundary:

| Boundary | Check |
|---|---|
| Human → brief | Grilling completion, then active ratification: the human corrects a fresh reader's reconstruction |
| Brief → spec | Intent approver and brief-derived holdout suite |
| Spec → implementer | Readiness goldfish: can an agent act on it without guessing? |
| Constraint → constraint (L6→L3) | Spec linter: does the spec contradict an ADR or contract? |
| Agents → Process | Evidence-based verdicts: are the claims checkable? |
| Process → Code | Traceability: does every requirement map to code and a test? |
| Code → regenerated code | Regeneration invariant: same gates, oracles, holdouts and behavior (§8.5) |

Without those checks, adding layers adds distance from the product without adding control.

---

## 14. Earned autonomy

### 14.1 Autonomy is granted per task type

A task type moves one stage to the right in §4 only when its numbers support it, and moves back when they slip:

| Promote a task type when… | Demote when… |
|---|---|
| First-pass PASS rate stays above its target | A defect it shipped reaches production |
| Escalation rate is low and stable | Escalations climb |
| Fixes for it are almost never at the code level | Code-level hotfixes appear |
| Gates cover its known failure classes | A new failure class shows up |
| Holdout gap stays small | Holdout gap widens |

This is how self-driving levels work in practice: a much safer path to Autonomous Production than flipping a switch for the whole system.

### 14.2 What "Autonomous Operations" actually is

Work that **starts itself**: scheduled drift reports, dependency upgrades, regeneration when a policy changes, self-triggered fixes for known failure classes, RCA climbs started by gate failures, and scheduled gate reviews (§9.1). Early versions already exist in NLC's impact graph with regeneration queue and EGM's weekly drift report.

In this stage the human's NL layer becomes mostly **policy** (L6–L5) and **briefs**: what the system may do on its own, what it must escalate, which invariants never change, and what each new piece of work is for.

---

## 15. Roles

| Role | Does | Never does |
|---|---|---|
| **Human** | Corrects the reconstruction and ratifies briefs, resolves tradeoffs and intent mismatches, owns L6–L3, turns diagnoses into regression oracles, approves RCA fixes at L5–L6, signs off releases | Writes or hand-edits generated code (outside a flagged emergency hotfix) |
| **Elephant** | Interviews, drafts the brief and spec, writes increment plans, sorts findings | Writes code; reviews its own work; runs RCA on its own defects; decides tradeoffs |
| **Fresh reader** | Reconstructs the brief's intent in a few bullets for active ratification | Sees the interview; shares a model family with the elephant |
| **Intent approver** | Checks the spec against the brief and ADRs | Shares a model family with the elephant (if a model) |
| **Holdout author** | Writes hidden tests from the brief, public interfaces and L4–L6 | Sees the spec; shares tests with the implementer |
| **Implementer** | Builds one increment from its plan, spec section and files | Sees the design conversation; edits tests, gates or oracles; works past two FAILs |
| **Goldfish** | Readiness, critique, increment audits | Sees the conversation; gets context beyond the artifact it's checking |
| **RCA auditor** | Climbs the constraint stack from a defect, triages holdout failures, proposes the level and fix | Sees the conversation that produced the work; applies L5–L6 or brief fixes without the human |
| **Spine** | Routing, linting, types, tests, oracles, holdouts, traceability, evidence checks, impact analysis | Gets overridden by an LLM verdict |

**Decision budget:** start by assuming about 3–5 human decisions per feature, and calibrate from your own data; the number is a starting guess. Count ratifications and tradeoff decisions, not grilling questions. Consistently more means the constraints are too thin, so improve the brief template, spec template or contracts, not the code.

---

## 16. Failure modes and how to guard against them

| Failure | Description | Guard |
|---|---|---|
| **Common-mode spec error** | A wrong spec produces wrong code and wrong tests that agree; every gate is green | Separate brief; intent approver; holdout suite from the brief (§1.1, §10.2) |
| **Rubber-stamp ratification** | The human approves a brief the elephant misread, and the error reaches spec and holdouts alike | Active ratification: correct a fresh reader's reconstruction (§7 Stage 1) |
| **Unappealable holdout** | A holdout test that misread the brief or missed an ADR blocks correct work | Three-way triage; re-derivation after Stage 3 ADRs (§7 Stage 3, 5) |
| **Context leakage** | The elephant slips context into a fresh session's prompt | Fresh-session prompts built from a template: persona + named artifacts + paths only. A forked agent is never a fresh role |
| **Correlated reviewers** | All reviewers share one model's blind spots | Vary model families; rely on the spine for anything checkable (§1.2) |
| **Gaming the gate** | The agent edits tests or output to pass | Gates and oracles protected from the implementer |
| **Self-RCA** | The session that made a defect diagnoses it | RCA run by a fresh auditor (§8.2) |
| **Fixing down** | Defects patched in code; the constraint never learns | RCA required after two FAILs; human diagnosis enters as an oracle (§8.6) |
| **Fixing too high** | A narrow gap "fixed" in the charter, causing wide churn | Fix at the highest level whose constraint was missing or wrong, not higher (§8.3) |
| **Regeneration regression** | Regenerating after a fix breaks correct code | Regeneration invariant (§8.5) |
| **Hotfix rot** | An emergency fix is never moved up and gets erased | Hotfix flagged as debt with an oracle; constraint fix before the next regeneration |
| **Verifier overfitting** | The agent passes the checks without meeting the intent | Mutation testing; brief-derived holdouts; protected tests (§10) |
| **Gate rot** | Accumulated gates block valid work | Provenance, fixtures, false-block counters, scheduled retirement (§9.1) |
| **Process overhead** | The full process applied to a one-line fix | Deterministic routing (Stage 0) |
| **Spec rot** | Constraints and code drift apart | Scheduled drift reports; constraints live in the repo |
| **Elephant decay** | A long chat gets cluttered; a new session starts from nothing | Elephant memory lives in files (constraint stack, ADRs, status log) |
| **Open-loop autonomy** | Work delegated down with no upward arrows | Every stage has refusal, escalation and drift paths (§6) |
| **Findings treated as a veto** | Reviewer reports block progress blindly | Findings are evidence; the human decides tradeoffs |

---

## 17. Why now

- **Code volume has outrun human review.** Agents produce more code than humans can read, so trust has to come from checks rather than reading.
- **Fresh subagent contexts are standard.** Claude Code, Codex and similar tools spawn clean contexts on demand, which makes fresh readers, implementers and auditors cheap.
- **Public reference implementations exist.** Google open-sourced the Elephant-Goldfish Model plugin (Oct 2026). NLC shows a working compile-or-refuse pipeline.
- **The industry is learning the compounding lesson.** The best agentic systems are mostly boring deterministic steps with LLMs at the edges.
- **Process engineering already solved this.** Fixing the process that makes the part, rather than the part, is decades old in manufacturing. Software can apply it now because the "part" is generated.

---

## 18. Adoption path

1. **Week 1: Spine baseline.** Lint, types and tests run with one command and give one PASS/FAIL.
2. **Week 2: Constraint stack.** Write down the charter, start an ADR log, and define the brief and spec templates.
3. **Week 3: Active ratification and the intent approver.** Fresh-reader reconstruction at Decision 1; intent approver on every Large spec; spec linter.
4. **Week 4: Split the implementer from the elephant.** Increment audits with evidence-based verdicts; readiness goldfish.
5. **Week 5: Holdout suites from the brief,** with three-way triage. Start measuring the gap by cause.
6. **Week 6: RCA climb with a fresh auditor, and diagnosis as oracle.** Stop hand-patching generated code; every human diagnosis becomes a regression test first.
7. **Before the first broad regeneration: the regeneration invariant.** Pin the compiler, define behavioral equivalence, set the smallest-scope default.
8. **Then: run §11.5 on one repository.** It measures what each mechanism costs and catches; it runs alongside other work and does not gate it.
9. **Ongoing: the ratchet.** Promote codifiable findings seen twice; review and retire gates on a schedule.
10. **Then: routing and earned autonomy,** once the data shows which task types are reliable.

---

## 19. Metrics

### 19.1 Headline metrics

| Metric | What it tells you |
|---|---|
| **Share of fixes at the code level** | Whether fixing up is actually happening (§8). Should trend toward zero, apart from flagged emergency hotfixes |
| **Recurrence rate** | How often a defect class comes back after an RCA fix. High means fixing too low, or the ratchet isn't promoting |
| **Cost per accepted change** | All spend per shipped change, including retries and review roles; weak-plus-spine against frontier-plus-spine (§11.5) |

### 19.2 Diagnostic metrics

| Metric | What it tells you |
|---|---|
| Fix-level distribution | Where RCA fixes land (L1 → L6). Healthy systems move fixes up over time |
| Regeneration blast radius per fix | How much is regenerated per constraint change. Very high means fixing too high |
| Regeneration regression rate | How often regenerated code fails a check its predecessor passed (§8.5) |
| Human decisions per feature | Constraint quality against your calibrated budget (§15) |
| Reconstruction corrections per brief | Whether active ratification catches misreadings, or is being rubber-stamped |
| Intent-mismatch rate | How often the approver or triaged holdouts find the spec doesn't match the brief |
| Holdout gap by triage cause | Gaming, intent mismatch or holdout defect; each needs a different fix |
| Holdout-defect rate | How often the holdout author misreads the brief; high means the brief is ambiguous |
| Mutation score | Whether the verifier actually catches bugs |
| First-try PASS rate per gate | Whether spec and gate are tight enough to make retries rare |
| Gate false-positive rate | Accepted changes that miss intent; bounds quality regardless of sampling (§11.2) |
| Gate false-block rate | Valid work blocked by a gate; drives retirement (§9.1) |
| Gate conversion rate | Whether codifiable findings become gates; expect a plateau |
| Regression oracles per month | How fast human diagnosis is turning into coverage, especially in existing codebases |
| Escalation rate | How often agents get stuck |
| Autonomy level by task type | How much of the work has earned each stage |

---

## 20. Open questions

- **The stochastic compiler:** is behavioral equivalence at the gates a strong enough definition of "the same program" to support never hand-editing code? How much regeneration regression is acceptable while coverage is thin?
- **Active ratification:** does correcting a reconstruction actually beat approving a document, and how short can the reconstruction be before it drops what matters?
- **Holdout independence:** how independent is a holdout author that shares a model family with the elephant? Does it need a different family, or a human?
- **Reviewer diversity:** how much independence do you gain from mixing model families versus personas on one model?
- **Spec granularity:** what's the smallest spec that passes the readiness check for a given change size?
- **Gate cost:** when does a promoted gate cost more to maintain than the reviews it replaces, and what retirement thresholds work in practice?
- **RCA automation:** can a fresh auditor reliably choose the fix level and triage holdout failures on its own?
- **Brownfield:** is diagnosis-as-oracle (§8.6) fast enough to build coverage in a large existing codebase, or does it need a dedicated characterization pass first?
- **Promotion thresholds:** what numbers should move a task type to the next stage, and how fast should demotion happen?
- **Weak-model floor:** how weak can the implementer be before gate false positives dominate accepted-change quality?
- **Harness attribution:** how much of a measured gain is scaffold, and how much is run-to-run variance?
- **Grilling depth:** how do you know the design-tree frontier is actually empty rather than merely quiet?

---

## 21. Summary

> **LLMs generate. Code decides. Humans choose and constrain.**
>
> The hard failure is the intent error: a wrong spec produces wrong code and wrong tests that agree, and every gate goes green. So write intent down twice — a brief in the human's terms and a spec the system can compile — and check the spec only with things that never passed through it: a human correcting a fresh reader's reconstruction of the brief, an intent approver from another model family, and holdout tests written from the brief. Compile one piece at a time, in fresh contexts, behind deterministic gates, and make every verdict carry evidence a machine can check. When something breaks, a fresh auditor climbs the stack and fixes the constraint that allowed it; a human's diagnosis enters as a regression test, never as a patch; and regeneration is accepted only when nothing that passed before now fails. Turn every recurring codifiable judgment into a rule, and retire rules that stop earning their place. Grant autonomy one task type at a time, as the numbers earn it.
>
> Capability is a property of the model, the spec and the verifier together. Spend the strong model where judgment enters the artifacts and where intent is checked, run cheap models behind gates, and remember two ceilings: the gate's false-positive rate bounds what sampling can reach, and no gate compiled from the spec can catch the spec being wrong.

---

## Appendix A. Proposed extension: the metaprompt audit

*Moved out of the main method in v7. It adds a role, a model-family rule and an adoption step on evidence from adjacent settings only. Its fresh-reader reconstruction is kept in the main method as active ratification (§7 Stage 1); the rest waits for data.*

A metaprompt step rewrites the draft brief into the shape a model consumes — role, task, inputs, constraints, output contract, acceptance, stop conditions and prohibitions — in a fresh session from a different model family than the elephant, which never saw the interview. It is an **audit of the brief's translatability**, not a second authority:

1. Emit the machine-facing prompt beside the brief.
2. Attach an **assumption ledger**: every interpretation the rewriter had to choose, and what it chose.
3. **Diff** brief against rewrite for additions, drops and weakenings.
4. Material assumptions and weakenings return to the brief as corrections, or to the interview frontier where the brief was silent. The prompt is never quoted as authority.

The failure it guards against is **metaprompt drift**: a rewrite that adds a constraint the human never chose, drops a prohibition, or promotes a preference to a requirement.

**Evidence, bounded.** Sarkar et al. found that rewriting ineffective chat prompts improves responses while preserving intent, and that the rewriter routinely makes plausible assumptions about intent — exactly what the ledger exposes. PRoMPTd improved zero-shot results across 13 datasets and 10 task types by rewriting each instance's prompt, and found GPT-3.5 rewriting for GPT-4 matched and occasionally exceeded GPT-4 rewriting its own prompts. Neither studies a multi-page brief.

**What would promote it into the method:** briefs that pass active ratification but still produce intent mismatches downstream, where the ledger, run retroactively, would have flagged the gap. Track assumptions per rewrite and ledger-clear briefs if you trial it.

---

## References

- Rensin, D. *Elephants, Goldfish and the New Golden Age of Software Engineering.* Google, 2026. https://research.google/pubs/elephants-goldfish-and-the-new-golden-age-of-software-engineering/
- Suchy, B., Quinn, J., Ewing, E., Newth, O., Rensin, D. *Introducing the Elephant-Goldfish Model plugin: scaling design-driven AI software development.* Google Open Source Blog, 22 Oct 2026. https://opensource.googleblog.com/2026/10/introducing-elephant-goldfish-model-plugin.html
- Google. *elephant-goldfish-model* (Apache 2.0). https://github.com/google/elephant-goldfish-model
- Digital Applied. *Google's Elephant-Goldfish Method for AI Design Reviews* (Oct 2026). https://www.digitalapplied.com/blog/google-elephant-goldfish-agent-design-review
- Programming the Loop. *Spec first with the Elephant-Goldfish Model, and an AI approver (pilot EGM).* Oct 2026. https://programmingtheloop.com/experiments/egm-pilot
- Bousnguar, B. *Design with an elephant, review with a goldfish.* Nov 2026. https://heybrahim.com/notes/elephant-goldfish-spec-review.html *(not yet verified)*
- Zygotic-AI. *Natural Language Coding (NLC).* https://github.com/Zygotic-AI/Natural-Language-Coding
- *The Path to Autonomous Production Systems* (diagram; source unattributed).
- Hong, K., Troynikov, A., Huber, J. *Context Rot: How Increasing Input Tokens Impacts LLM Performance.* Chroma, July 2025. https://www.trychroma.com/research/context-rot
- Brown, B., Juravsky, J., Ehrlich, R., et al. *Large Language Monkeys: Scaling Inference Compute with Repeated Sampling.* arXiv:2407.21787, 2024. https://arxiv.org/abs/2407.21787
- Stroebl, B., Kapoor, S., Narayanan, A. *The Limits of Inference Scaling Through Resampling.* arXiv:2411.17501 (v3, Mar 2026). https://arxiv.org/abs/2411.17501
- Jiang, Y., Cheng, L., Huang, Y., et al. *Specialize Roles, Mix Deployments: Pushing the Cost-Accuracy Frontier of LLM Agent Teams* (AgentCARD). arXiv:2606.20629, 2026. https://arxiv.org/abs/2606.20629
- Lee, B., Lee, J., Kim, D., Kim, J., Park, K., Lee, D., Shin, J. *Efficient LLM Collaboration via Planning* (COPE). arXiv:2506.11578. https://arxiv.org/abs/2506.11578
- Bölük, C. *We improved 15 LLMs at coding in one afternoon. Only the harness changed.* 12 Feb 2026. https://stencil.so/blog/the-harness-problem
- Zhang, Y., Wang, J., Ge, Y., Xu, H., Hamm, J., Reddy, C. *Stop Comparing LLM Agents Without Disclosing the Harness.* arXiv:2605.23950, 2026. https://arxiv.org/abs/2605.23950
- Chieng, S., Ryan, W., Cherfa, S. *A Smarter Model Won't Save Your Bad Harness.* Cerebras, Oct 2026. https://www.cerebras.ai/blog/a-smarter-model-won-t-save-your-bad-harness *(not yet verified)*
- Liu, Y., Han, Z. *What Does a Harness Buy? Tokens, Mostly.* arXiv:2610.04433, 2026. https://arxiv.org/abs/2610.04433
- Pocock, M. *skills: grilling / grill-me* (MIT). https://github.com/mattpocock/skills *(not yet verified)*
- Sarkar, R., et al. *Conversational User-AI Intervention: A Study on Prompt Rewriting for Improved LLM Response Generation.* arXiv:2503.16789, 2025. https://arxiv.org/abs/2503.16789 *(Appendix A)*
- Srivastava, S., Huang, C., Fan, W., Yao, Z. *Instances Need More Care: Rewriting Prompts for Instances with LLMs in the Loop Yields Better Zero-Shot Performance* (PRoMPTd). Findings of ACL 2024; arXiv:2310.02107. https://arxiv.org/abs/2310.02107 *(Appendix A)*

---

## Changelog

- **v7.2 (Nov 28, 2026):** Evidence freeze withdrawn. It was meant to keep this document from growing, and was wrongly applied to the tool, where it blocked work on NLC. §11.5 stays as a measurement practice, not a gate. Status line and §18 step 8 updated. No mechanism change.

- **v7.1 (Nov 28, 2026):** One compatibility clause in §7 Stage 1: inside an NLC repo, NLC intake and `/interview` are the interview; grilling is for non-NLC work or an open frontier, and its output feeds the NLC brief. No mechanism change.

- **v7 (Nov 28, 2026):** Response to an external review that graded v6.1 BLOCKED (evidence and mechanism-economy criteria failed). Net shorter than v6.1.
  - **Leads with the intent error.** §1 now opens with the common-mode failure, with the formal-methods parallel (a checker proves the statement as written); the compounding table is reduced to one sentence.
  - **Reframed as NLC plus independent intent checks.** The intent approver is mandatory; EGM's goldfish becomes a readiness check plus an optional critic. The demotion is argued from §2's logic, not from the pilot, which is too small to carry it.
  - **Active ratification (§7 Stage 1).** The human corrects a fresh reader's reconstruction of the brief instead of approving the brief, closing the common-mode gap one level above the spec.
  - **Holdout triage (§7 Stage 3, 5).** The holdout author gets L4–L6; Stage 3 ADRs trigger re-derivation; failures are triaged as intent mismatch, gate gaming or holdout defect.
  - **Diagnosis as oracle (§8.6).** A human's code-level diagnosis becomes a regression test before the constraint fix; also the brownfield bootstrap.
  - **Claim 4 narrowed** to codifiable findings; gate-conversion plateau expected.
  - **No-hand-edit rule re-grounded** on §8.1; the uncited "AI code is as good as human code" premise removed from §17.
  - **Metaprompt audit moved to Appendix A** as a proposed extension, with a promotion criterion.
  - **Evidence freeze.** Status line and ADR: no new mechanisms until §11.5 runs on one repository.
  - **References verified and corrected:** Stroebl title confirmed against arXiv and unverified "ICLR 2026" venue removed; Bölük URL updated; Google blog given full title and authors; COPE's MBPP cost reduction (~74%) and small executor added; Zhang's unverified venue removed; remaining unverified references marked.
- **v6.1 (Nov 28, 2026):** Ratify once, after the metaprompt audit; rewriter on a different model family; routing, upward-arrow, allocation and adoption gaps closed; summary corrected from "three times" to "twice."
- **v6 (Nov 28, 2026):** Head → brief → prompt chain: grilling interview as a design tree; metaprompt audit with assumption ledger.
- **v5 (Nov 28, 2026):** Two kinds of error; reviewers as filters; separate brief, intent approver and holdout author; implementer and RCA auditor split from the elephant; regeneration invariant; gate retirement; economics in its own section; AgentCARD and EGM-pilot corrections.
- **v4 (Nov 28, 2026):** Why weak models plus scaffolding work: Claim 5, five mechanisms, the verifier ceiling, model allocation, evaluation protocol.
- **v3 (Nov 16, 2026):** Verifier-first: verifier compiled from intent, mutation and property tests, holdout suites, bounded generate loop.
- **v2 (Nov 15, 2026):** Layered frame, constraint stack, upward arrows, fix up not down, checks at every boundary, earned autonomy.
- **v1 (Nov 15, 2026):** Original thesis: compounding errors, Elephant-Goldfish context separation, intent as source, deterministic spine, ratchet, evidence-based verdicts.

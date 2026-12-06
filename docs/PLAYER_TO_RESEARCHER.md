# From play to mathematical research

Status: proposed design, not implemented. 2026-12-06.

## One calculus, multiple modes

The object being manipulated is a typed graph of components, ports, resources, rules and events. Competitive play constrains cost, available actions, deadlines and private information. Construction mode removes gameplay economic constraints, but retains type checking, explicit execution clocks, resource budgets for the host and reproducible transitions. Research mode exposes the same graph and rule semantics to analysis, countermodel generation, conjecture synthesis and checked proof. Mode-specific effects must be explicit; no claim of equivalence across modes is automatic.

The intended progression is not simply difficulty levels:

| Role | Contribution |
|---|---|
| Player | Designs and stress-tests constructions in ordinary play |
| Builder | Replays and edits graphs, tests alternative components and rules |
| Investigator | Formulates scoped claims, runs controlled comparisons and publishes counterexamples |
| Solver | Provides machine-checkable proofs or independently verified exhaustive certificates |
| Language designer | Proposes abstractions and translations that extend the shared card vocabulary |

Players may move freely between roles. Playing must be worthwhile in its own right. Mathematical insight is rewarded independently of competitive rank, popularity or volume of submissions.

## What makes the data valuable

Record ruleset and interpreter versions; canonical graph and interface; initial state and deterministic random stream; legal actions, committed choices, causal dependencies, outcomes and observable resource changes; explicit failed actions and counterexamples; and optional player annotations and conjectures. Distinguish observations, hypotheses, finite exhaustive certificates, checked universal proofs and rejected claims. A trace is evidence of one execution, not a proof of all executions. Private information must not leak during matches.

Research submissions are opt-in. Separate identity/attribution from pseudonymous trace IDs; publish only approved mathematical artifacts. No personal chat, raw private telemetry or real-world violence profiles. Offer attribution, withdrawal of unpublished records, export, and deletion of identity links where feasible; explain that already published mathematical artifacts may persist. Do not collect unnecessary data.

## Candidate mathematical value

- Graph equivalence and compression: distinguish syntactic graph isomorphism from observational equivalence.
- Critical pairs: derive minimal conflicting rule applications from unexpected play.
- Algebraic laws: conjecture associativity, commutation, identities and distributivity over typed operations.
- Scheduling: derive partial orders and prove sufficient conditions for independent operations.
- Complexity: compare construction cost vectors, latency, energy and robustness under fixed conditions.
- Curriculum: propose puzzles from unresolved distinctions and minimal witnesses, including negative results.

## Research pipeline

1. A player elects to submit a versioned construction and trace.
2. Replay validates provenance and determinism against a pinned interpreter.
3. Canonicalization removes representation duplicates without discarding meaningful labels, resource effects or time.
4. A research queue groups candidates by interface and semantics; uncertainty guides challenge generation.
5. Investigators produce alternative constructions, tests, counterexamples and candidate equations.
6. Independent checkers replay proofs or exhaustive finite-domain certificates. Unresolved claims stay unresolved.
7. Accepted abstraction becomes a versioned Blueprint Capsule with scope, interface, source graph, dependencies, proof and attribution.
8. New puzzles and synthesis benchmarks evaluate whether the library actually improves discovery.

## Formal core

Let G be a well-typed construction and I a declared interpretation. An observational equivalence G ~_I H depends on the selected inputs, outputs, effects, traces and resource policy; plain output equality is not necessarily contextual equivalence. For abstraction into arbitrary contexts require a congruence or explicit side conditions. Treat mode translation as a separate proof obligation: preserve the observations specified by a translation contract rather than assuming entire games are equivalent.

Define a research task as (signature, assumptions, candidate, domain, budget, checker). Its result is proved, refuted, exhaustively verified within a specified finite domain, observed, or unknown. Keep counterexamples even when a later revised conjecture survives.

## Starter research challenges

- Smallest factory graph with the same output and resource envelope.
- Two local rule executions that commute; find a minimal witness when they do not.
- A graph whose behaviour changes under a local clock transformation.
- An adapter that preserves composition and an example that does not.
- Find the smallest countermodel to a candidate identity from the finite algebra atlas.

## Measures and controls

Pre-register benchmark suites and holdouts; compare human-guided, unguided enumerative, random and hybrid searches with matched resources. Report unique valid claims, countermodels, coverage, verification cost, novelty against the current library, reusable abstractions and subsequent search savings. Deduplicate equivalent claims, avoid rewarding artificial easy conjectures, and report inconclusive and failed experiments. Keep game wins separate from scientific value.

No claims about actual human learning, discovery speed or research novelty until measured. The alternative game model mentioned on 2026-12-06 was not present as a new attachment; the mode design is based on the existing robot-card and construction-mode material plus the explicit goal of useful player-generated mathematical data.

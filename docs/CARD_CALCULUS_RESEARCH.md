# Card calculus: adversarial interactions and high-leverage extensions

Status: condensed synthesis of the completed 2026-12-03 Deep Research report and the earlier card design, not an implemented ruleset. Original source: Pasted text.txt in the project conversation (robot/probe game, 20-card starter pool, construction mode). This file preserves the technical conclusions rather than the complete chat transcript. The report could not independently access the private GitHub repository; source code is imported separately.

## Model

S = (G, authority, resources, rules, events, evidence), where G is a typed attributed port graph. A rewrite specifies a matched pattern, preserved interface, replacement, guard, resource use, scope and emitted events. Use explicit state arguments. Separate ownership, control and permission. Use a snapshot for observation/commit, then resolve causally ordered events with explicit arbitration. Construction mode may branch on alternative legal resolutions; competitive rules need a published resolution policy. Neither a cut nor iteration order should silently decide a semantic conflict.

## Adversarial cases

| Combination | Minimal failure or ambiguity | Required semantics |
|---|---|---|
| Overclock Protocol + Reverse Polarity + Unstable Fusion Core | Timer 3 -> 5 skips threshold 4 | Direction, step, trigger crossing, one-shot event identity and explicit burnout policy |
| Seed Probe + Hive Nexus + Crawler Fabricator | Virtual clump weight counted as physical lifetime, or the same stock spent twice | Distinct physical count, weighted clump and lifetime; atomic linear reservations |
| Open-Source Protocol + Arc-Welder Claw + Mech-Jacker | Attachment or control changes implicitly transfer ownership or capabilities | Explicit authority/ownership/control, typed permission scopes |
| Auto-Turret Beacon + simultaneous movement | Target is ambiguous across snapshots and tied distances | Observation snapshot, explicit tie rule, tracked versus fixed target distinction |
| Detach + repair | Both modify the same damaged component | Critical-pair witness, explicit conflict policy or demonstrated joinability |
| Nested overlapping parts | Direct-child aggregation misses deeper effects; arbitrary outermost cut | Graph traversal with cycle policy, geometry and typed ports |
| Self-modifying global rules | A rule changes its own evaluator mid-execution | Versioned contexts, quoted syntax, bounded evaluation, explicit meta-levels |
| Conflicting experimental claims | Classical explosion would make the knowledge base unusable | Keep positive and negative evidence separately; operational conflicts require resolution |

The proposed n + floor(n^2/2) clump yield is quadratic, not exponential. Distinguish resource generation per tick from stored lifetime and from replication growth. Study graph-dependent productivity rather than assuming size alone measures synergy.

## Seven high-leverage proposed cards

| Card | Capability | Example adversarial test |
|---|---|---|
| Context Frame | Scope a graph and rule exports | Local polarity reversal must not leak outside its scope |
| Typed Adapter | Explicit translation between interfaces | Reject an unregistered conversion from energy to ownership |
| Quotation Cell | Make a rule or machine inert data | Quoted probe cannot replicate |
| Evaluator Gate | Execute typed quoted code with explicit capabilities and budget | Reject privilege escalation and evaluator mutation |
| Resource Escrow | Atomic reservations and commit/release | Two concurrent builds cannot spend one resource twice |
| Barrier Node | Join declared causal prerequisites | Duplicate messages do not trigger twice; late inputs are handled explicitly |
| Blueprint Capsule | Fold/unfold certified reusable composites | Reject a universal claim backed only by sampled examples |

Transactions need a defined atomic commit and rollback policy; escrow alone is not a general transaction system. Delay/feedback and explicit persistent state may be needed depending on the base language. These seven cards are a candidate basis, not a proven minimal or functionally complete one. Costs and timing remain provisional.

## Research programme

Find typed minimal critical-pair witnesses, test independence and joinability within a declared graph class, classify unknown cases rather than assuming confluence. Compare bounded model checking with unrestricted execution; termination and equivalence are not decidable in general. Build a small trusted certificate checker before accepting external code. Separate syntax, semantics, interpreter and meta-level. For cross-mode compilers prove the declared observable preservation contract. Optimize a candidate basis against a frozen family of tasks, construction complexity, conflicts and proof cost; report holdout coverage and sensitivity to weights.

## Literature retained from the research report

- Churchill, Biderman and Herrick, [Magic: The Gathering is Turing Complete](https://arxiv.org/abs/1904.09828).
- Ehrig et al., [Fundamentals of Algebraic Graph Transformation](https://link.springer.com/book/10.1007/3-540-31188-2).
- Behr and Sobocinski, [Rule Algebras for Adhesive Categories](https://lmcs.episciences.org/6615).
- [Confluence up to Garbage in Graph Transformation](https://arxiv.org/abs/2101.01842).
- Lamport, [Time, Clocks, and the Ordering of Events in a Distributed System](https://lamport.org/pubs/time-clocks.pdf).
- Girard, [Linear Logic](https://doi.org/10.1016/0304-3975%2887%2990045-4).
- Wadler, [Propositions as Sessions](https://homepages.inf.ed.ac.uk/wadler/papers/propositions-as-sessions/).
- Dunfield and Krishnaswami, [Complete and Easy Bidirectional Typechecking](https://research.cs.queensu.ca/home/jana/papers/bidir/).
- Necula, [Proof-Carrying Code](https://people.eecs.berkeley.edu/~necula/papers.html).
- Claessen et al., [QuickSpec](https://smallbone.se/papers/quickspec.pdf).
- Johansson et al., [IsaCoSy](https://www.research.ed.ac.uk/en/publications/isacosy-synthesis-of-inductive-theorems/).
- Knuth and Bendix, [Simple Word Problems in Universal Algebras](https://www.cs.tufts.edu/~nr/cs257/archive/don-knuth/knuth-bendix.pdf).
- [Magic official rules](https://magic.wizards.com/en/rules), [Yu-Gi-Oh official rulebook](https://www.yugioh-card.com/en/rulebook/).

The sources provide precedents, not a proof of correctness or expressiveness of EulerReborn.

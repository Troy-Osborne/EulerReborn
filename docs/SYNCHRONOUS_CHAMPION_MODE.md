# Synchronous champion mode — design notebook

Status: user-described mechanics with proposed formalization; not a final rulebook or implementation. 2026-12-06.

This mode shares EulerReborn's typed objects, contextual rules, events and evidence with the construction/robot game. The subject is an absurdist satire of factional escalation, opportunism and political power. Use fictional in-world parties, affiliations and characters rather than real-world political identity as a combat classification. Factional caricature is a mutable game state, not a claim about real people.

## User-described mechanics

- Many victory conditions exist, largely dependent on context.
- Every 20 seconds, players must lock in a movement choice for their primary champion or forfeit that movement. Movement styles are enumerable.
- Next turn, non-hero characters move, then attack, then have a comic social choice among bribe, taunt, plead and feign (one chosen prior to a brawl).
- Every main-deck hero receives a retribution turn and may spend up to five stamina points on counterattacks.
- During retribution, a savagery threshold and attacks on opposing-party characters can trigger a power-up transformation. Continued attacks outside the character's base intensify the frenzy. Characters become increasingly exaggerated political caricatures; combat presentation becomes absurd and monstrous, with stylized defeat effects and lingering visual atmosphere.
- At maximum combo the character transforms into a strongman leader and gains access to the Purge, Cryptocurrency and Big Sinner Jimmy Island mini-decks. These are provisional names. Many other mini-decks can represent absurd events and secret minigames.
- Hits during a frenzy refresh stamina; the user intends the combo to persist until targets are exhausted or the combo ends. Exact expiry, repeat-hit rules, eligible targets, counterplay and scheduling are unspecified.
- Monster-of-Godzilla-like representation, political-base resonance, counterattack choice/risk, and whisper/speak/yell are mentioned, but their precise relationship is unfinished.
- Wandering enemies and ordinary folk have personality, mood, intention, debt and other attributes which can trigger apparently random events. The description ends mid-sentence; event resolution remains open.

## Proposed turn semantics

A proposed round cycle (the user says “next turn”; whether non-hero activity occurs in the same 20-second window or the following window is unresolved):

1. Champion movement commitment: collect one choice per player, then reveal and resolve together at deadline.
2. Non-hero movement: snapshot the post-champion board, resolve legal movement.
3. Non-hero attack: collect intents against a defined snapshot, resolve simultaneously or with a published causal policy.
4. Social encounter: commit one of bribe/taunt/plead/feign before any resulting brawl.
5. Hero retribution: allow each eligible main-deck hero a five-stamina expenditure allowance, with reaction windows and declared ordering.
6. Triggered events, transformations and contextual victory checks at explicitly specified boundaries.

Use an authoritative monotonic match clock, recorded deadlines, legal no-op for missed commitments, explicit tie/collision rules and deterministic replay. The clock constrains decisions but does not silently reorder actions within the rules engine.

## Mathematical structure

State S = (graph, positions, characters, affiliations, relations, resources, phase, context, event queue, ruleset, RNG state). Resolve joint action a using T(S,a,omega), where omega is a recorded random draw. Commitment and resolution are distinct operations.

A context is a typed set of facts, local rule versions, active event decks and objectives. Victory predicates may depend on the state or the entire trace. Declare visibility, evaluation phase, precedence and simultaneous achievement policy. Do not require every victory to be combat-based.

Represent movement styles as a finite extensible registry of typed generators of legal paths, not an enum hard-coded into every action. Represent non-hero and hero scheduling as role-specific capabilities rather than assumptions about identity.

A frenzy is a scoped state machine with eligibility, entry threshold, combo and stamina updates, expiry, maximum-combo transformation and cleanup. Distinguish retribution expenditure allowance from current stamina: the two may interact but are not automatically identical. Keep the player's intended escalating combo as a mechanic, not a claim about its balance. A hard computational event budget is necessary even when an in-world combo can last indefinitely across ticks.

## Design risks and research opportunities

- A stamina refresh on every successful hit may create an absorbing positive-feedback regime. Investigate repeatable hits, target depletion, simultaneous counterattacks, invulnerability loops and reactions to transformations. Preserve spectacular momentum while ensuring other players still have meaningful choices.
- Affiliation changes mid-turn can change eligibility. Decide whether party association is assessed at commitment, resolution, or by an explicit historical event snapshot.
- A whisper/speak/yell choice could become an information-scope operator: private/local/public signal with distinct reach, cost and response opportunities. This is a proposal, not specified source behavior.
- Wandering characters can be stateful agents with event guards and stochastic weights, rather than arbitrary random event emitters. Keep player inference imperfect and record hidden state securely for authorized replay.
- Mini-decks can be context-specific typed rule modules with entry/exit conditions and explicit exports. Avoid implicit global rule mutation.
- Victory conditions form a family of predicates with potentially conflicting objectives. Specify ties, priorities, coalition victories, terminal versus nonterminal achievements and evaluation timing.
- Explore competing paths to victory: authority, coalition-building, exposure of hypocrisy, economic success, survival, de-escalation or solving an event-specific puzzle. These are illustrative new proposals, not prescribed user rules.
- Separate competitive score from opt-in research credit. A losing trace may contain an important witness.

## Research tasks generated by play

1. Find a minimal board on which sequential versus synchronous movement changes the outcome.
2. Find the smallest cycle in the retribution/frenzy transition graph; determine whether it is reachable under declared guards.
3. Determine whether two context-specific victory predicates can be jointly satisfied, mutually exclusive or equivalent on a finite domain.
4. Test whether an event deck is a conservative extension of a context outside its declared scope.
5. Compare alternate social-action policies with matched initial states and random streams.
6. Generate a minimal witness of conflicting affiliations or events that require arbitration.

Treat traces as observations, not proofs. Record initial state, versioned rules, commitments, resolutions, seeds/draws, state hashes and terminal conditions. No real-world political profiling, personal conversations or private player data in the public repository.

## Unresolved questions

Exact non-hero cadence, movement catalogue, five-stamina cap versus frenzy refresh, target eligibility, combo thresholds/expiry, monster/resonance mechanics, voice/signal choices, wandering-event resolution, and the contextual victory catalogue. The description is incomplete; do not silently choose defaults as if user-approved.

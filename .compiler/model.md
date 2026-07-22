---
technology: TypeScript
verified: 2026-07          # live-docs pass 2026-07-23 (TS 7.0.2 current; 6.0 = bridge release)
learner: profiles/uzair.md (in ../mental-model-based-learning)
shape: two-worlds-plus-bridge (+ reasoning-system) — nature: semantics-driven
volatility: moderate — type-system semantics near-frozen (structural typing, erasure, narrowing stable ~a decade); toolchain and defaults fast-churning (TS 7 Go port GA 2026-07, Node type-stripping default, 6.0 default flips) → churn lives in the reference
status: gated (2026-07-23 — rendered, trimmed with receipts, judge pass: 5/5; reference rendered per-row dated)
---

# Model: TypeScript

> **Canonical emission set (completeness contract).** Every generated guide must emit ALL of these,
> or name why one is N/A: **center · reality · fundamental limitations · forces/engineering pressures ·
> abstractions (derivation graph) · tradeoffs/economics · invariants (laws) · failure modes · master
> map · decision tree(s) · prediction inventory** (+ running example, misconceptions, jargon,
> heuristics, clinics, chapter skeleton).

> **Learner brief (binding).** Fluent-JS engineer; TS is *encountered*, not owned. Reader-blind at:
> dense type expressions (symbol soup) · types living far from the code (.d.ts, generic indirection)
> · construct choice (what-for-what, why-not, gotchas) · the types-vs-runtime boundary. Destination:
> open any unfamiliar TS repo and traverse it as fluently as JS, plus contribute deliberate changes.
> **Pace contract (learner correction 2026-07-23): quick install, NOT a course** — one compressed
> document readable in a couple of sittings; confusion stops now; mastery arrives through immediate
> field use on their real repos. Primary lens: checker-as-machine IN SERVICE OF reading/traversal.
> Secondary: evaluate-and-decide. Floor: skip annotation basics. Poison: feature-catalog flatness,
> toy examples, course/roadmap framing.

## Center

- Sentence: "This entire technology exists because **JavaScript programs are held together by
  unwritten agreements about the shape of every value — agreements that outgrow human memory —
  so TypeScript writes them down and checks them, without ever touching the program that runs.**"
  [MODEL]{verified — learner-confirmed 2026-07-23}
- Master question: **"Shape? Says who?"**
  [MODEL]{verified — learner-locked 2026-07-23; built from their own JS mutter ("what's actually
  in this variable?" during casting/conversion/string handling), compressed to a two-beat reflex}
  - **Beat 1 — Shape?** What can this value be, right here? (The JS question, asked without
    running. Hover = the answer; type syntax = the notation the answer is written in; narrowing =
    the answer changes per line; generics = the answer contains a variable.)
  - **Beat 2 — Says who?** Is that shape **proven** (the checker derived it from code it saw:
    inference, narrowing) or **promised** (a human asserted it: an annotation, a `.d.ts` three
    packages away, an `as`, an `@types` stranger)? Proofs you can trust; promises you can trace —
    and promises are exactly what can be wrong at runtime.
  - Runs on everything: dense line → beat 1 · far-away type → beat 2 · judging a cast or a lib's
    types → beat 2 · runtime surprise → "a promise was wrong — whose?" · an error → two
    shape-claims disagree.

**Reality (the territory under the map):** at runtime there is only JavaScript. Every TypeScript
type is a *description* of the JS that will run — a map drawn for a journey the map never goes on.
[FACT: erasure model, typescriptlang.org modules docs + nodejs.org/api/typescript.html "replaced
with whitespace", verified 2026-07-23]{verified}

## Fundamental limitations (the substrate's incapacities)

The substrate is **JavaScript as deployed** — the language plus the immovable fact that the world's
runtimes and the world's code speak it. Its *cannots*, each forcing a pressure:

1. **JS cannot state what shape a value must have** — contracts live in heads, docs, tests. → F1
2. **JS cannot reveal a shape mistake without running the exact line that trips on it.** → F1
3. **Real JS relates values dynamically** — by shape (duck typing), by control flow (`typeof`
   branches), by computed keys (`obj[k]`, pick/omit, event-name strings) — so a contract language
   with a fixed vocabulary cannot describe working JS. → F1 (the expressiveness half)
4. **The runtime is untouchable.** Engines run JS; the world's code is JS and must keep running.
   A type layer that changed runtime behavior or demanded rewrites would never be adopted. → F2
5. **What enters the program from outside has no statically knowable shape** — network, disk,
   user, untyped libraries. → F3
6. **JS has no single home.** Browsers vs Node vs bundlers, CJS vs ESM, a decade of strictness
   eras — one checker must serve every house, so the house must declare its rules. → F4

The taproot in one move: *JS can't say shapes, can't check early, is wildly dynamic, can't be
changed, ends at the program's edge, and lives in a thousand houses* → an expressive contract
layer, erased at build, bordered by promises, configured per house.

## Forces / engineering pressures (4)

### F1 — CONTRACT: shapes must be written down, checked before running, and the contract language must say everything real JS does
From limitations 1+2+3 (existence + earliness + expressiveness — learner-approved merge of the
former CONTRACT and DESCRIPTION forces, 2026-07-23). Surprises it explains: most TS code has **no
annotations yet is fully typed** (inference recovers unwritten contracts); errors move from runtime
to hover-time; identity is structural (two never-related classes interchange if same-shaped); a
variable's type **changes line by line** (the checker reads your ifs); the type system contains
**a small functional language** (mapped/conditional/infer/template-literal) because JS computes
shapes at runtime so contracts must compute shapes at compile time; declaration merging exists;
deliberate unsoundness (bivariant methods, `Object.keys` as `string[]`) — TS chooses "useful for
real JS" over type-theoretic purity every time they conflict.
Vendor test: Flow, Closure, JSDoc-checked-by-tsc — every checker for JS grew the same organs
(structural, flow-sensitive, gradually adoptable). [INFERENCE]{verified}

### F2 — ERASURE: the contract layer may describe the program, never act in it
From limitation 4. Surprises: a type annotation cannot validate an API response; `instanceof T` is
impossible; `private` isn't private; generics vanish at runtime; **Node runs .ts by replacing types
with whitespace**; enums are hated precisely because they violate this force (they act).
Vendor test: erasure survives every toolchain swap — tsc, esbuild, swc, Node all agree types die
at build. [FACT: Node docs "no type checking is performed", verified 2026-07-23]{verified}

### F3 — PROMISE: wherever the checker cannot see, someone's word stands in for proof
From limitation 5. Every type is either **proven** (derived by the checker from code it saw) or
**promised** (asserted by a human) — and promises, unlike proofs, can be wrong. Surprises: wrong
`@types` break you silently (a promise you imported); `as` / `!` compile clean and detonate later,
far from the lie; `any` infects everything it touches; an ecosystem of runtime validators (zod et
al.) exists *because* the type system by design cannot do that job. Vendor test: every erased-types
system (TS, Flow, Python type hints) grows the same validator ecosystem at its edges.
[INFERENCE]{verified — renamed from "TRUST" 2026-07-23 at learner's challenge: the phenomenon is
TS-derived, but "trust" was borrowed cross-guide vocabulary; "proven vs promised" is the
domain-native statement, and it is beat 2 of the master question}

### F4 — DIALECT: one language, many houses — the same code means different things under different house rules
From limitation 6. Surprises: the same file is red in one repo and green in another (strict
family); an import resolves in dev and fails in CI (moduleResolution); "TypeScript" in a 2019
codebase is a visibly different dialect from a 2026 one (defaults flipped, fossils banned);
go-to-definition behaves differently across a monorepo's project references. Vendor test: every
tool serving all of JS grows per-house config (Babel, ESLint, bundlers) — fragmentation is the
substrate's, not the vendor's. [INFERENCE]{verified — force promoted from Ch-11-only status at
learner's instinct, 2026-07-23}

## Invariants (8 laws)

1. **No type survives to runtime.** Nothing written in the type world can act at run time.
   (Fossil exceptions — enum, namespace, parameter properties — are marked dying; Ch12.) — **Ch1**. [FACT]{verified}
2. **Shape is the only identity the checker sees.** Names are for humans; compatibility is
   structural. — **Ch3**. [FACT]{verified}
3. **Every type is a set of values, and assignability is the subset test.** `|` = union, `&` =
   intersection, `never` = empty set, `unknown` = universal set, literal = one-element set.
   — **Ch3**. [MODEL]{verified}
4. **A variable's type is not fixed — it narrows with every check the checker can see.** — **Ch4**. [FACT]{verified}
5. **Types can be computed, and the checker is the computer.** Hover shows the *result* of a
   type-level program (or, worse, its unevaluated source). — **Ch6**. [FACT]{verified}
6. **An error is a failed subset proof, reported inside-out — read it from the bottom.** — **Ch7**. [FACT]{verified}
7. **Whatever the checker doesn't know, it takes on your word — and a false word fails far from
   where it was given.** (`as`, `!`, `any`, ambient declarations.) — **Ch8**. [FACT]{verified}
8. **Everything beyond the program's edge is untyped until proven.** The checker verifies the
   inside; the edges are promises or runtime checks. — **Ch9**. [FACT]{verified}

## Derivation graph (dependency order)

### Two worlds + erasure (the annotation layer)
- Parents: PRIMARY — limitations 1+4: contracts must be written into the code, yet the runtime is
  untouchable; so TS interleaves a second, deletable language into JS files. [FACT]{verified}
- Inevitability evidence: **JSDoc type comments and Closure Compiler annotations** — the ecosystem
  was already writing erased contracts as comments before TS existed; Svelte's 2023 move back to
  JSDoc proves the equivalence ("it's all typescript either way" — R. Harris). [FACT: pain 4.5]{verified}
- Breaks because: a second language woven into the first makes files unreadable to JS eyes → the
  symbol-soup problem this guide exists to cure (Ch1 teaches the partition).
- Economics: **buys** compile-time contracts on any JS codebase, zero runtime cost/risk; **costs**
  visual density, a second grammar to learn, and permanent inability to enforce anything at runtime.
- Inevitability: **substrate-forced**. Force: F1×F2 · Ladder: L2 · Tier: 1 · Chapter: 1

### Inference + widening (types nobody wrote)
- Parents: PRIMARY — annotating everything is unaffordable (adoption dies); and per F1 the
  contracts exist even unwritten, so the checker recovers them from initializers and returns. {verified}
- Inevitability evidence: nobody annotated JS, ever; a checker demanding total annotation had
  already lost (Closure's verbosity vs TS's uptake). [INFERENCE]{inferred}
- Breaks because: recovered types are invisible — "the type I need is inferred and I can't see it"
  (pain 1.5) → hover-as-primary-instrument, and later `satisfies` (pin without widening).
- Economics: **buys** typed code that still looks like JS; **costs** invisible knowledge (reading
  requires asking the checker) and widening surprises (`let` unpins literals).
- Inevitability: **substrate-forced**. Force: F1 · Ladder: L2 · Tier: 1 · Chapter: 2

### Structural typing + types-as-sets (shape is identity; sets are the algebra)
- Parents: PRIMARY — limitation 3: JS relates values by shape (a name-based checker would reject
  virtually all working JS) and JS values are genuinely "this or that" (a field is `string` or
  `null`) — the contract language needs shape-identity plus OR/AND/none/all. {verified}
- Inevitability evidence: duck typing itself (`if (obj.swim) obj.swim()`) is the pre-existing
  workaround structural typing formalizes; the union pipe existed in JSDoc (`@param
  {string|number}`) before TS. [FACT]{verified}
- Breaks because: same-shaped-but-different-meaning values interchange (`UserId`/`OrderId` both
  `string`) → brands (Ch9); honesty about unknown keys → excess-property fence, `Object.keys` as
  `string[]` (Ch9); sets combine but don't *decide* → narrowing (next).
- Economics: **buys** typing for all existing JS patterns + an algebra the checker can prove things
  about; **costs** no nominal distinctions, the literal-vs-variable asymmetry, and symbol density
  (`|`,`&`,`never`) that reads as noise until the set model clicks — then it reads as arithmetic.
- Inevitability: **substrate-forced**. Force: F1 · Ladder: L2 · Tier: 1 · Chapter: 3

### Flow narrowing (the checker reads your ifs) — ONE concept, four costumes
- Parents: PRIMARY — unions without narrowing are unusable; and JS *already* branches on
  `typeof`/`in`/tags — the checker must read the checks people already wrote. {verified}
- Inevitability evidence: the `typeof` checks in every JS codebase predate TS; discriminated-union
  style (Redux `action.type` switches) predates checker support for it. [FACT]{verified}
- Breaks because: the checker only follows checks it can *see locally* — cross-statement facts die
  (the `findIndex`-then-index trap, pain 6.6) → predicates/assertion functions (costumes of the
  same engine: built-in guards · `x is T` · `asserts` · tag switches — collapse group A).
- Economics: **buys** dynamic-feeling code that is statically proven, no casts; **costs** the
  reader must track *where in the flow* they are (a type is a function of line number), and the
  engine's local-only sight produces "but I just checked!" moments.
- Inevitability: **substrate-forced**. Force: F1 · Ladder: L2 · Tier: 1 · Chapter: 4

### Generics (contracts with holes)
- Parents: PRIMARY — functions that work over many shapes: typing them concrete duplicates code;
  typing them `any` severs output from input — the contract must carry a *variable*. {verified}
- Inevitability evidence: pre-generics TS/JSDoc used overload stacks and `any`-with-comments;
  every container API demanded it. [INFERENCE]{inferred}
- Breaks because: (a) parameters need bounds → `extends` constraints (overloaded keyword —
  assignability, not inheritance); (b) relating parameterized types → variance, where TS chose
  deliberate bivariant unsoundness for methods to keep `Array<T>` usable (the "could be
  instantiated with a different subtype" riddle, pain 2.3) — mention here, depth in reference;
  (c) describing *transformations* of shapes exceeds generics → the type-level language (next).
- Economics: **buys** one contract for infinitely many shapes, output tied to input; **costs** the
  single biggest reading hurdle — types unresolved until a call site — plus errors quantified over
  hypothetical types.
- Inevitability: **substrate-forced**. Force: F1 · Ladder: L2 · Tier: 1 · Chapter: 5

### The type-level language (conditional · mapped · template-literal · infer) + utility stdlib
- Parents: PRIMARY — limitation 3 at full strength: JS computes shapes at runtime (pick/omit,
  event-name conventions, ORMs/builders), so the description language must compute shapes at
  compile time — branching, iteration, capture, string-building. {verified}
- Inevitability evidence: before mapped types people **hand-wrote every derived interface and they
  drifted** (UpdateUser vs User); utility types shipped as the stdlib of recipes everyone was
  writing by hand; the `Prettify<T>` helper people still write to flatten hovers (pain 4.6). [FACT]{verified}
- Breaks because: computed types produce unreadable expansions in hovers/errors (pain 1.2, 1.3 —
  open issue #35246) and can exceed the checker's recursion budget (TS2589) → Ch7's error-reading
  skill + reference symptom rows.
- Economics: **buys** types that follow data transformations automatically; **costs** a second
  programming paradigm to read, hover walls, compile-time cost, and the hyper-typing temptation.
- Inevitability: **substrate-forced** (the *language*); individual utility names product-contingent
  → deflation table + reference. Force: F1 · Ladder: L2 · Tier: 2 (Tier-1 for READING) · Chapter: 6
  · **LEARNER-PRIORITY (depth)**
- Teach as: **collapse groups C + D — a tiny pure functional language; utility types are its
  standard library.** Reading skill: *evaluate type expressions by hand like you'd trace a reduce.*

### Error anatomy (the proof transcript)
- Parents: PRIMARY — structural checking over computed types means an error must explain a failed
  subset proof over possibly-computed shapes; the explanation mirrors the nesting (TS2322 novels),
  and the checker's recursion budget surfaces as TS2589. {verified}
- Inevitability evidence: the coping ecosystem — read-bottom-up folklore, ts-error-translator,
  Pretty TypeScript Errors — exists because the skill is real and unteached (pain 2.4). [FACT]{verified}
- Breaks because: n/a (skill node; Part II capstone — errors are the checker's logic exposed).
- Economics: **buys** errors as *the checker showing its work* — free debugging information;
  **costs** the learning cliff this chapter removes.
- Inevitability: **substrate-forced** (structure of proofs); message format product-contingent.
  Force: F1 · Ladder: L2 · Tier: 2 · Chapter: 7 · **LEARNER-PRIORITY (depth)**

### Escape hatches, graded: any → unknown → as/! → satisfies
- Parents: PRIMARY — F3 (PROMISE): migration from JS, checker limitations, and edges demand a way
  to proceed without proof. `any` (total surrender) came first; its contagion (pain 3.3) forced `unknown`
  (hold anything, prove before use); `as`/`!` are scoped lies; `satisfies` (TS 4.9) exists because
  `as` casts **rot silently on refactor** (pain 4.3) and annotations widen — check without
  widening. {verified}
- Inevitability evidence: `as`-before-`satisfies` and cast-rot documented; validate-your-
  `JSON.parse` discipline predates the `unknown` keyword. [FACT]{verified}
- Breaks because: every hatch is a lie the checker believes → invariant 7; reading skill = a
  **promise audit** (collapse group B: `as`, `!`, `declare` = promises with zero runtime backing;
  `satisfies` pointedly NOT in the group — it checks).
- Economics: **buys** gradual adoption and an exit when the checker is wrong; **costs** silent
  detonation sites — the failure never fires where the lie was written.
- Inevitability: **substrate-forced** (hatches as a class); individual keywords product-contingent.
  Force: F3 · Ladder: L2 · Tier: 1 · Chapter: 8

### The edge of the map: runtime validation + brands
- Parents: PRIMARY — limitation 5: the wire/user/disk sends whatever it wants; a compile-time
  contract cannot check it (F2 forbids TS from doing it itself) → validators (zod et al.,
  parse-don't-validate); SECONDARY — structural typing can't distinguish semantically different
  same-shapes → branded types. {verified}
- Inevitability evidence: "TypeScript has no control over what fetch returns" crash genre (pain
  4.2); brands as the standard workaround for nominal needs (pain 4.1). [FACT]{verified}
- Breaks because: validation is runtime cost and duplication (schema + type) → schema-first
  libraries inferring the static type from the runtime schema (the loop closed).
- Economics: **buys** types that are *true* at the boundary, not just declared; **costs** runtime
  work, a dependency, and schema/type duplication unless schema-first.
- Inevitability: **substrate-forced** (some runtime check must exist); specific libraries
  product-contingent → reference. Force: F3 · Ladder: L3 · Tier: 1 · Chapter: 9

### The declaration world: .d.ts · declare · @types · merging/augmentation · declaration maps
- Parents: PRIMARY — the world's code is JS with no types, yet must be usable from checked code:
  describe-without-touching *at package scale* (F2 applied to the ecosystem). {verified}
- Inevitability evidence: **DefinitelyTyped itself** — a community hand-writing headers for other
  people's untyped code, 8000+ packages; it existed because nothing else could bridge the gap. [FACT]{verified}
- Breaks because: a hand-written map of someone else's territory goes stale/wrong (pain 3.10) →
  augmentation/patching skills; and go-to-definition lands on the map instead of the territory
  (pain 1.1) → declaration maps (`.d.ts.map`).
- Economics: **buys** a typed view of the entire untyped JS universe; **costs** a parallel file
  universe to navigate (the learner's fragmented-pieces confusion lives here), trust in third-party
  promises, staleness.
- Inevitability: **substrate-forced** (mechanism); @types/DT arrangement product-contingent →
  reference. Force: F2×F3 · Ladder: L3 · Tier: 1 (for traversal) · Chapter: 10 · **LEARNER-PRIORITY (depth)**

### tsconfig: the rules of the house
- Parents: PRIMARY — limitation 6 (F4): one checker serving every runtime, bundler, and
  strictness era means the dialect must be declared per-project. {verified}
- Inevitability evidence: the strict-family ratchet (each new check would break old code, so each
  ships as a flag); moduleResolution modes tracking Node/bundler reality; 6.0's default flips.
  [FACT: verified 2026-07-23]{verified}
- Breaks because: the reader who ignores tsconfig misreads *everything* (same code, different
  errors); monorepo project references add build-order and stale-`.d.ts.map` navigation failures
  (pain 1.4).
- Economics: **buys** one checker serving every runtime and migration stage; **costs** meaning
  that depends on config — reading a repo must start at tsconfig — and a combinatorial flag
  surface (→ reference; the guide teaches only the ~8 meaning-changers).
- Inevitability: **product-contingent mechanism, substrate-forced need** — teach the need as law,
  flags to reference. Force: F4 · Ladder: L3 · Tier: 2 · Chapter: 11

### The fossil record: enum · namespace · parameter properties · experimental decorators
- Parents: PRIMARY — era artifact: TS (2012) predates ES2015 modules/classes; it filled JS's gaps
  with its own runtime features, then JS filled them natively, stranding TS's versions as
  erasure-violating fossils. {verified}
- Inevitability evidence: the official walk-back is complete — handbook: "you may not need an enum
  when an object with `as const` could suffice"; `--erasableSyntaxOnly` (5.8) bans the fossil
  family; Node type-stripping refuses to run them. [FACT: verified 2026-07-23]{verified}
- Breaks because: nothing — the arc is *closing*. Direction of travel: TS shrinks toward pure
  erasure (types-as-comments perfected). {inferred — trend claim, flagged at checkpoint}
- Economics: **buys** (historically) missing JS features; **costs** (now) runtime emission, tooling
  incompatibility, and a dialect line through every legacy codebase the reader must be able to date.
- Inevitability: **product-contingent, explicitly taught as such** (the guide's cleanest example of
  contingent-vs-forced). Force: F2 (by violation) + F4 · Ladder: L4 · Tier: 2 · Chapter: 12

REFERENCE-ONLY (accident, not essence): variance annotations `in`/`out` · `const` type parameters ·
decorators metadata detail · JSX typing machinery · lib.d.ts targets · `import defer` · iterator
helpers · per-flag tsconfig catalog · TS 7 Go-port operational facts (speed numbers, API gap,
`--checkers`) · Node stripping version matrix · `@types` authoring.

## Running example

- **World: "Relay" — a minimal webhook/event-delivery monorepo**: `server` (receives + dispatches
  events) · `sdk` package (typed client consumed by apps) · `app` (a consumer). Deliberately
  near-zero business logic — just enough value-code to hang types on. Structurally mirrors the
  learner's daily terrain (pnpm workspace, shared types package, server/client boundary, published
  SDK) with a neutral, universally understood domain. {verified — learner-approved 2026-07-23}
- Growth plan (never replaced):
  - Ch1–2: one server file — `deliver(event)` in plain TS; see the JS skeleton under the types;
    hover the unannotated bits.
  - Ch3–4: event payload shapes (structural + sets); delivery results as `ok | failed`
    discriminated union; dispatch narrows.
  - Ch5–6: `on<E extends EventName>(...)` typed handlers; handler-map type derived by mapped type;
    `` `event:${name}` `` template-literal names; configs via utility types.
  - Ch7: break a handler's type deliberately; read the wall bottom-up.
  - Ch8–9: an inbound payload is `unknown`; parse at the edge; `EventId` branded; the `as` that
    rots.
  - Ch10–11: the sdk ships `.d.ts` (+ declarationMap); a third-party middleware package with wrong
    `@types`; workspace tsconfigs + project references.
  - Ch12: inherit the "2019 version" of Relay — enums, namespaces, `private` — and read it fluently.
- **Field trips (repo-agnostic by design, learner decision 2026-07-23):** each reading-skill
  chapter closes with a drill phrased "open the repo you work in daily and …" (find where a type
  crosses a package boundary; hand-evaluate one hover wall; date the codebase by its syntax; run
  the promise audit on one file). The learner's real targets (their active project / their other
  repos) are exercised live in learn/walkthrough modes and are NEVER named in the guide text.
- Distance-to-destination: Relay is the anonymized skeleton of the codebases they read daily;
  field trips close the remaining gap immediately, not in three months.

## Misconception inventory (illusions → the breaking moment → owning chapter)

| Wrong belief (as said) | Exact moment it breaks | Ch |
|---|---|---|
| "TypeScript makes my code type-safe at runtime" | Node strips types to whitespace and runs what's left; the bad payload sails through | 1 (+9) |
| "Symbol soup means the logic is complex" | Delete the types from a dense line — a 3-line JS function remains | 1 |
| "The checker only knows what I annotate" | Hover an unannotated `const` — full type, recovered | 2 |
| "interface vs type is interchangeable / one is faster" | You need a union in an interface (can't), or two same-named interfaces silently merge | 3 (+10) |
| "`{}` means an empty object" | `"hello"` and `42` assign to it clean | 3 |
| "A variable has one type" | Hover the same variable on three lines of an if/else — three answers | 4 |
| "TS generics are Java generics (nominal, reified)" | `instanceof T` won't compile; type param gone at runtime | 5 |
| "Utility types are compiler magic" | You write `Partial` yourself in one line of mapped type | 6 |
| "TS errors are noise to skip" | Bottom line of the wall names the exact mismatch | 7 |
| "`any` and `unknown` are basically the same" | `unknown` refuses every operation until narrowed; `any` allows all and spreads | 8 |
| "If it compiles, it's correct" | The `as`-cast crash: checker praised code that dies on line 1 of runtime | 8 |
| "My response type validates the API" | Wire sends `fullName`, type said `name`; zero errors, runtime crash | 9 |
| "Types live where the code is" | Go-to-definition lands in a `.d.ts` three packages away | 10 |
| "TypeScript is one language" | Same file: red in this repo, green in that one — the house rules differ | 11 |

## Failure modes (production breakages — distinct from misconceptions)

| Breakage | Surface | Symptom | Owner |
|---|---|---|---|
| `any` contagion from one untyped import | checker | whole modules silently unchecked | Ch8 + ref |
| `!`/`as` detonation | runtime | crash far from the assertion site | Ch8 + ref |
| API shape drift | runtime edge | `undefined is not a function` in prod, types clean | Ch9 + ref |
| Wrong/mismatched `@types` | build | JSX "cannot be used as a component" walls; version drift | Ch10 + ref |
| Stale `.d.ts.map` / project refs | IDE | go-to-def lands in build output; refactors miss files | Ch11 + ref |
| tsconfig dialect mismatch | build | same code, errors here not there; import resolves in dev not CI | Ch11 + ref |
| `const enum` under isolatedModules / stripping | build/runtime | inlining bugs, Node refuses to run | Ch12 + ref |
| TS2589 instantiation blowup | checker | "excessively deep" on lib types (supabase joins, reselect) | Ch7 + ref |
| TS2322 novels | checker | assignability walls mirroring structure | Ch7 + ref |
| Bivariant method hole | checker (silent) | unsound callback accepted under full strict | Ch5 note + ref |
| Index access out of bounds | runtime | `undefined` crash; `noUncheckedIndexedAccess` off by default in `strict` | Ch4 note + ref |

## Jargon inventory (deflation; full four-field tables + citations in research corpus)

**Verdict summary: ~80% of TS's vocabulary is "just a complex name" for something a JS engineer
already knows.** The honest "complex concept" list is short: narrowing (flow-sensitive types) ·
conditional/mapped/infer/template-literal machinery (compile-time computation) · variance ·
unknown/never (top/bottom of the set order) · `satisfies` (check-without-widening) · erasure
itself (the model everything hinges on). Everything else deflates:

- structural typing = duck typing, checked early · inference = the guess you already make reading
  `const x = 5` · annotation = enforced JSDoc · type guard = the `typeof` check you already write ·
  discriminated union = Redux-style tag switch · tuple = fixed-shape array · index signature =
  dictionary · indexed access `T["k"]` = bracket lookup one level up · generic = function argument
  that is a type · `extends` (constraint) = "assignable to," NOT inheritance · `.d.ts` = header
  file · `declare` = "exists at runtime, trust me" · @types = types-as-a-package · augmentation =
  typed monkey-patching · `as const` = freeze to exact values · utility types = stdlib recipes ·
  `implements` = compile-time checkbox · parameter properties = constructor sugar · `private` =
  soft privacy (`#` is the real one) · type stripping = deleting comments the checker reads.

**Collapse groups (teach each as ONE concept):**
- **A. "Runtime checks the checker watches"** = narrowing in four costumes: built-in guards
  (`typeof`/`in`/`instanceof`/`===`) · predicates (`x is T`) · assertion functions (`asserts`) ·
  tag switches. Differences table in Ch4.
- **B. "Bare promises with zero runtime backing"** = `as` · `!` · `declare`/ambient.
  (`satisfies` pointedly excluded — it checks.) Ch8.
- **C. "A tiny pure functional language over types"** = conditional (`?:`) · `infer` (capture) ·
  mapped (`.map`) · template-literal (string building) · key remapping · distributivity (fan-out).
  Ch6.
- **D. "Library functions written in language C"** = all utility types (Partial/Pick/Omit/Record/
  Exclude/ReturnType/Awaited…). Ch6, table in reference.

## Decision forks (mini-tree in owning chapter; matrix in reference)

| Fork | Branch question (force-phrased) | Owner | Confusable neighbor (drill) | "Why not X?" to refute |
|---|---|---|---|---|
| `type` vs `interface` | Need union/mapped/computed (F1)? → type. Need merging/augmentation-openness? → interface. Else house style; default `type` (community consensus {inferred}) | Ch3 | declaration merging intent | "interface is faster/more OO" |
| union of literals vs `enum` | Need erasure-clean + JS-aligned? → `as const` union. Legacy codebase already enum? → read fluently, don't churn | Ch12 | numeric vs string enum runtime shapes | "enums are the proper way from C#/Java" |
| `any` vs `unknown` vs generic | Giving up (migration seam)? → any, quarantined. Unknown-but-will-prove? → unknown. Output must remember input? → generic | Ch8 | — | "any is faster to write" |
| `as` vs `satisfies` vs annotation | Want check + keep narrow inference? → satisfies. Override the checker (accept risk)? → as. Widen deliberately? → annotation | Ch8 | `as const` (different axis: freezing) | "as works fine" |
| guard fn vs assertion fn vs tag switch | Reusable boolean check? → predicate. Throw-on-bad invariant? → asserts. Closed set of variants? → tag switch | Ch4 | plain boolean fn (doesn't narrow) | "I'll just cast after checking" |
| validate vs assert at the edge | Data crosses the program edge (F3 PROMISE)? → parse/validate. Provably internal? → assert with receipts | Ch9 | `as` at the fetch site | "the backend is ours, it won't change" |
| fix wrong lib types: augment vs patch vs fork | Additive gap? → module augmentation. Wrong shipped types? → patch/vendored .d.ts. Dead lib? → fork or replace | Ch10 | global augmentation (wider blast radius) | "cast at every call site" |
| namespace vs ES module | Always ES modules in new code (official direction); namespaces = fossil to read | Ch12 | ambient `declare module` | "namespaces organize code" |

## Heuristics (compiled instincts — closing playbook)

1. **Read a TS file by deleting the types first**; the program is what remains. (Ch1)
2. **Hover is a question, not a decoration**: Shape? Says who? — proven or promised. (Ch2)
3. **When symbols blur, switch to set-arithmetic**: `|` or, `&` and, `never` empty, `unknown`
   anything — then reread. (Ch3)
4. **Name unions by their tag; switch on the tag** and let the checker do the case analysis. (Ch4)
5. **Reach for a generic only when an output must remember an input**; otherwise a union is enough. (Ch5)
6. **Error walls read bottom-up** — the last line is the disagreement; the rest is the checker
   showing its work. (Ch7)
7. **About to write `as`? Try `satisfies`. About to write `any`? Write `unknown`** and feel where
   it hurts — the pain is the missing proof. (Ch8)
8. **Every fetch/parse/env read gets a validator or stays `unknown`** — a declared edge type is
   fiction. (Ch9)
9. **Go-to-definition landing in `.d.ts` means you hit the map, not the territory** —
   declarationMap or the repo's src is the territory. (Ch10)
10. **Before judging any repo's code, read its tsconfig** — the house rules decide what the diffs
    mean. (Ch11)

## Clinic scenarios (multi-requirement, ≥4 constructs; guide close + learn-mode finale)

1. **Type Relay's plugin layer.** Third-party middlewares register handlers (generics +
   constraints), emit `plugin:${name}:${event}` events (template literals + mapped types), return
   `ok|failed` results (discriminated union + narrowing), declare config (satisfies), ingest
   external payloads (unknown + validator). Resolution maps requirement → construct → trade.
2. **Rescue a broken dependency.** A middleware lib ships wrong types into your strict repo:
   decide among augmentation / vendored `.d.ts` / patch / `unknown` quarantine, under constraints
   (upstream PR pending, CI strict, teammates on older TS). Includes reading the lib's fossil enums.
3. **The audit (reading-native finale).** Given an unfamiliar, deliberately dense snippet (mapped
   types + casts + generic indirection + an ambient import), produce the master-question report:
   for each value — Shape? Says who? — which shapes are proven, which are promised, whose promises
   they are, and what can actually crash. Then repeat it as a field trip on the learner's own repo
   (learn/walkthrough mode).

## Prediction inventory (✅ per chapter; ★ = learner's pre-paid intake FAQs — MUST be spent)

| Ch | Predict (novel-situation test) |
|---|---|
| 1 | ★types-vs-runtime, ★symbol-soup: given a dense snippet, mark exactly what survives compilation; "what does Node run?" |
| 2 | Infer the hover type of five expressions (`const` vs `let`, return type, widened literal) |
| 3 | Will each assignment error? (fresh literal vs via-variable; class instance into interface; `{}` traps; `A & B` access; what collapses to `never`) |
| 4 | Type of `x` at each marked line; the findIndex trap — why still `\| undefined` after the check |
| 5 | Resolve a generic call's return type by hand; predict the "could be instantiated with a different subtype" error |
| 6 | ★symbol-soup (spend): hand-evaluate a conditional type with `infer` on a given input; predict `Omit<...>` result; un-blur one real lib type |
| 7 | Given a real TS2322 wall: name the actual mismatched property; given TS2589: name the runaway type |
| 8 | ★what-for-what/gotchas (spend): five lines that compile — which can crash at runtime, and where does each detonate? |
| 9 | Which API drift crashes, where, and what the validator version does instead |
| 10 | ★fragmented-pieces (spend): trace a symbol's type across three files/packages; predict what go-to-definition lands on |
| 11 | Same snippet, two tsconfigs — which lines error under each? |
| 12 | Which constructs emit runtime code? Date this codebase by its syntax |

## Chapter skeleton (last-responsible-moment linearization — 12 chapters, 4 parts + closing; sized for a couple of sittings, NOT a course)

| # | Failure (reader's voice) | Abstractions born | Force | Invariants | Illusion refuted |
|---|---|---|---|---|---|
| 1 | "This file is noise — I can't find the program" | two worlds, erasure, annotation | F1×F2 | 1 | "runtime type safety"; "soup = complex logic" |
| 2 | "There's a type here but nobody wrote it" | inference, widening, hover-as-instrument | F1 | — | "checker only knows annotations" |
| 3 | "It accepted an object of the 'wrong' class" | structural typing + sets algebra, assignability, excess-property fence | F1 | 2, 3 | "names are identity"; "`{}` = empty object"; interface-vs-type |
| 4 | "Same variable, three different types" | narrowing engine (group A as ONE concept) | F1 | 4 | "a variable has one type" |
| 5 | "Typing this helper with `any` lost the plot" | generics, constraints, call-site resolution, variance note | F1 | — | "Java generics" |
| 6 ★ | "The hover is a wall of `extends infer` gibberish" | type-level language (C) + utility stdlib (D) | F1 | 5 | "utility types are magic" |
| 7 ★ | "Forty lines of error for a one-line bug" | error anatomy, bottom-up reading, TS2589 budget | F1 | 6 | "errors are noise" |
| 8 | "It compiled. It crashed." | any→unknown, as/!, satisfies, promise audit (group B) | F3 | 7 | "compiles = correct"; "any ≈ unknown" |
| 9 | "The type said User; the wire said otherwise" | edge validation, parse-don't-validate, brands | F3 | 8 | "response type validates the API" |
| 10 ★ | "Go-to-definition dumped me in a 3000-line .d.ts" | declaration world: .d.ts, declare, @types, merging, decl-maps | F2×F3 | — | "types live where the code is" |
| 11 | "Clean in that repo, red in this one — same file" | tsconfig dialects, strict family, resolution, project refs | F4 | — | "TS is one language" |
| 12 | "This 2019 codebase breaks every law I learned" | the fossil record; the purification arc | F2+F4 | — | "enums are the proper way" |

★ = learner-priority depth chapters (their picks: 6, 7, 10). Parts: I = ch1–2 (Seeing double) ·
II = ch3–7 (The checker's logic, capstoned by error-reading) · III = ch8–9 (Promises) · IV = ch10–12
(Other people's code — the traversal payoff). Closing block: master map redraw · decision playbook
· heuristics · 3 clinics. Master map: two planes (value/type), erasure trapdoor between them,
borders (edges/imports/casts) as crossing-points, house-rules frame around everything (F4); grows
per part.

## Consistency check (2026-07-23, round 2)

- [x] Invariants pairwise compatible (1/7/8 are facets of erasure+promise, non-contradictory)
- [x] No abstraction violates the center (fossils *test* it and are taught as the violation that proves the rule)
- [x] No two forces explain the same surprise set (F1 the contract's existence+shape · F2 runtime
      absence · F3 proven-vs-promised · F4 per-house meaning)
- [x] No two chapters teach the same failure (12 distinct failures, each from the pain inventory)
- [x] No concept precedes its parent in the linearization (sets→narrowing→generics→type-level→
      errors; two-worlds before everything; declarations before tsconfig/monorepo)
- [x] {speculative} nodes for final confirm: **master question v3** ("What can this value be,
      right here — and how does the checker know?") · **"TS shrinks toward pure erasure" trend
      claim** · **"default `type`, interface for merging" community-consensus framing**
Result: **PASS** (pending final learner confirm on the three items above)

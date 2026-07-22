# TypeScript — the mental model

> **How this guide is built.** One tiny codebase ("Relay," a webhook-delivery monorepo) grows from a single file to a published SDK, and every concept arrives only when something in Relay visibly breaks without it. Before each fix you'll be asked to predict — commit to an answer, then open the hidden one. Analogies come with the exact place they stop being true. Terms get deflated to the familiar thing they secretly are. And at the end of most chapters, a **field trip**: run the new skill on the repo *you* work in daily. Expect this machinery; it's the point.

**Verified against live docs, July 2026** (TypeScript 7.0). Fast-changing facts — versions, flags, tool tables — live in [reference.md](reference.md), dated and cited. This document carries only what ages slowly.

**Prerequisites, honestly:** fluent JavaScript (closures, promises, modules, destructuring), comfort with a code editor that has TypeScript's language service in it (VS Code or anything similar), npm/package.json basics. **No TypeScript is assumed.** If you can read JS, you're in.

---

## Table of contents

- [The whole thing in one breath](#the-whole-thing-in-one-breath)
- [The scary words, deflated](#the-scary-words-deflated)
- [The master map, v0](#the-master-map-v0)
- **Part I — Seeing double**
  - [Chapter 1 — this file is noise: I can't find the program](#chapter-1--this-file-is-noise-i-cant-find-the-program)
  - [Chapter 2 — there's a type here but nobody wrote it](#chapter-2--theres-a-type-here-but-nobody-wrote-it)
- **Part II — The checker's logic**
  - [Chapter 3 — it accepted an object of the wrong class](#chapter-3--it-accepted-an-object-of-the-wrong-class)
  - [Chapter 4 — same variable, three different types](#chapter-4--same-variable-three-different-types)
  - [Chapter 5 — typing this helper with any lost the plot](#chapter-5--typing-this-helper-with-any-lost-the-plot)
  - [Chapter 6 — the hover is a wall of gibberish](#chapter-6--the-hover-is-a-wall-of-gibberish)
  - [Chapter 7 — forty lines of error for a one-line bug](#chapter-7--forty-lines-of-error-for-a-one-line-bug)
- **Part III — Promises**
  - [Chapter 8 — it compiled. It crashed.](#chapter-8--it-compiled-it-crashed)
  - [Chapter 9 — the type said User; the wire said otherwise](#chapter-9--the-type-said-user-the-wire-said-otherwise)
- **Part IV — Other people's code**
  - [Chapter 10 — go-to-definition dumped me in a 3,000-line .d.ts](#chapter-10--go-to-definition-dumped-me-in-a-3000-line-dts)
  - [Chapter 11 — clean in that repo, red in this one](#chapter-11--clean-in-that-repo-red-in-this-one)
  - [Chapter 12 — this 2019 codebase breaks every law I learned](#chapter-12--this-2019-codebase-breaks-every-law-i-learned)
- **Closing**
  - [The architecture clinics](#the-architecture-clinics)
  - [Appendix A — the models to keep](#appendix-a--the-models-to-keep)
  - [The heuristics playbook](#the-heuristics-playbook)
  - [Appendix B — the questions for anything new](#appendix-b--the-questions-for-anything-new)
  - [The completed master map](#the-completed-master-map)
  - [The skeleton map](#the-skeleton-map)
  - [Spaced review schedule](#spaced-review-schedule)
  - [Concordance](#concordance)

---

## The whole thing in one breath

**This entire technology exists because JavaScript programs are held together by unwritten agreements about the shape of every value — agreements that outgrow human memory — so TypeScript writes them down and checks them, without ever touching the program that runs.**

Four pressures shape everything you will ever see in a TypeScript file:

| Force | One line | What it explains |
|---|---|---|
| **CONTRACT** | shapes must be written down, checked *before* running — and the contract language must be able to say everything real JS does | why unannotated code is still fully typed; why identity is shape-based; why there's a whole little language inside the types |
| **ERASURE** | types describe the program, they never act in it | why a type can't validate an API response; why `private` isn't private; why Node runs `.ts` files by deleting the types |
| **PROMISE** | wherever the checker cannot see, someone's word stands in for proof | why `as` and `!` compile clean and crash later; why wrong `@types` hurt you silently; why runtime validators exist |
| **DIALECT** | one language, many houses — the same code means different things under different house rules | why a file is red in one repo and green in another; why reading a codebase starts at tsconfig.json |

And one question — the whole guide compressed to a reflex you can run on any line of TypeScript you will ever meet:

> 🔎 **Shape? Says who?**
> *Shape?* — what can this value be, right here? (You already ask this in JavaScript. Hover is the answer; type syntax is just the notation the answer is written in.)
> *Says who?* — is that shape **proven** (the checker derived it from code it read) or **promised** (a human asserted it — an annotation, a `.d.ts` three packages away, an `as`)? Proofs you can trust. Promises you can trace — and promises are exactly what can be wrong at runtime.

The journey, by capability — not topics:

| Part | Chapters | What you can do after it |
|---|---|---|
| **I — Seeing double** | 1–2 | look at any dense TS file and instantly separate the program from the claims about it; ask the checker what it knows |
| **II — The checker's logic** | 3–7 | predict what the checker will accept, infer, and narrow — and read its longest error novels bottom-up without flinching |
| **III — Promises** | 8–9 | spot every place a codebase substitutes a human's word for a proof, and judge which ones can detonate |
| **IV — Other people's code** | 10–12 | traverse types across packages and `.d.ts` files, read any repo's dialect from its tsconfig, and date legacy code on sight |

---

## The scary words, deflated

Eight terms cause most of the fear. Each is something you already know wearing a costume:

| Scary word | The familiar thing it secretly is |
|---|---|
| **structural typing** | duck typing — "if it has the members, it fits" — checked before the program runs |
| **generic** (`<T>`) | a function argument, except the argument is a *type*, filled in at each call |
| **narrowing** | the `typeof`/`if` checks you already write — the checker reads them and shrinks the type per branch |
| **discriminated union** | a Redux-style object with a `type` tag and a `switch` on it |
| **`.d.ts` file** | a header file: types only, no code — a description of some JavaScript that lives elsewhere |
| **`infer`** | a capture group, like in a regex — "match this shape and hand me that piece" |
| **`satisfies`** | a validator that checks a value against a shape *without changing anything* |
| **declaration merging** | reopening an object to add properties — but for types |

Names will keep deflating like this for the whole guide. Where several terms turn out to be **one thing in costumes** (spoiler: the four kinds of "type guard" are one mechanism), you'll get one concept and a differences table, not four definitions.

---

## The master map, v0

Everything in TypeScript lives on one picture: **two planes, one trapdoor, a border, and a frame.** Here it is almost empty. Each part of the guide fills a region; the layout never changes.

```
        HOUSE RULES (tsconfig)  ····· Part IV ·····························
   ┌─────────────────────────────────────────────────────────────────────┐
   ·                                                                     ·
   ·   TYPE PLANE  (exists only before the build)                        ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  ?? claims about values ??    Parts I–II  │  ←── promises       ·
   ·   │                                           │      (Part III)     ·
   ·   └──────────────────┬────────────────────────┘                     ·
   ·                      ▼ ERASURE (the trapdoor — Part I)              ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  VALUE PLANE — plain JavaScript, running  │  ←── the outside    ·
   ·   │                                           │      world (Part III)·
   ·   └───────────────────────────────────────────┘                     ·
   ·                                                                     ·
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** two horizontal planes — the top one holds *claims about values* (types), the bottom one holds the *values themselves* (running JavaScript). The trapdoor between them is one-way and total: everything on the top plane is deleted at build time. Arrows entering from the right are the two ways the top plane can be wrong: human promises injected without proof, and outside-world data the top plane never sees. The dotted frame around everything is the house rules: per-repo settings that change what the top plane even means. Regions marked `??` fill in as you read.

*Don't worry if most of this makes no sense yet. By the closing page you will redraw it from memory.*

---

# Part I — Seeing double

---

## Chapter 1 — this file is noise: I can't find the program

Meet **Relay**, the codebase this whole guide grows: a small webhook-delivery service. Someone sends it an event; Relay delivers that event to whoever subscribed. That's all it does.

You open your team's Relay repo for the first time and land on this:

```ts
export async function deliver<E extends RelayEvent>(
  event: E,
  targets: ReadonlyArray<Subscriber<E["kind"]>>,
  opts?: Partial<DeliveryOptions>
): Promise<DeliveryResult<E>> {
  const results: Array<Attempt<E>> = [];
  for (const t of targets) {
    results.push(await attempt(t, event, opts?.timeoutMs ?? 5_000));
  }
  return summarize(event, results);
}
```

Your JS instincts say this should be readable — it's a loop over targets, obviously — but your eyes keep snagging on `<E extends RelayEvent>`, `Subscriber<E["kind"]>`, `Partial<...>`. It *feels* like the logic must be as complicated as the line looks.

> ✅ **Predict** — before reading on: how many of the characters on those lines does the computer that *runs* this code actually execute? Take a guess as a percentage.

### Two programs, one file

Here's the fact the whole language is built on. A TypeScript file contains **two programs interleaved**:

1. **The value program** — ordinary JavaScript. Loops, awaits, pushes. It runs.
2. **The type program** — *claims about the values* flowing through the first program. It never runs. It is read once, by a checker, before the build — and then **deleted**.

This design exists because of a collision between two facts. JavaScript can't state what shape a value must have — every JS function you've ever written had a contract ("this takes an event object with a `kind` string") that lived only in your head, a doc comment, or a test. And the runtime is untouchable — the world's engines run JavaScript, and the world's code *is* JavaScript, so a fix that changed runtime behavior or demanded rewrites was never going to be adopted. The only move left: write the contracts *into the file* in a second language that is **guaranteed removable**. People were already doing exactly this by hand — JSDoc type comments, checked by tools like the Closure Compiler, years before TypeScript existed. TypeScript is that workaround, given real syntax. (When the Svelte team moved their library code back to JSDoc comments in 2023, its author put it perfectly: *"it's all typescript either way."* The costume changed; the two-program structure didn't.)

So, the answer to the predict: strip every type from `deliver` and here is the entire program that runs —

```js
export async function deliver(event, targets, opts) {
  const results = [];
  for (const t of targets) {
    results.push(await attempt(t, event, opts?.timeoutMs ?? 5_000));
  }
  return summarize(event, results);
}
```

A loop. Your instincts were right; roughly half those characters were claims, not code. This is not a metaphor: when Node.js runs a `.ts` file directly, it literally **replaces the type syntax with whitespace** and executes what's left — no checking, nothing added, line numbers preserved.

> [!IMPORTANT]
> **Law 1 — No type survives to runtime.** Nothing written on the type plane can act at run time. Not validate, not convert, not protect. Describe only.

> [!WARNING]
> **You probably believe: "TypeScript makes my code type-safe at runtime."** It's false, and it isn't a corner case — it's the design. The moment it breaks: a request hits Relay with a garbage payload. Every annotation in the file says `RelayEvent`; the checker approved everything; Node deleted the types before the first line ran, and the garbage sails straight through. What the types bought you was *compile-time* proof about the code paths — never a runtime guard. (What to do about that gap is Part III.)

### How to read a dense line

The skill this chapter installs — the one that kills the noise — is **the partition**. For any line, sort each token onto a plane:

- After a `:` and before `=` or `)` → type plane.
- Inside `<...>` right after a function or type name → type plane.
- `type X = ...` and `interface X { ... }` lines → *entirely* type plane.
- `as`, `satisfies`, and friends → type plane (Chapter 8 has opinions about these).
- Everything else → value plane. That's the program.

> 🔑 **Analogy:** a TypeScript file is a building's floor plan printed on transparent film, taped over a photograph of the building. The photo is the program; the film is claims about it. You can lift the film off any time — the building doesn't change. *Where it breaks:* a floor plan can be checked against the photo only while both are in your hands. At runtime the film is gone — nobody at the building will ever look at it again. That break is Law 1, and it is why Part III exists.

### The trade

> ⚖️ **The trade.** Interleaving a second language buys you compile-time contracts on any JS codebase with zero runtime cost or risk — and it costs you exactly the thing that brought you here: visual density, a second grammar to learn, and the permanent inability of that grammar to enforce anything once the program runs.

> ✅ **Predict.** Below are five constructs. Which of them leave *anything* behind in the JavaScript that runs? Commit before opening.
>
> ```ts
> 1. interface Subscriber { url: string }
> 2. const MAX = 3 as const
> 3. enum Status { Ok, Failed }
> 4. function f(x?: number) {}
> 5. import type { RelayEvent } from "./events"
> ```
>
> <details><summary>Answer</summary>
>
> Only **#3**. `interface` (1) is pure type plane — deleted. `as const` (2) is a claim about `3`; the value `3` stays, the claim goes. The optional marker in (4) is type plane; `function f(x) {}` remains. `import type` (5) is an import that *announces* it's type-plane-only, so the whole line is deleted at build.
> `enum` (3) is the black sheep: it compiles to a real JavaScript object that exists at runtime — a violation of Law 1 from TypeScript's early days, and exactly why modern tooling increasingly bans it. Chapter 12 tells that story; until then, every other type you meet obeys the law.
> </details>

> 🧭 **Field trip.** Open the TS repo you work in most. Pick the densest file in it. For sixty seconds, read it with the partition: mentally delete everything on the type plane. Watch a plain JS program surface. That program was always there.

---

## Chapter 2 — there's a type here but nobody wrote it

Relay grows its first real logic. You write plain, annotation-free lines:

```ts
const attempts = [];
const timeoutMs = 5_000;
let lastError = null;

function backoff(attempt: number) {
  return Math.min(2 ** attempt * 100, 30_000);
}
```

Then you hover `backoff` in your editor and it says `function backoff(attempt: number): number`. You never wrote that return type. Hover `timeoutMs`: `5000` — not even `number`, the literal `5000`. Somebody, somewhere, is filling in types you didn't write. If you can't see where types come from, you can't trust *any* type you meet in a strange codebase.

### The checker recovers what you didn't write

This exists because the alternative failed on contact with reality. The contracts in your code are real whether or not you write them — `backoff` returns a number because `Math.min` returns a number, full stop. A checker that demanded you *annotate* every one of those facts would drown a codebase in ceremony; nobody annotated JavaScript, ever, and tools that demanded verbose annotations lost to TypeScript precisely because of it. So the checker does what you do when you read `const x = 5`: it **infers**. It reads the right-hand side and derives the type. Annotation is for the places inference can't reach (function parameters — the checker can't know what callers will send) or where you want to state intent.

This has a consequence that changes how you read code forever: **most of the types in a real TypeScript codebase are invisible.** The file shows you maybe a tenth of what the checker knows. The other nine-tenths exist only as answers to a question you must ask — and the instrument for asking is the hover.

> 🔎 **Shape? Says who?** — this is the moment the master question becomes physical. *Shape?* Hover it: that tooltip is not documentation, it's the checker's live derivation for this exact spot. *Says who?* If nobody wrote an annotation, the checker **proved** it from the code it read. Proven types can still be inconvenient — they are never wrong. (Promised types are another matter; Part III.)

### Widening — why `const` and `let` hover differently

Hover these:

```ts
const kind = "delivery.failed";   // hover: "delivery.failed"
let mode = "retry";               // hover: string
```

The `const` can never be reassigned, so the checker keeps the most specific claim possible: this is *the string `"delivery.failed"`*, a one-value type. The `let` can be reassigned, so the checker **widens** the claim to `string` — pinning it to one literal would make every later assignment an error. Same value, different *mutability*, different type. You already knew this instinctively; the checker just wrote it down. (When you need a `let`-like structure to keep its exact literals, that's the job `as const` from Chapter 1's predict does — freeze everything to its most specific form.)

> 🔑 **Analogy:** inference is a court stenographer — it records what your code actually said, verbatim, without being asked. *Where it breaks:* a stenographer's transcript is passive. The checker's inferences are *load-bearing* — every later line is checked against them, so an inference you never look at can still fail a line you're writing now. That's why hover is a habit, not a luxury.

> ⚖️ **The trade.** Inference buys typed code that still looks like JavaScript — near-zero ceremony. It costs *visibility*: the knowledge exists but not on the page, so reading TypeScript is a dialogue with the checker, not a monologue from the file. The reader who won't hover is reading a tenth of the codebase.

> ✅ **Predict.** What does hover show for each of `a`–`e`? Be exact — `string` vs a literal matters. Commit, then open.
>
> ```ts
> const a = 42;
> let b = 42;
> const c = { retries: 3 };
> const d = [1, 2, 3].map(n => n * 2);
> function e(x: number) { if (x > 0) return "up"; return "down"; }
> ```
>
> <details><summary>Answer</summary>
>
> `a: 42` (const → literal). `b: number` (let → widened). `c: { retries: number }` — surprise: the *property* widens even under `const`, because `c.retries = 4` is legal; the `const` protects the binding, not the fields. `d: number[]` (map's callback returns `number`). `e: (x: number) => "up" | "down"` — the checker collected every return and built an either-or claim; that `|` notation is Chapter 3's subject.
> If `c` surprised you, you've just learned to distrust your first guess about *where mutability lives* — exactly the instinct hover exists to check.
> </details>

> 🧭 **Field trip.** In your daily repo, find a function with no return annotation that other files import. Hover it. That inferred type is a contract every caller silently depends on — nobody wrote it, everybody's bound by it.

---

### The map after Part I

```
        HOUSE RULES (tsconfig)  ····· Part IV ·····························
   ┌─────────────────────────────────────────────────────────────────────┐
   ·                                                                     ·
   ·   TYPE PLANE — claims about values                                  ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  written claims: annotations              │  ←── promises       ·
   ·   │  recovered claims: INFERENCE (hover!)     │      (Part III)     ·
   ·   │  ?? how claims relate: Part II ??         │                     ·
   ·   └──────────────────┬────────────────────────┘                     ·
   ·                      ▼ ERASURE — one-way, total (Law 1)             ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  VALUE PLANE — plain JS, runs unprotected │  ←── the outside    ·
   ·   │  (what Node executes after stripping)     │      world (Part III)·
   ·   └───────────────────────────────────────────┘                     ·
   ·                                                                     ·
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** Part I filled the two planes and the trapdoor. Types are claims — written or inferred — and all of them die at the erasure line. Still open: how claims relate to each other (Part II), the two arrows on the right (Part III), and the frame (Part IV).

**You can now see double: any TS file separates, on sight, into a program and a set of claims about it.**

# Part II — The checker's logic

---

## Chapter 3 — it accepted an object of the wrong class

Relay needs its first shape: what a subscriber is. You write it, and then something unsettling happens:

```ts
interface Subscriber {
  url: string;
  secret: string;
}

class LegacyEndpoint {          // written years ago, knows nothing about Subscriber
  constructor(public url: string, public secret: string) {}
}

function register(s: Subscriber) { /* ... */ }

register(new LegacyEndpoint("https://a.example", "shh"));   // ✓ no error?!
```

`LegacyEndpoint` never mentions `Subscriber`. No `implements`, no inheritance, no relationship at all. In Java or C# this is a compile error. Here the checker waves it through.

> ✅ **Predict:** is this a bug in the checker, a hole in your understanding, or a design decision? If a design decision — forced by what?

### Shape is the only identity

It's forced — by JavaScript itself. Sixty years of JS code relates values **by shape**: `if (obj.url) fetch(obj.url)`. Nobody checks pedigrees; duck typing is the water the ecosystem swims in. A checker that used *names* as identity (nominal typing, the Java way) would reject virtually every working JavaScript program ever written. So TypeScript formalized the duck: a value fits a type **iff its shape fits** — right members, right types. Names are for humans.

> [!IMPORTANT]
> **Law 2 — Shape is the only identity the checker sees.** Two types with the same shape are the same type, whatever they're called and wherever they're declared.

### Types are sets — the symbol solvent

Now make the claim precise, because precision here dissolves half the symbol soup. **Every type is a set of values.** All of them:

| Notation | As a set |
|---|---|
| `string` | every possible string |
| `"delivery.failed"` | a set with exactly one element |
| `A \| B` | union — a value from A **or** B |
| `A & B` | intersection — a value that is **both** at once |
| `never` | the empty set — no value can exist here |
| `unknown` | the universal set — every value belongs |

And the operation the checker performs, thousands of times per keystroke, is exactly one thing: **the subset test**. "Can I use an X where a Y is expected?" means "is the set X inside the set Y?" `register(new LegacyEndpoint(...))` passed because the set of LegacyEndpoint-shaped values sits inside the set of Subscriber-shaped values. That's the whole machine.

> [!IMPORTANT]
> **Law 3 — Every type is a set of values, and assignability is the subset test.** When symbols blur, stop parsing syntax and start doing set arithmetic: `|` is or, `&` is and, `never` is empty, `unknown` is everything.

Two set-facts that read as riddles until this clicks:

- `{}` does **not** mean "empty object." As a shape-claim it demands *nothing* — so as a set it contains every value except `null`/`undefined`. `"hello"` assignable to `{}`? Yes. A classic review trap, solved by set-thinking in one move.
- `A & B` on two object shapes means "all members of both." But intersect two *incompatible primitives* — `string & number` — and you get `never`, the empty set. When `never` shows up unexpectedly in a hover, the checker is telling you *some intersection along the way was impossible.*

### The fence that looks like a contradiction

```ts
register({ url: "https://a.example", secret: "shh", retries: 3 });
//                                                  ~~~~~~~ error: unknown property!

const cfg = { url: "https://a.example", secret: "shh", retries: 3 };
register(cfg);                                              // ✓ fine?!
```

Same extra property; the literal errors, the variable doesn't. This fence is deliberate, and it's Chesterton-approved. By Law 2, extra properties are *fine* — a bigger shape is a subset of a smaller demand. But when you type an object literal **directly into** a spot expecting `Subscriber`, an extra key is almost certainly a typo (`retries` was supposed to go... where?). The checker can only be sure the object has no other users *at the moment of its creation* — so that's the only moment it applies the stricter "no unknown keys" check. Once the value has a name, it may legitimately serve many masters, and the check would fight Law 2. Weird behavior, load-bearing reason.

### Which do I reach for: `type` or `interface`?

Both declare shapes. The honest fork, force-phrased:

- Need a union, a tuple, or anything *computed* (Chapter 6)? → **`type`**. Interfaces can't express those.
- Need a shape that others can **extend from the outside** — merge more members in from another file (Chapter 10's augmentation)? → **`interface`**. That openness is its one superpower — and its one danger: two same-named interfaces silently merge; two same-named `type` aliases are a hard error.
- Neither? House style. Community default has drifted to `type`; follow the repo you're in.

> **Why not "interfaces are faster / more correct"?** You'll hear both. The checker treats identical shapes identically (Law 2); measurable compile-speed differences show up only at extreme scale. Choose on capability — computed vs open — not on folklore.

> ⚖️ **The trade.** Structural typing buys typing for every JS pattern that already exists — no ceremony, no pedigree. It costs *nominal distinctions*: when two same-shaped things are semantically different (`UserId` vs `OrderId`, both `string`), the checker cannot tell them apart, and Chapter 9 shows the workaround the ecosystem invented.

> ✅ **Predict.** Relay adds `type DeliveryState = "queued" | "sent" | "failed"`. A teammate writes:
>
> ```ts
> function advance(s: DeliveryState): DeliveryState { /* ... */ }
> advance("sent");            // (a) ?
> advance("SENT");            // (b) ?
> let st = "queued";
> advance(st);                // (c) ?
> ```
>
> Predict each of (a)–(c): pass or fail, and *why in set language*. Then open.
>
> <details><summary>Answer</summary>
>
> (a) ✓ — `"sent"` is a one-element set inside the three-element union.
> (b) ✗ — `"SENT"` is a different one-element set, outside it. Case matters; sets don't do fuzzy matching.
> (c) ✗ — and this is the Chapter-2 callback: `let st = "queued"` **widened** to `string`. The whole `string` set is not a subset of the three-element union, so the checker refuses — even though the runtime value would be fine. Fixes: `const st = "queued"` (stays literal) or an annotation `let st: DeliveryState`. If you got (c), Chapters 2 and 3 just composed in your head — that's the model working.
> </details>

---

## Chapter 4 — same variable, three different types

Relay's delivery attempts can fail, so results carry either data or an error. You write the JS you'd always write — and hover the same variable on three lines:

```ts
type Attempt =
  | { ok: true; status: number }
  | { ok: false; error: string };

function report(a: Attempt) {
  a;                    // hover: Attempt (the whole union)
  if (a.ok) {
    a;                  // hover: { ok: true; status: number }
    return a.status;
  }
  a;                    // hover: { ok: false; error: string }
  console.error(a.error);
}
```

One variable. Three hovers. The type is *moving*.

### The checker reads your ifs

This exists because unions without it are unusable. By Law 3, on a union you may only do what's valid for **every** member — which for `Attempt` is almost nothing. Some mechanism must let code *decide* which member it holds. JavaScript already had that mechanism: the runtime checks you've written your whole life — `typeof x === "string"`, `"error" in x`, `x instanceof Date`, `a.ok === true`. TypeScript's move was to make the checker **read your control flow** and shrink the set on each branch. A check the checker can see is called narrowing. You don't learn a new habit; the checker learned yours.

> [!IMPORTANT]
> **Law 4 — A variable's type is not fixed; it narrows with every check the checker can see.** A type is a function of *where you are standing in the flow*, not just of the declaration.

### One mechanism, four costumes

Real codebases dress this single mechanism four ways. Docs present them as four features; they are one concept — *a runtime check the checker watches* — with different triggers:

| Costume | Looks like | The runtime check | Needs an `if`? |
|---|---|---|---|
| built-in guards | `typeof x === "string"`, `x instanceof Y`, `"k" in x` | JS operators the checker knows natively | yes |
| the tag switch | `switch (a.kind)` on a shared literal field | `===` on the tag; checker narrows the *whole object* per case | yes |
| type predicate | `function isOk(a): a is Ok` | your function returns boolean; the annotation tells the checker what `true` proves | yes |
| assertion function | `function assertOk(a): asserts a is Ok` | your function **throws** on failure; surviving the call *is* the proof — no branch needed | no |

The tag switch deserves its name spoken once — a union whose members share a literal field (`kind`, `ok`, `type`) is a **discriminated union** — because it is the single most load-bearing pattern in production TypeScript: model states as a tagged union, switch on the tag, and the checker does your case analysis, including telling you when a new variant isn't handled.

> **Why not just cast after checking?** (`a as OkAttempt` after your own `if`) — because a cast is a *promise* (Chapter 8) and narrowing is a *proof*. The cast stays "correct" even when someone renames the tag and your check silently stops matching; the predicate version errors at the source. Choose the costume by need: reusable boolean check → predicate; invariant-that-throws → assertion function; closed set of variants → tag switch; one-off local check → built-ins.

### The gotcha: the checker's sight is local

```ts
const i = attempts.findIndex(a => a.ok);
if (i !== -1) {
  attempts[i];     // still possibly undefined?! (under noUncheckedIndexedAccess)
}
```

You *know* `i` is valid — you just checked. But the checker tracks types, not the arithmetic relationship between `i` and the array's length; that proof is beyond its budget. Where its sight ends, you either restructure so the fact is visible (`const found = attempts.find(...)` then `if (found)`) — or you promise (Chapter 8). Learn the feeling of this boundary: **"but I just checked!" almost always means the check happened where the checker couldn't see it.**

> 🔑 **Analogy:** narrowing is a security guard walking behind you through the building, updating your badge at every checkpoint you pass. *Where it breaks:* the guard only honors checkpoints on *this* corridor — facts established around a corner (in another statement's arithmetic, another function without a predicate) don't transfer. The badge resets.

> ⚖️ **The trade.** Narrowing buys dynamic-feeling code that is statically proven — zero casts in honest code. It costs *place-dependence*: reading a variable now requires knowing where in the flow you stand (hover answers per-position), and the checker's local-only sight produces boundary moments you must recognize rather than fight.

> ✅ **Predict.** Relay adds a third variant: `{ ok: false; retryable: true; error: string }`. A teammate's `switch (a.ok)` handles `true` and `false`. Question: does the checker flag anything? And what does `a` hover as inside the `false` case? Commit.
>
> <details><summary>Answer</summary>
>
> No flag on the switch — both `false` variants land in the `false` case, and `a` hovers as the **union of the two failure shapes**: `{ ok: false; error: string } | { ok: false; retryable: true; error: string }`. `a.error` is safe (both members have it); `a.retryable` is an error (only one member has it). The lesson: `ok` stopped being a *discriminant* the moment two members shared a value for it — to re-split, you need a second check (`"retryable" in a`) or a real tag (`kind: "failed" | "retryable"`). Tags must discriminate, or they're just fields.
> </details>

> 🧭 **Field trip.** Find a `switch` or `if/else` chain over a tagged object in your repo. Hover the subject inside two different branches and watch the set shrink. Then find one place the code *casts* right after a manual check — that's a promise doing a proof's job.

---

## Chapter 5 — typing this helper with any lost the plot

Relay needs a helper: take a delivery result, apply a transform, hand back the transformed thing. You reach for the types you know:

```ts
function mapResult(r: any, fn: (x: any) => any): any {
  return fn(r);
}

const upper = mapResult(fetchResult, s => s.toUpperCase());
upper;   // hover: any — the checker has left the building
```

It runs. But hover `upper`: `any`. Ask for `upper.length`, `upper.foo.bar.baz` — the checker agrees to everything now. By typing the helper with `any` you didn't *weaken* the contract; you severed it. What comes out has no recorded relationship to what went in.

> ✅ **Predict:** the fix must keep one fact alive across the call — *what the output shape is depends on what the input shape was.* What would that even look like as a type? Sketch it mentally before reading.

### A contract with a hole in it

The union can't save you (`string | number` in, `string | number` out — output no longer tied to *which* input). Writing one helper per type duplicates code. What's needed is a contract with a **hole**: "for whatever type you hand me — call it `T` — I return a `T`-derived thing." That hole is a **type parameter**, and it is nothing more exotic than a function argument that happens to be a type:

```ts
function mapResult<In, Out>(r: In, fn: (x: In) => Out): Out {
  return fn(r);
}
const upper = mapResult(fetchResult, s => s.toUpperCase());
upper;   // hover: string — the thread survived
```

`<In, Out>` declares the holes; each **call site** fills them — and you almost never fill them by hand. The checker *infers* them from the arguments (Chapter 2's machinery, reused one level up): `fetchResult` is a `string`, so `In = string`; the callback returns `string`, so `Out = string`. Generics are read **at the call**, not at the declaration.

That's the reading skill for every generic you'll ever meet, and it's mechanical:

1. Find the type parameters in `<...>`.
2. Go to the call site you care about.
3. Resolve each parameter from the arguments, exactly as the checker would.
4. Substitute. The scary signature collapses into a concrete one.

A signature like `deliver<E extends RelayEvent>(event: E, targets: ReadonlyArray<Subscriber<E["kind"]>>)` from Chapter 1 stops being noise: at a call with a `PaymentEvent`, read it as `deliver(event: PaymentEvent, targets: ReadonlyArray<Subscriber<"payment">>)`. Generic types don't have a meaning in the abstract; they have a meaning **per call**.

### `extends` here does not mean what it means in classes

`<E extends RelayEvent>` is a **constraint**: "any `E` whose set fits inside `RelayEvent`" (Law 3 again — it's the subset test, spelled `extends`). It is not inheritance; no class hierarchy is implied. TypeScript overloaded the keyword, and re-reading constraint-`extends` as "is assignable to" will save you real confusion in Chapter 6, where the same keyword appears in a third costume.

> [!WARNING]
> **You probably believe: "TS generics are like Java/C# generics."** False in the way that bites: Java generics exist at runtime (reified); TypeScript's are claims on the type plane and **erase like everything else** (Law 1). `new T()`, `x instanceof T`, "which `T` was this list at runtime?" — none of it can exist. The moment it breaks: you write `instanceof T` and the checker refuses; there is nothing for the runtime to inspect. If you need runtime knowledge of a type, you must carry a *value* that encodes it (a tag — Chapter 4; or a schema — Chapter 9).

One honest wart, so it never gaslights you: the checker deliberately under-enforces one corner of generics — *method* parameters compare **bivariantly** (looser than sound) so that everyday types like `Array<T>` stay usable. The cost: certain callback mismatches slip through even under full `strict`. You'll meet the error message that guards the sound corner — `"T could be instantiated with a different subtype"` — when you write generic code that *returns* constrained values; it means "your code promised any-subtype-whatsoever and delivered one specific one." The reference carries the variance table; as a reader you need only the smell: **generic errors about "some other subtype" are the checker protecting callers you haven't imagined.**

> ⚖️ **The trade.** Generics buy one contract for infinitely many shapes with the input-output thread intact. They cost the single biggest reading hurdle in the language — types that are unresolved until a call site — and error messages quantified over hypothetical types. The call-site resolution ritual is the antidote to both.

> ✅ **Predict.** Without running it — what does hover say for `first` and `picked`?
>
> ```ts
> function firstOf<T>(xs: readonly T[]): T | undefined { return xs[0]; }
> const first = firstOf(["queued", "sent"] as const);
>
> function pick<T, K extends keyof T>(obj: T, key: K): T[K] { return obj[key]; }
> const picked = pick({ url: "https://a.example", retries: 3 }, "retries");
> ```
>
> <details><summary>Answer</summary>
>
> `first: "queued" | "sent" | undefined` — the `as const` array is a set of two literals, so `T` resolves to their union (Chapter 2's widening, suppressed; Chapter 3's sets, composed).
> `picked: number` — resolve like the checker: `T = { url: string; retries: number }`, `K` is constrained to `keyof T` (`"url" | "retries"`) and infers as the literal `"retries"`, so `T[K]` — a *lookup on the type plane*, mirroring `obj[key]` below — is `number`. You just read `keyof` and indexed access cold, which means Chapter 6 has already started.
> </details>

---

## Chapter 6 — the hover is a wall of gibberish

Relay's registry maps event kinds to handlers. Somewhere a teammate (or a library) wrote machinery, and now a hover you needed shows this:

```ts
type HandlerMap<E extends { kind: string }> = {
  [K in E["kind"] as `on${Capitalize<K>}`]:
    (e: Extract<E, { kind: K }>) => Promise<void>
};
// hover on a value of HandlerMap<RelayEvent>:
// { onPayment: (e: Extract<RelayEvent, { kind: "payment" }>) => Promise<void>; onRefund: ... }
```

This is the exact wall that sends people back to JavaScript. Here is the reframe that turns it from noise into something you can *execute*:

### There is a second programming language in here — and you already know it

Look again at the pieces. `X extends Y ? A : B` — a ternary. `infer` — a capture group. `[K in keyof T]` — a `.map()` over keys. `` `on${Capitalize<K>}` `` — template string interpolation. **The type plane contains a tiny, pure, functional language** — branching, iteration, pattern-capture, string-building — that the *checker executes at compile time*, over sets instead of values.

It exists because of the CONTRACT force at full strength: JavaScript code computes shapes at runtime — pick/omit helpers, event-name conventions (`"on" + name`), ORMs building result rows — so a contract language for JS had to compute shapes at compile time or go silent exactly where the bugs live. Before mapped types existed, teams hand-wrote every derived interface (`User`, `UserUpdate`, `UserPreview`…) and they **drifted apart** — the workaround's failure is the feature's parent.

| Type-plane construct | It is just… | Value-plane twin |
|---|---|---|
| `T extends U ? A : B` | if/else | `cond ? a : b` |
| `infer X` | capture and name a matched piece | destructuring / regex group |
| `{ [K in keyof T]: F<T[K]> }` | transform every entry | `.map()` / `Object.fromEntries` |
| `` `on${K}` `` | build strings | template literals |
| `as` clause in a mapped type | rename/filter keys mid-loop | returning a new key in the map |
| a union hitting a conditional | the conditional runs **per member**, results union'd | `.map()` over an array |

That last row (distribution) is the one true surprise — conditionals auto-fan-out over unions. It's why `Extract<E, { kind: K }>` works: it tests *each member* of `E` against the shape and keeps the ones that fit.

And the **utility types** you meet everywhere — `Partial`, `Pick`, `Omit`, `Record`, `Exclude`, `ReturnType`, `Awaited` — are not compiler magic. They are the **standard library of this little language**, each a one-liner you could write:

```ts
type Partial<T> = { [K in keyof T]?: T[K] };            // map, adding "optional"
type Exclude<T, U> = T extends U ? never : T;           // filter, via distribution
```

> [!IMPORTANT]
> **Law 5 — Types can be computed, and the checker is the computer.** A hover shows the *result* of a type-level program — or, when the checker declines to expand it, the program's *source*. Either way, you are allowed to run it by hand.

### The skill: evaluate by hand

Exactly like tracing a `reduce`, and worth doing slowly twice in your life:

`HandlerMap<RelayEvent>` where `RelayEvent = { kind: "payment"; amount: number } | { kind: "refund"; ref: string }`:

1. `E["kind"]` → lookup on each member → `"payment" | "refund"`.
2. Mapped type iterates: `K = "payment"`, then `K = "refund"`.
3. Key clause `` `on${Capitalize<K>}` `` → `onPayment`, `onRefund`.
4. Value clause `Extract<E, { kind: K }>` → distribution keeps the matching member → for `K = "payment"`: `{ kind: "payment"; amount: number }`.
5. Result: `{ onPayment: (e: { kind: "payment"; amount: number }) => Promise<void>; onRefund: ... }`.

The wall was a five-step program. You will never *write* most of these — but in strange codebases you constantly **read** them, and now they run in your head. (The community's `Prettify<T>` helper — `{ [K in keyof T]: T[K] } & {}` — exists purely to force the checker to *show* results instead of sources in hovers. Its popularity tells you everyone shares your pain.)

> **Why not "just write the shapes by hand"?** Because hand-written derived shapes drift — the pre-mapped-types world proved it. The computed type is a single source of truth: change `RelayEvent`, and every handler name and parameter updates or errors. You pay reading-complexity to buy *impossible-to-forget consistency*. In your own code, pay it only at that trade's price: compute types when drift is the enemy; write them plainly when it isn't.

> ⚖️ **The trade.** The type-level language buys shapes that follow your data automatically. It costs a second paradigm on the page, hover walls, checker CPU — and a temptation (resist it) to show off. Hyper-typed code optimizes for the writer's satisfaction and the reader's suffering.

> ✅ **Predict.** Evaluate by hand, then check:
>
> ```ts
> type Statuses = "queued" | "sent" | "failed";
> type A = Exclude<Statuses, "failed">;
> type B = { [K in A as `is${Capitalize<K>}`]: () => boolean };
> ```
>
> <details><summary>Answer</summary>
>
> `A`: `Exclude` distributes — `"queued"` vs `"failed"`? keep. `"sent"`? keep. `"failed"`? `never` (dropped from a union). → `"queued" | "sent"`.
> `B`: map over `A`, rename keys → `{ isQueued: () => boolean; isSent: () => boolean }`.
> If you got both, the wall is down: you just executed a type-level program without the checker's help.
> </details>

> 🧭 **Field trip.** In your repo, find the ugliest hover you can (a utility-type sandwich from a library is ideal). Evaluate one layer of it by hand — just the outermost construct. One layer is usually all the un-blurring a real task needs.

---

## Chapter 7 — forty lines of error for a one-line bug

You wire a handler into Relay's registry and the checker detonates:

```
Type '(e: { kind: "payment"; amount: string }) => Promise<void>' is not assignable to
type '(e: Extract<RelayEvent, { kind: "payment" }>) => Promise<void>'.
  Types of parameters 'e' and 'e' are incompatible.
    Type '{ kind: "payment"; amount: number }' is not assignable to
    type '{ kind: "payment"; amount: string }'.
      Types of property 'amount' are incompatible.
        Type 'number' is not assignable to type 'string'.
```

Multiply this by a generics-heavy library and you get the forty-line versions that made you close the laptop. Here's the reframe: this is not an error *message*. It is a **proof transcript**.

### The checker shows its work

Every error is one failed subset test (Law 3). But your types are structured, so the checker explains structurally: the outermost claim that failed, then the part of it that failed, then the part of *that* — each line answering "why?" about the line above, until it reaches the atom where the sets actually separate. The shape of the error mirrors the shape of your types. It reads top-down like bureaucracy and **bottom-up like a diagnosis**:

> `number` is not assignable to `string` — *that's the disease.* Property `amount` — *that's the organ.* Everything above — *that's the anatomy lesson you didn't need.*

> [!IMPORTANT]
> **Law 6 — An error is a failed subset proof, reported inside-out: read it from the bottom.** The last line names the actual disagreement; each line above only tells you where it's embedded.

The ritual, for any wall of any length:

1. **Bottom line first** — the atomic mismatch (`number` ↛ `string`).
2. **One line up at a time** until a name you own appears — that's *your* fix site (`amount`).
3. **Ignore the rest.** It located the mismatch inside larger types; it has done its job.

Two named monsters, so they never surprise you again:

- **`TS2322 "X is not assignable to Y"` novels** — the standard proof transcript above. Long ≠ deep: length measures your types' nesting, not your mistake's size.
- **`TS2589 "Type instantiation is excessively deep and possibly infinite"`** — different beast: no failed subset, but a type-level *program* (Chapter 6) that exceeded the checker's recursion budget. Real sightings: deeply-joined query builders, 45-namespace i18n configs, selector chains. The fix is never "read harder" — it's *shrink the program*: annotate an intermediate type to cut the computation into steps, or simplify the generic soup. When the machine says "I gave up computing," help it compute less.
- The Chapter-5 riddle — **`"...could be instantiated with a different subtype"`** — translated once more: *your generic code treats `T` as one specific type, but callers may choose any subtype; the checker is defending callers you haven't met.*

> 🔑 **Analogy:** a TS error is a failed `assertEqual` on nested data in a test runner — the diff drills into the structure and the leaf is what actually differs. *Where it breaks:* a test diff compares two values that both exist; the checker compares a value against a **claim**, so one side of the "diff" may be a promise someone made (`as`, a `.d.ts`) rather than anything real. When the bottom line looks impossible, suspect the claim, not the value — that's Part III's door, and you're now standing at it.

> ⚖️ **The trade.** Structural errors buy you *complete* diagnoses — the checker never says just "no" — at the cost of volume that punishes anyone reading top-down. The bottom-up ritual converts the cost into the benefit. (Tooling that pretty-prints or translates errors exists and helps; it's catalogued in the reference. The ritual works bare.)

> ✅ **Predict.** A teammate's edit produces a 30-line wall ending with:
>
> ```
>   Type 'string | undefined' is not assignable to type 'string'.
>     Type 'undefined' is not assignable to type 'string'.
> ```
>
> Somewhere mid-wall: `Types of property 'secret' are incompatible.` Without seeing any code: what happened, and name two fixes that are *proofs* and one that is a *promise*.
>
> <details><summary>Answer</summary>
>
> Some `Subscriber.secret` became optional (or comes from a lookup that can miss — Chapter 4's `noUncheckedIndexedAccess` smell), and it flows into a spot demanding a definite `string`. Proof-fixes: narrow before use (`if (s.secret) …`) or restructure so absence is impossible (provide a default at construction: `secret: input.secret ?? generateSecret()`). Promise-fix: `s.secret!` — legal, erased at build, and a runtime detonation if the absence ever really happens. You have now pre-read Chapter 8.
> </details>

---

### The map after Part II

```
        HOUSE RULES (tsconfig)  ····· Part IV ·····························
   ┌─────────────────────────────────────────────────────────────────────┐
   ·                                                                     ·
   ·   TYPE PLANE — claims about values                                  ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  claims: annotations + INFERENCE          │  ←── promises       ·
   ·   │  claims are SETS; check = subset test     │      (Part III)     ·
   ·   │  claims MOVE per branch (narrowing)       │                     ·
   ·   │  claims can have HOLES (generics @ calls) │                     ·
   ·   │  claims can be COMPUTED (a tiny language) │                     ·
   ·   │  failures print PROOFS (read bottom-up)   │                     ·
   ·   └──────────────────┬────────────────────────┘                     ·
   ·                      ▼ ERASURE — one-way, total (Law 1)             ·
   ·   ┌───────────────────────────────────────────┐                     ·
   ·   │  VALUE PLANE — plain JS, runs unprotected │  ←── the outside    ·
   ·   └───────────────────────────────────────────┘      world (Part III)·
   ·                                                                     ·
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** the type plane is now a working machine — sets, flow, holes, computation, proofs. Everything so far was **proven** territory: the checker derived it all from code it read. The two arrows on the right are still open, and they are both about the other word in the master question: *says who?*

**You can now predict the checker: what it accepts, what it infers, where a type narrows, how a generic resolves, and what an error wall is actually saying.**

# Part III — Promises

---

## Chapter 8 — it compiled. It crashed.

Relay's config loads at startup. The checker approved every line of this; production disagreed:

```ts
const raw = JSON.parse(readFileSync("relay.json", "utf8"));   // hover raw: any
const cfg = raw as RelayConfig;                                // "trust me"
const port = cfg.server.port;                                  // 💥 TypeError:
                                                               // cannot read 'port' of undefined
```

Nothing in Part II explains this — because everything in Part II was **proven**. This crash came from the other category.

### Proven vs promised — the audit that explains every "impossible" bug

The checker's sight has hard limits: it cannot see what `JSON.parse` will return, what a migration-era module contains, where its own analysis gives up (Chapter 4's boundary). At every such limit the language offers you a deal: *proceed anyway, on your word.* Every one of these is a **promise** — a claim injected into the type plane with zero proof behind it and (Law 1) zero runtime backing:

| The promise | What you're claiming | When it lies, where it fails |
|---|---|---|
| `x as T` | "this value is a `T`" | not here — wherever the value is *used* as `T`, arbitrarily far away |
| `x!` | "this is not null/undefined" | at the property access that finally hits the null |
| `any` | "stop checking this — and everything it touches" | anywhere downstream, silently |
| `declare` / a `.d.ts` | "a thing with this shape exists at runtime" (Chapter 10) | wherever the described thing differs from the description |

> [!IMPORTANT]
> **Law 7 — Whatever the checker doesn't know, it takes on your word — and a false word fails far from where it was given.** The crash site and the lie site are different lines, often different files. Debugging "impossible" runtime errors in TypeScript *is* the hunt for the promise that lied.

`any` deserves its own sentence, because it doesn't just skip one check — it **spreads**. Any value that touches an `any` becomes `any`; a single untyped import can silently unpurify every module downstream. Hover the chain and watch the contagion. That is why the safer twin exists: **`unknown`** is "I don't know what this is" *with the checking kept on* — everything is assignable to it, but it is assignable to nothing until you narrow it (Chapter 4's machinery, at last given its true job). The discipline in one line: **`any` says "don't ask questions"; `unknown` says "ask before use."**

### The one that checks: `satisfies`

One keyword sits in this family's clothing but is not a promise. The problem it solves is real: annotate a config and you *widen* it (lose the literals Chapter 2 taught you to keep); cast it and you *lie*. `satisfies` is the third option — **check the value against a type, change nothing**:

```ts
const cfg = {
  mode: "retry",
  server: { port: 8080 },
} satisfies RelayConfig;
// checked against RelayConfig NOW — and cfg.mode still hovers as "retry", not string
```

And unlike a cast, it *keeps* checking: refactor `RelayConfig` and the `satisfies` errors on the spot, while an `as` would have silently kept lying. That silent rot — casts that were true when written and false after the third refactor — is precisely the failure that got `satisfies` added to the language.

**The fork, force-phrased.** Need to *widen* deliberately? — annotation. Need to *verify without changing anything*? — `satisfies`. Need to *override the checker* and accept the risk? — `as`, ideally with a comment saying why you know better. About to write `as`? Try `satisfies` first. About to write `any`? Write `unknown` and feel where it hurts — the pain is the location of the missing proof.

> **Why not "any is faster to write"?** It is — and it's a loan. The contagion means the price is paid by other files, later, with interest, and the debtor is whoever debugs the far-away crash. `unknown` costs one narrowing check *at the site that actually knows*; that's the whole bill.

> 🔑 **Analogy:** promises are cash advances against the checker's ledger — instant liquidity, nothing verified, and the ledger *records your claim as fact*. *Where it breaks:* a bank eventually reconciles; the checker never does. A false entry stays trusted forever — until the runtime, which never read the ledger, hits the real value. Reconciliation in this world is Chapter 9's job.

> ⚖️ **The trade.** Escape hatches buy gradual adoption and an exit where the checker is provably wrong or blind. They cost silent detonation sites plus an audit burden on every reader after you. A codebase's *promise density* is the honest measure of how much its types can be trusted.

> ✅ **Predict.** Five lines, all of which compile. Which can crash at runtime, and — the Law-7 question — *where does each detonate*?
>
> ```ts
> 1. const s = sub as unknown as Subscriber;
> 2. const t = subs.find(x => x.active)!;
> 3. const n: number = raw.retries ?? 3;        // raw: any
> 4. const k = cfg satisfies RelayConfig;
> 5. const u: unknown = JSON.parse(body);
> ```
>
> <details><summary>Answer</summary>
>
> **1** — the double-cast launders *anything* into `Subscriber`; detonates wherever `s.url`/`s.secret` is used, any file, any time. **2** — `!` on a `find` that can miss; detonates at the first property access on `t`. **3** — `raw.retries` is `any`, so even a wrong-typed value (a string!) flows into `n`; detonates wherever `n` is used as a number — or never, corrupting data silently (the worst case). **4** — cannot crash *from typing*: `satisfies` checked the literal at compile time and changed nothing. **5** — cannot crash *here*: `unknown` forces every user of `u` to narrow first; the danger was pushed to the checker's attention rather than past it.
> Score yourself on the "where": naming the detonation *site* is the skill; "somewhere later" is the disease.
> </details>

> 🧭 **Field trip.** Run the promise audit on one file of your repo: `grep` it for ` as `, `!`, `: any`, `declare`. Each hit, ask *what's being claimed, and what proof exists elsewhere?* You now know this file's real trust level — independent of how green the checker says it is.

---

## Chapter 9 — the type said User; the wire said otherwise

Relay's server accepts events over HTTP. The handler is fully typed, the checker is content, and it fails in the first week:

```ts
app.post("/events", (req) => {
  const event = req.body as RelayEvent;       // the promise
  route(event.kind.toLowerCase());            // 💥 cannot read 'toLowerCase' of undefined
});
```

A partner sent `{ type: "payment" }` instead of `{ kind: "payment" }`. Every type in your program was consistent — and every type in your program was *about your program*. The wire is not your program.

### The edge of the map

This is Law 1's final consequence, worth stating as its own law because production bugs concentrate here. The checker verifies **the inside**: code it can read, types it can derive. Data that enters at runtime — HTTP bodies, file contents, env vars, database rows, `postMessage` payloads — arrives *after* the types are deleted. There is no boundary the checker can guard for you, because at the boundary the guard has already been erased.

> [!IMPORTANT]
> **Law 8 — Everything beyond the program's edge is untyped until proven.** An annotation on inbound data is a costume on a stranger. The edge is exactly where a *runtime* check must exist — because it's exactly where the compile-time one cannot.

So the fix is the one thing TypeScript can never do itself (ERASURE forbids it): **check at runtime, at the edge, once** — and let the checker take over from there. The ecosystem's name for the pattern is *parse, don't validate*: don't scatter defensive `if`s through the program; parse the stranger into a proven shape at the door, then everything inside stays Part-II territory.

```ts
const event: unknown = req.body;              // honest arrival type (Ch. 8)
const parsed = RelayEventSchema.parse(event); // runtime check — throws on garbage
route(parsed.kind.toLowerCase());             // parsed: RelayEvent, PROVEN from here on
```

Libraries like zod exist to make that one line ergonomic: you define the schema as a *value* (which survives the build — Law 1 satisfied), and the library derives the static type from it, so the runtime check and the compile-time type can never drift apart. (Which library, and the current field, is reference material; the pattern is the evergreen part.) Notice what this really is: **a type guard you bought instead of wrote** — Chapter 4's narrowing machinery, scaled to whole payloads.

### The other hole in shape-identity: brands

Same force, second front. Structural typing (Law 2) cannot distinguish two same-shaped values that *mean* different things:

```ts
function cancel(deliveryId: string, subscriberId: string) { /* ... */ }
cancel(subscriberId, deliveryId);   // ✓ compiles. Both are strings. Both are wrong.
```

The ecosystem's workaround is the **brand** — attach a phantom, type-plane-only marker so the sets stop overlapping:

```ts
type DeliveryId = string & { readonly __brand: "DeliveryId" };
type SubscriberId = string & { readonly __brand: "SubscriberId" };
cancel(subscriberId, deliveryId);   // ✗ now a type error
```

No runtime cost — `__brand` never exists (Law 1); values enter the branded type at one blessed site (a constructor function, or the schema parse above — the natural place to mint proven identities). It's a pattern, not a feature: TypeScript has no native nominal marker, and this twelve-character idiom is the entire state of the art.

One last honesty note, because it looks like a betrayal when you meet it: `Object.keys(event)` returns `string[]`, not the precise key union — *deliberately*. By Law 2, a value may always have **more** keys than its type demands (extra properties are subset-legal, Chapter 3); claiming the exact key list would be a lie the checker refuses to tell about itself. Where the checker chooses honesty over convenience, read it as a reminder: **the type is a floor, not a census.**

> **Why not "the backend is ours, it won't change"?** Because "ours" is a promise about *organizations*, not programs — deploys desynchronize, contractors change fields, queues replay old messages. The parse costs microseconds at the door. The `as` costs a Law-7 hunt at 2 a.m. This fork has a correct answer in a way most don't: data crossed a process boundary → parse it.

> ⚖️ **The trade.** Edge validation buys types that are *true*, not just consistent — the only place in the language where a type gains runtime force. It costs a dependency, runtime work at the door, and schema maintenance (mitigated by schema-first: one source, both planes).

> ✅ **Predict.** Relay reads `RELAY_MODE` from the environment: `const mode = process.env.RELAY_MODE as "live" | "test"`. Ops sets it to `"Live"` (capital L). Walk the failure: what does the checker believe, what happens at runtime, and what would the parse-don't-validate version do instead?
>
> <details><summary>Answer</summary>
>
> The checker believes `mode` is the two-element set `"live" | "test"` — the `as` promised it (Law 7). At runtime `mode` is `"Live"`, a value *outside the set the entire program was verified against*; every `if (mode === "live")` silently takes the wrong branch — no crash, just wrong behavior, the worst failure class. The parsed version narrows `process.env.RELAY_MODE` (an honest `string | undefined`) against the allowed set at startup and **fails loudly at boot** with a message naming the bad value — converting a silent production misbehavior into a deploy-time error. Envs are edges; Law 8 doesn't care how internal they feel.
> </details>

---

### The map after Part III

```
        HOUSE RULES (tsconfig)  ····· Part IV ·····························
   ┌─────────────────────────────────────────────────────────────────────┐
   ·                                                                     ·
   ·   TYPE PLANE — claims about values                                  ·
   ·   ┌───────────────────────────────────────────┐   PROMISES          ·
   ·   │  PROVEN: annotations · inference · sets · │ ←── as · ! · any ·  ·
   ·   │  narrowing · generics · computed types    │     declare/.d.ts   ·
   ·   │  (the Part-II machine)                    │   (Law 7: lies fail ·
   ·   └──────────────────┬────────────────────────┘    far from home)   ·
   ·                      ▼ ERASURE — one-way, total (Law 1)             ·
   ·   ┌───────────────────────────────────────────┐   THE EDGE          ·
   ·   │  VALUE PLANE — plain JS, runs unprotected │ ←── wire · env ·    ·
   ·   │  parse at the door → proven inside        │     files · DB      ·
   ·   └───────────────────────────────────────────┘   (Law 8: untyped   ·
   ·                                                    until proven)    ·
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** both right-side arrows are now labeled. Promises enter the *type* plane (claims without proof); edge data enters the *value* plane (values without claims). The two failure families of all TypeScript: a lie above the line, a stranger below it. Only the frame remains.

**You can now audit a codebase's honesty: separate its proofs from its promises, and check its edges for missing parses.**

---

# Part IV — Other people's code

---

## Chapter 10 — go-to-definition dumped me in a 3,000-line .d.ts

Relay finally imports the outside world:

```ts
import { createSigner } from "webhook-signer";   // a JS lib, types via @types
import { z } from "zod";                          // ships its own types
```

You cmd-click `createSigner` to see how it works — and land in `node_modules/@types/webhook-signer/index.d.ts`, three thousand lines of declarations, zero implementation. Where is the *code*? And when types "live far from the code," how do you ever find the truth?

### The world's code is JavaScript; the descriptions are aftermarket

Recall the parent: the type plane must **describe without touching** (ERASURE). Now apply it at ecosystem scale. Millions of packages are plain JavaScript; checked code has to consume them; nobody may rewrite them. The only possible mechanism is a file of *pure claims about code that lives elsewhere* — a **declaration file**, `.d.ts`. It is a header file: shapes, signatures, `declare` statements ("a thing with this name and shape exists at runtime" — the largest promise family in the language), and no program at all. That's why your jump found no code: **you navigated to the map, and the territory is in another file** — often another package.

Where the checker gets types for an import — the three sources, in the order it looks:

1. **Bundled**: the package ships its own `.d.ts` (modern norm; zod above). Map and territory versioned together.
2. **Aftermarket**: the `@types/*` package — community-written declarations from the DefinitelyTyped repo (the pre-TS-everywhere era's great workaround, still load-bearing for older libs). Map drawn by *third parties*, versioned separately — remember that.
3. **Yours**: a local `.d.ts` in the repo, for globals a script injects, assets, or the lib nobody typed.

> 🔎 **Shape? Says who?** — at package scale, *says who* now has a literal answer: **whoever wrote the `.d.ts`.** For bundled types, the library author. For `@types`, a volunteer who may never have run the version you installed. Every import is an act of trust in a specific document you can open and read.

### When the map is wrong

Because `@types` are promises (Law 7), they fail like promises: an upgraded library with stale `@types` produces "impossible" errors or — worse — approves calls the runtime rejects. The escalation ladder when a lib's types are wrong, cheapest first:

1. **Augment** — declaration files are *open*: `declare module "webhook-signer"` in your repo **merges** additional or corrected members into the existing description (the same merging superpower interfaces had in Chapter 3, doing honest work). Right when the gap is additive.
2. **Override** — vendor your own `.d.ts` for the module and point the checker at it. Right when the shipped map is plain wrong.
3. **Patch/fork** — patch the package or leave. Right when the lib is dead.

Never the fourth option — `as any` at every call site — which converts one wrong document into a hundred Law-7 detonation sites.

And the navigation fix for the chapter's opening pain: **declaration maps** (`.d.ts.map`). A library built with them gives your editor breadcrumbs from each claim back to the source line that produced it — go-to-definition tunnels *through* the map to the territory. When jumping still strands you in declarations: the lib shipped no maps (or a monorepo's are stale — Chapter 11); fall back to reading the `.d.ts` itself, which — after Part II — you can now actually do: it's nothing but shapes, generics, and computed types with no program attached.

> 🔑 **Analogy:** `node_modules` is a foreign city; each `.d.ts` is that district's street map. Bundled types are the city's official map; `@types` is a fan-made map sold separately; your local `.d.ts` is pencil on a napkin. *Where it breaks:* in a real city, a wrong map gets you lost — *you* notice. Here the map is the checker's **only** reality: a wrong map means confidently-approved wrong code, and nobody notices until the runtime walks into the wall. Auditing the map is on you.

> ⚖️ **The trade.** The declaration world buys a typed view of the entire untyped JavaScript universe. It costs a parallel file-universe to navigate, trust in documents strangers wrote, and version-drift between map and territory — the fragmented-pieces feeling you came in with, now with a mechanism, an order of lookup, and an escalation ladder.

> ✅ **Predict.** You cmd-click three imports in Relay. (a) `zod`'s `parse` lands in `node_modules/zod/lib/types.d.ts`. (b) `webhook-signer`'s `createSigner` lands in `node_modules/@types/webhook-signer/index.d.ts`. (c) your own `sdk` package's `deliver` lands in `packages/sdk/dist/deliver.d.ts` — but you wanted `src/deliver.ts`. For each: why did you land there, and what (if anything) gets you to real source?
>
> <details><summary>Answer</summary>
>
> (a) Bundled types, no declaration maps shipped — you're in the official map; the territory (`lib/types.js` or its TS source) isn't linked. Read the `.d.ts` — you have the skills.
> (b) Aftermarket: the lib ships no types at all; the checker's *only* knowledge is the fan map. There is no source link possible — the `.d.ts` **is** the checker's entire truth about that package. Audit it if behavior disagrees.
> (c) Your own workspace built with `declaration: true` but the editor resolved the *built output* instead of the source — the classic monorepo symptom: missing/stale `.d.ts.map`, or project wiring that points at `dist`. The fix lives in configuration, which is exactly Chapter 11.
> </details>

> 🧭 **Field trip.** In your repo, cmd-click one import from each source: a modern lib, an `@types`-backed one (check `package.json` devDependencies), and a workspace-internal one. Note where each lands. You've just fingerprinted your codebase's map quality.

---

## Chapter 11 — clean in that repo, red in this one

You copy a proven Relay utility — narrowing, parsing, the works — into another team's service, and the file lights up:

```
'raw.retries' is possibly 'undefined'.          // fine in Relay. Error here.
Cannot find module './events.js'.               // the import resolved in Relay!
```

Same file. Same TypeScript version, even. Different repo, different truth. Nothing in Parts I–III explains this — because this isn't about the language. It's about the **frame** that's been sitting quietly around the master map since page one.

### There is no such thing as plain TypeScript

The DIALECT force, finally on stage. JavaScript has no single home — browsers vs Node vs bundlers, CommonJS vs ES modules, a decade of code written under looser rules that still must compile. One checker serving *every* house can't hard-code one truth; each repo **declares its own dialect** in `tsconfig.json`, and the checker becomes a different judge under different declarations. The same code doesn't *mean* the same thing across repos — stricter houses have more `undefined`s in their types, different module rules resolve different files, different targets know different globals.

> 📌 **The reading ritual this forces: in any new codebase, read `tsconfig.json` before judging one line of code.** Not all of it — these are the meaning-changers:
>
> | Setting | What it changes about *meaning* |
> |---|---|
> | `strict` (family) | whether `null`/`undefined` live inside types at all, whether `any` may appear implicitly — the biggest single dialect line in the language |
> | `noUncheckedIndexedAccess` | whether `arr[i]` / `obj[k]` admits `undefined` (Chapter 4's trap; **not** included in `strict`) |
> | `module` / `moduleResolution` | which import specifiers resolve, and to which files — why `./events.js` works in one house and not another |
> | `target` / `lib` | which globals and methods the checker believes exist |
> | `paths` | import aliases — why `@relay/core` finds a folder you'd never guess |
> | `types` | which global type packages load automatically |
> | `verbatimModuleSyntax` | whether type-only imports must be *written* as `import type` (stricter erasure bookkeeping, Chapter 1's `import type`) |
> | `references` / `composite` | monorepo wiring: which sub-projects exist and build in what order |

That last row closes Chapter 10's cliffhanger. In a workspace, **project references** split one codebase into sub-projects that consume each other's *built declarations* (not sources) for speed — which is why go-to-definition can land in `dist/*.d.ts`, and why the fix is the reference wiring plus fresh `declarationMap` output, not harder clicking. When a monorepo's IDE navigation misbehaves, the cause is almost never the code: it's stale build output serving as the map.

> [!WARNING]
> **You probably believe: "TypeScript is one language."** In the sense that matters to a reader, false: it's one grammar under **per-house rules that change what code means**. The moment it breaks is exactly this chapter's opening — a proven file turning red in a new repo. Nothing about the file changed; the judge did. Diff the two tsconfigs and every "mystery" error resolves to a rule delta.

> ⚖️ **The trade.** Per-house dialects bought TypeScript its adoption — every era and runtime of JS could turn it on without rewriting the world (the strictness ratchet exists so old code keeps compiling while new code opts into more truth). The cost lands on *readers*: meaning is config-dependent, so a reader who skips the tsconfig is reading a different language than the checker is checking.

> ✅ **Predict.** The same line — `const t = subs[0].url` — under two houses. House A: `{ "strict": true }`. House B: `{ "strict": true, "noUncheckedIndexedAccess": true }`. What does each checker say, and which house's complaint is telling the runtime truth?
>
> <details><summary>Answer</summary>
>
> House A: clean — `subs[0]` is typed as `Subscriber`, full stop. House B: error — `subs[0]` is `Subscriber | undefined`; you must narrow before `.url`. House B is telling the truth: an empty `subs` makes `subs[0]` `undefined` at runtime in *both* houses — A's dialect simply chose not to model it (the flag isn't in `strict`, a deliberate adoption-cost decision). Same code, same runtime, different honesty. Dialect is not pedantry; it's how much of Law 8's world the house admits into its types.
> </details>

> 🧭 **Field trip.** Open your repo's `tsconfig.json` (and follow the `extends` chain if there is one — the real rules may live in a shared base). Answer three questions: is it `strict`? is `noUncheckedIndexedAccess` on? what's `moduleResolution`? You now know your house's honesty level — and what your green checkmarks are actually worth.

---

## Chapter 12 — this 2019 codebase breaks every law I learned

Your team inherits an older service — and its Relay-equivalent reads like a museum:

```ts
namespace Delivery {
  export enum Status { Queued, Sent, Failed }
  export class Endpoint {
    constructor(private url: string) {}
    @logged
    send(e: Delivery.Event): void { /* ... */ }
  }
}
/// <reference path="./events.ts" />
```

`enum` — a type-plane thing that *exists at runtime*? `namespace` — modules without imports? `private` that Chapter 1's stripping test says can't possibly enforce anything? Every law of this guide seems violated. It's not you, and it's not lawlessness — it's **geology**.

### The fossil record

The parent of all of it: **TypeScript (2012) is older than modern JavaScript (2015).** When TS shipped, JS had no modules, no classes-with-privacy, no enum-like anything. TypeScript filled those gaps *with runtime features of its own* — enums that compile to real objects, namespaces that compile to IIFE-wrapped globals, `private` as a checker-only courtesy, experimental decorators, `/// <reference>` as a pre-module include system. Then ES2015+ arrived and JavaScript filled the same gaps *natively*. TypeScript's versions were stranded: **fossils of the era when TS had to act, embedded in a language whose law is now "describe, never act."**

The living direction is unambiguous — the fossils are being actively walled off, not just deprecated in spirit: the official docs now steer enums toward plain `as const` objects; a compiler flag (`erasableSyntaxOnly`) exists to *ban* every runtime-emitting construct; and Node's native type-stripping simply **refuses to run them** — whitespace-deletion can't handle syntax that was secretly a code generator. TypeScript is shrinking toward its own Law 1: pure erasure, types-as-comments perfected. (Current flag names, migration mechanics, per-construct status: reference.)

What each fossil says, in modern terms:

| Fossil | It was… | The modern stratum says |
|---|---|---|
| `enum Status { Queued }` | named constants before `const` objects were ergonomic | `const Status = { Queued: "queued", … } as const` + a `typeof`-derived union — same safety, zero runtime emission, Law 1 restored |
| `namespace` / `/// <reference>` | modules before modules | ES `import`/`export` — the file *is* the namespace |
| `private x` | privacy before `#x` existed | `#x` for real runtime privacy; `private` survives as a checker-only convention (soft — Chapter 1 proved it strips away) |
| `@logged` (experimental) | decorators before the standard | standard decorators exist now; the two dialects configure differently and are **not** the same feature |
| `constructor(private url: string)` | field-declaration shorthand | spell the field out — parameter properties are quiet runtime codegen, banned with the other fossils |

**The reading skill this buys: you can date any TypeScript codebase on sight** — fossils in the syntax are strata in the rock. Namespaces and triple-slashes → early epoch. Enums and experimental decorators → middle. Pure-erasure syntax, `import type`, `satisfies` → modern. And dating a codebase tells you what *else* to expect: its dialect (Chapter 11), its promise density (Chapter 8), which docs-era its idioms come from.

**Etiquette follows geology.** In a legacy house, an enum in the diff is *the house style* — read it fluently (numeric enums even have a reverse value→name mapping at runtime; string enums don't; the reference has the table), don't churn it in unrelated PRs. In new code, prefer the erasure-clean forms and inherit no debate. The fork "enum vs `as const` union" has a modern answer, but *codebase coherence outranks personal modernity* — the same judgment you already apply to every other legacy pattern in engineering.

> **Why not "enums are the proper way — C# has them"?** Because the analogy runs backwards: C#'s enums belong to a language whose types are runtime-real. Here, an enum is the *one construct* that smuggles the type plane into the runtime — violating the law every other feature obeys, breaking whitespace-stripping, surprising bundlers. It isn't proper; it's grandfathered.

> ⚖️ **The trade.** The fossils bought TypeScript its early adoption — it *worked* in a module-less, class-less JS world. Their cost is permanent: a runtime-emission asterisk on Law 1, an extra dialect axis (Chapter 11), and a translation burden this chapter just paid down for you.

> ✅ **Predict.** Which of these four constructs from the museum file leave runtime JavaScript behind — and, for each that does, what breaks when someone tries to run the file under Node's whitespace-stripping? `namespace Delivery { … }` · `enum Status { … }` · `private url` · `/// <reference path="…" />`. Commit, then open.
>
> <details><summary>Answer</summary>
>
> `namespace` → **emits** (an IIFE and an object) → stripping refuses: deleting it would delete real behavior. `enum` → **emits** (a lookup object; numeric ones with a reverse mapping) → same refusal, same reason. `private` → checker-only, strips to nothing — the *keyword* vanishes, so at runtime the field is fully public (Chapter 1's proof). `/// <reference>` → a comment — strips harmlessly; it just stops meaning anything in a module world.
> Two fossils act, one is a courtesy, one is a pre-modern road sign. If you sorted them correctly, you can now read any stratum of any TS codebase without a law of this guide breaking.
> </details>

---

### The map after Part IV — complete

```
        HOUSE RULES (tsconfig) — dialect: strict? · modules? · monorepo refs?
   ┌─────────────────────────────────────────────────────────────────────┐
   │            (read the frame FIRST — it changes every meaning)        │
   │   TYPE PLANE — claims about values                                  │
   │   ┌───────────────────────────────────────────┐   PROMISES          │
   │   │  PROVEN: annotations · inference · sets · │ ←── as · ! · any ·  │
   │   │  narrowing · generics · computed types ·  │     declare/.d.ts   │
   │   │  errors = proofs (bottom-up)              │     (@types = maps  │
   │   │  + .d.ts: claims about code elsewhere     │      strangers drew)│
   │   └──────────────────┬────────────────────────┘                     │
   │        FOSSILS ⚠ enum·namespace·param-props   │                     │
   │        (the one leak in the trapdoor)          ▼                    │
   │                  ERASURE — one-way, total (Law 1)                   │
   │   ┌───────────────────────────────────────────┐   THE EDGE          │
   │   │  VALUE PLANE — plain JS, runs unprotected │ ←── wire · env ·    │
   │   │  parse at the door → proven inside        │     files · DB      │
   │   └───────────────────────────────────────────┘                     │
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** the frame is now labeled — house rules are read *first*, because they change every meaning inside. The `.d.ts` world joined the type plane (claims about code that lives elsewhere; some maps drawn by strangers). The fossils sit at the trapdoor as the one historical leak in erasure. This is the whole language on one picture.

**You can now walk into any TypeScript repo — read its dialect, trace its types to their sources, separate its proofs from its promises, date its strata, and contribute changes the checker accepts because you gave it knowledge, not lies.**

# Closing

---

## The architecture clinics

Three synthesis problems. Architect each **fully** — name the constructs and the trades — before opening the resolution. This is the only synthesis-scale practice in the guide; give it real minutes.

### Clinic 1 — type Relay's plugin layer

Requirements: third-party plugins register event handlers; plugin events are namespaced (`"plugin:<name>:<event>"`); handler results are success-or-failure with data; plugin configs are literal objects the SDK must verify **without** widening (plugins read their own literals back); plugins receive payloads from *outside* the process.

<details><summary>Resolution</summary>

| Requirement | Construct | Why, in trade language |
|---|---|---|
| register handlers generically | `registerPlugin<E extends PluginEvent>(...)` | output (dispatch) must remember input (the plugin's event types) — the only job generics do (Ch. 5) |
| namespaced event names | template-literal type `` `plugin:${Name}:${Event}` `` + a mapped type deriving the handler map | names are *computed from* data; hand-written maps drift (Ch. 6) |
| success-or-failure results | discriminated union `{ ok: true; … } | { ok: false; … }` + tag switch | closed variant set; the checker does the case analysis (Ch. 4) |
| verify configs, keep literals | `satisfies PluginConfig` | annotation widens, `as` lies; only `satisfies` checks-and-keeps (Ch. 8) |
| outside payloads | `unknown` at arrival + schema parse at the door | Law 8: the edge is where compile-time checking cannot exist (Ch. 9) |

The composed shape — generic registration over a computed handler map, tagged results inside, parsed edges outside — *is* the master map with plugin nouns.
</details>

### Clinic 2 — rescue a broken dependency

Situation: `webhook-signer@4` shipped; its `@types/webhook-signer` is stuck at v3. Your repo is `strict`. Three call sites now error; one *doesn't* error but crashes at runtime (a v4 argument reorder the stale types still bless). Upstream PR is open but unmerged. Constraints: CI must stay green and honest; teammates on the same repo; you may not fork.

<details><summary>Resolution</summary>

Escalation ladder (Ch. 10), applied: the gap is *wrong*, not additive — so plain augmentation can't fix the reordered signature (merging adds, it doesn't replace). Correct move: **override** — vendor a minimal local `.d.ts` for just the broken module surface, matching v4's real behavior (read the lib's source once to *prove* the shapes — Ch. 10's "you can read a .d.ts now"), and load it via the house's `types`/`paths` wiring (Ch. 11). The runtime-crash site gets a regression test — types were the thing that lied here, so a test is the proof that outlives the promise (Law 7). Explicitly rejected: `as any` at call sites (converts one wrong document into N detonation sites); waiting for upstream (unbounded); patching `node_modules` directly (invisible to teammates — violates the shared-house constraint). When upstream merges, delete the override — it's a *dated promise*, so leave a comment with the PR link: promises need expiry audits.
</details>

### Clinic 3 — the audit (the finale)

You're handed one dense file from a codebase you've never seen. Produce the **master-question report**: for each value that matters — *Shape? Says who?* — classify every claim as proven or promised, name each promise's owner, and list what can actually crash at runtime.

```ts
/// <reference types="node" />
import { verify } from "sig-lib";                      // @types/sig-lib
import type { Event } from "@relay/core";

export function ingest(raw: any, keys: string[]) {
  const evt = JSON.parse(raw) as Event;
  const key = keys[0]!;
  if (!verify(evt.payload, key)) throw new Error("bad sig");
  return { ...evt, receivedAt: Date.now() } satisfies Event & { receivedAt: number };
}
```

<details><summary>Resolution</summary>

Line by line, says-who:

- `raw: any` — **promise** (caller's). Contagion starts here (Ch. 8); everything derived from `raw` is unchecked.
- `JSON.parse(raw) as Event` — **double promise**: parse returns whatever the string held (edge! Law 8), and the `as` costumes it as `Event` with zero proof. This is the file's primary detonation source; every `evt.` access downstream inherits it.
- `keys[0]!` — **promise**: under `noUncheckedIndexedAccess` the checker said `string | undefined`; the `!` overrode it. Empty `keys` → crash at `verify(...)`, not at the `!` (Law 7: far from home). Check the house rules (Ch. 11) to know whether the checker even flagged it.
- `verify(evt.payload, key)` — shape of `verify` is a **promise by a stranger** (`@types/sig-lib`, aftermarket map — Ch. 10). If its signature drifted from the installed lib, this call is blessed-but-wrong.
- `import type { Event }` — proven-by-import *if* `@relay/core` bundles its own types; the `import type` guarantees full erasure (Ch. 1).
- `satisfies Event & { receivedAt: number }` — the file's one **check**: the literal is verified against the intersection without widening (Ch. 8). But note what it checks: the *spread of an unproven `evt`* — `satisfies` validates the claim structure, and the structure's leaves were promised, not proven. A check built on a promise is still a promise.
- `/// <reference types="node" />` — a fossil road-sign (Ch. 12) doing tsconfig's job; dates the file or its template.

**Crash list:** garbage `raw` (parse throw — *good*, loud), shape-mismatched JSON (silent wrong behavior downstream — *bad*), empty `keys` (TypeError at verify), drifted `sig-lib` types (anything). **The fix priority:** parse `raw` at the door with a schema (kills promises 1–2), `.at(0)` + narrow (kills 3), audit or override the `@types` (bounds 4). The report *is* the skill this guide installs; run it on your own repo's scariest file this week — that's the real final exam.
</details>

---

## Appendix A — the models to keep

Every load-bearing model, one line each. This page + the map + the master question is the whole guide, serialized:

1. **Two programs, one file** — a value program that runs; a type program of claims that is read once and deleted.
2. **Hover is the checker talking** — most types are invisible (inferred); reading TS is a dialogue, not a monologue.
3. **Types are sets; checking is the subset test** — `|` or, `&` and, `never` empty, `unknown` everything, literal = one element.
4. **Shape is identity** — names are for humans; same shape, same type (brands are the escape when meaning differs).
5. **Types move** — every visible check narrows the set; a type is a function of where you stand in the flow.
6. **Generics resolve at call sites** — a type parameter is a function argument that is a type; read it at the call, never in the abstract.
7. **There's a little language up there** — conditionals, maps, captures, string-building — and the checker executes it; you can too, by hand.
8. **Errors are proofs, printed inside-out** — bottom line = the disagreement; read up only until you find a name you own.
9. **Proven vs promised** — inference and narrowing are proofs; `as`, `!`, `any`, `declare`, `.d.ts` are words; false words fail far from home.
10. **The edge is untyped until parsed** — annotations on inbound data are costumes; parse at the door, proven inside.
11. **`.d.ts` = maps of code that lives elsewhere** — bundled (official), `@types` (fan-made), local (yours); wrong maps mean confident wrong code.
12. **House rules change meaning** — read tsconfig before judging code; strictness decides how much runtime truth the types admit.
13. **Fossils are strata** — enum/namespace/param-props are the era when TS had to act; date codebases by them; the language is shrinking toward pure erasure.

---

## The heuristics playbook

The compiled instincts — what to *do*, distinct from the laws above:

1. Read a dense file by **deleting the types first**; the program is what remains.
2. **Hover before believing** — then ask where the checker learned it.
3. Symbols blurring? **Switch to set arithmetic** and reread.
4. Model variants as a **tagged union and switch on the tag** — let the checker do case analysis.
5. Reach for a generic **only when an output must remember an input**; otherwise a union suffices.
6. **Error walls: bottom line first**, climb until you meet a name you own, stop.
7. About to write `as`? **Try `satisfies`.** About to write `any`? **Write `unknown`** and feel where it hurts — the pain marks the missing proof.
8. **Every fetch/env/file/DB read gets a parse** or stays `unknown` — a declared edge type is fiction.
9. Go-to-definition landed in a `.d.ts`? **You hit the map** — declarationMap or the repo's `src` is the territory.
10. New repo? **tsconfig first** — else you're reading a different language than the checker is checking.
11. In legacy strata, **translate fossils, don't churn them**; in new code, stay erasure-clean.
12. Judge a codebase's types by **promise density**, not by how green the build is.

---

## Appendix B — the questions for anything new

TypeScript ships features continuously; the model places them so you never start from zero:

1. **Shape? Says who?** — run the master question on the feature's own examples: what claims does it make, and are they proven or promised?
2. **Which force does it serve?** — CONTRACT (says more about real JS), ERASURE (cleaner deletion), PROMISE (converts a promise into a proof — the best kind), or DIALECT (house-rule mechanics)? Every genuine feature answers to at least one.
3. **How is it built from the core?** — most "new" type features are new *verbs of the little language* (Ch. 6) or new *narrowing triggers* (Ch. 4). Find the primitive underneath and the feature becomes a footnote to a chapter you already own.

(New *syntax* you can't place after those three questions is usually a fossil being retired or a dialect knob — check the reference's current-vs-legacy table before assuming it's a new concept.)

---

## The completed master map

```
        HOUSE RULES (tsconfig) — dialect: strict? · modules? · monorepo refs?
   ┌─────────────────────────────────────────────────────────────────────┐
   │            (read the frame FIRST — it changes every meaning)        │
   │   TYPE PLANE — claims about values                                  │
   │   ┌───────────────────────────────────────────┐   PROMISES          │
   │   │  PROVEN: annotations · inference · sets · │ ←── as · ! · any ·  │
   │   │  narrowing · generics · computed types ·  │     declare/.d.ts   │
   │   │  errors = proofs (bottom-up)              │     (@types = maps  │
   │   │  + .d.ts: claims about code elsewhere     │      strangers drew)│
   │   └──────────────────┬────────────────────────┘                     │
   │        FOSSILS ⚠ enum·namespace·param-props   │                     │
   │        (the one leak in the trapdoor)          ▼                    │
   │                  ERASURE — one-way, total (Law 1)                   │
   │   ┌───────────────────────────────────────────┐   THE EDGE          │
   │   │  VALUE PLANE — plain JS, runs unprotected │ ←── wire · env ·    │
   │   │  parse at the door → proven inside        │     files · DB      │
   │   └───────────────────────────────────────────┘                     │
   └─────────────────────────────────────────────────────────────────────┘
```

**How to read this:** two planes (claims above, running JS below) · one one-way trapdoor (erasure, with the fossil leak flagged) · two ways to be wrong from the right (promises into the type plane, strangers into the value plane) · one frame that changes every meaning (house rules). **Everything fits somewhere on this picture.**

---

## The skeleton map

Redraw from memory — fill every `____`. Constructing it is the retention mechanism; don't skip it.

```
        ____________ (____________) — read this FIRST because ____________
   ┌─────────────────────────────────────────────────────────────────────┐
   │   ____ PLANE — ____________ about values                            │
   │   ┌───────────────────────────────────────────┐   ____________     │
   │   │  PROVEN: ________ · ________ · sets ·     │ ←── __ · __ · ___ · │
   │   │  ________ · ________ · computed types ·   │     ______/_____    │
   │   │  errors = ______ (read ______-__)         │                     │
   │   └──────────────────┬────────────────────────┘                     │
   │        ______ ⚠ ____·________·__________      │                     │
   │                  ________ — one-way, total (Law 1)                  │
   │   ┌───────────────────────────────────────────┐   THE ____          │
   │   │  _____ PLANE — plain JS, runs ___________ │ ←── ____ · ___ ·    │
   │   │  _____ at the door → ______ inside        │     _____ · __      │
   │   └───────────────────────────────────────────┘                     │
   └─────────────────────────────────────────────────────────────────────┘

And the master question: ______? ____ ___?
```

---

## Spaced review schedule

Retrieval prompts — answer from memory, never re-read to answer:

**+2 days**
- Redraw the skeleton map, fully labeled.
- Re-derive: why *must* types erase? (Two facts about JavaScript force it.)
- From memory: the four promises and where each one detonates.

**+2 weeks**
- Run the Clinic-3 audit on one real file you didn't choose in advance.
- Re-derive: why does `Object.keys` return `string[]`? Why do excess-property checks fire only on literals? (Both answers live in one law.)
- Hand-evaluate one utility type you haven't used since reading (e.g. write `Omit` from scratch).

**+2 months**
- Rebuild Appendix A from memory — all thirteen lines, any order.
- In a codebase you've never opened: read tsconfig, date the strata, and report its promise density — timed, fifteen minutes.
- Re-derive the answer to "why not enums in new code?" without the word "deprecated."

---

## Concordance

"I understand X" (this guide) ↔ "give me the X facts" ([reference.md](reference.md)):

| Chapter here | Reference section |
|---|---|
| 1 — two planes & erasure | What erases vs what emits · Node type-stripping matrix |
| 2 — inference & hover | Inference/widening rules table |
| 3 — shape & sets | Assignability cheatsheet · type-vs-interface matrix |
| 4 — narrowing | Narrowing triggers table · `noUncheckedIndexedAccess` notes |
| 5 — generics | Variance table · constraint syntax |
| 6 — the little language | Type-level construct decoder · utility-types table |
| 7 — error walls | Error decoder: symptom → cause → fix |
| 8 — promises | Escape-hatch decision matrix (`as`/`satisfies`/`unknown`/`any`) |
| 9 — the edge | Validator landscape (dated) · branding recipes |
| 10 — declaration world | Types-acquisition flowchart · augmentation/override recipes |
| 11 — house rules | tsconfig meaning-changers, current defaults (dated) · monorepo refs |
| 12 — fossils | Current-vs-legacy table (dated) · enum runtime behavior · decorator dialects |

---

*Verified against live documentation, July 2026 (TypeScript 7.0.2). The model above ages at the speed of the type system's semantics — slowly. Everything that ages faster is in [reference.md](reference.md), with dates.*




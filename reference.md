# TypeScript — the reference

**Verified against live sources: 2026-07-23** (TypeScript 7.0.2 current; each drift-prone row below carries its own date). *Where the vendor stopped publishing a number, this document says so rather than inventing one.*

Same world as the guide: **Relay**, the webhook-delivery monorepo (`server` + `sdk` + `app`). One world, two lenses.

**Which document, when:**

| You want to… | Go to |
|---|---|
| understand *why* something is the way it is, predict behavior | [mental-model.md](mental-model.md) |
| look up a flag, a table, an error, a decision matrix | **here** |

---

## Contents

- [How the core entities relate](#how-the-core-entities-relate)
- [What erases vs what emits](#what-erases-vs-what-emits)
- [Node.js native TypeScript](#nodejs-native-typescript)
- [Narrowing triggers](#narrowing-triggers)
- [The escape-hatch matrix](#the-escape-hatch-matrix)
- [type vs interface](#type-vs-interface)
- [Decision trees](#decision-trees)
- [tsconfig — the meaning-changers](#tsconfig--the-meaning-changers)
- [Numbers & limits](#numbers--limits)
- [Version landscape](#version-landscape)
- [Current vs legacy](#current-vs-legacy)
- [Term decoder](#term-decoder)
- [Symptom → cause → fix](#symptom--cause--fix)
- [Real-world patterns](#real-world-patterns)
- [Quick reference card](#quick-reference-card)
- [Field notes](#field-notes)
- [Concordance](#concordance)

---

## How the core entities relate

```mermaid
flowchart LR
    SRC[".ts source files"] -->|read by| CHECKER["the checker (tsc / language service)"]
    TSCONFIG["tsconfig.json"] -->|configures| CHECKER
    DTS[".d.ts declaration files\n(bundled · @types · local)"] -->|claims about external JS| CHECKER
    CHECKER -->|errors & hovers| YOU["you / your editor"]
    SRC -->|types deleted by| BUILD["build (tsc emit · esbuild/swc · Node strip)"]
    BUILD --> JS["plain JavaScript"]
    JS -->|runs against| WORLD["runtime world: wire · env · files · DB"]
    DTS -.->|may drift from| JS
```

**How to read this:** solid arrows are actual data flow; the dotted arrow is the failure channel — declaration files *describe* the JavaScript but nothing enforces the match. The checker never touches the right half of the picture; the runtime never sees the left half. tsconfig sits above the checker because it changes how everything else is interpreted.

---

## What erases vs what emits

Every TS construct is either deleted at build (erases — the law) or leaves runtime JavaScript behind (emits — the fossils).

| Construct | Erases or emits? | What's left at runtime | What happens next if you use it |
|---|---|---|---|
| type annotations `: T`, `?:`, generics `<T>` | erases | nothing | — [verified 2026-07-23] |
| `type` / `interface` declarations | erases | nothing | — |
| `import type` / `export type` | erases (whole statement) | nothing | required form under `verbatimModuleSyntax` [TS 5.0+; verified 2026-07-23] |
| `as`, `!`, `satisfies`, `as const` | erases | the bare expression | no runtime check ever happens |
| `enum` | **emits** | a lookup object; numeric enums also get reverse (value→name) mapping; string enums do **not** | banned by `erasableSyntaxOnly`; rejected by Node stripping ([enums handbook](https://www.typescriptlang.org/docs/handbook/enums.html), verified 2026-07-23) |
| `const enum` | emits inlined values | inlined constants, no object | incompatible with `isolatedModules`; version-mismatch inlining bugs; avoid ([enums handbook](https://www.typescriptlang.org/docs/handbook/enums.html), verified 2026-07-23) |
| `namespace` with runtime code | **emits** | IIFE + object | banned by `erasableSyntaxOnly`; rejected by Node stripping [verified 2026-07-23] |
| namespace with types only | erases | nothing | allowed even under `erasableSyntaxOnly` [TS 5.8 notes, verified 2026-07-23] |
| class parameter properties `constructor(private x)` | **emits** | field declaration + assignment | banned by `erasableSyntaxOnly`; rejected by Node stripping [verified 2026-07-23] |
| `private` / `protected` / `public` keywords | erases | nothing — field is runtime-public | use `#field` for real privacy ([TS 3.8 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html), verified 2026-07-23) |
| `#private` fields | (JavaScript, not TS) | real hard privacy | — |
| decorators (both dialects) | **emit** | wrapper calls | legacy needs `experimentalDecorators`; standard (stage-3) needs no flag since TS 5.0; **not the same feature** ([decorators handbook](https://www.typescriptlang.org/docs/handbook/decorators.html), verified 2026-07-23) |
| `import x = require(...)` / `export =` | **emits** | CJS interop code | banned by `erasableSyntaxOnly` [verified 2026-07-23] |

---

## Node.js native TypeScript

| Fact | Value | Source/date |
|---|---|---|
| Type stripping default-on since | Node **v23.6.0**, backported to **v22.18.0** | [nodejs.org/api/typescript](https://nodejs.org/api/typescript.html), verified 2026-07-23 |
| What stripping does | replaces type syntax **with whitespace**; line numbers preserved; **no type checking** | same, verified 2026-07-23 |
| Engine | `amaro` (SWC-based) | same, verified 2026-07-23 |
| Disable | `--no-strip-types` | same, verified 2026-07-23 |
| Rejected syntax | enums · namespaces w/ runtime code · parameter properties · `import =` · legacy decorators | same, verified 2026-07-23 |
| Node-recommended tsconfig | `noEmit`, `target: esnext`, `module: nodenext`, `rewriteRelativeImportExtensions`, `erasableSyntaxOnly`, `verbatimModuleSyntax` (TS 5.8+) | same, verified 2026-07-23 |
| Exact version where stripping became "stable" / transform-types removed | **not reliably verified** — treat version-matrix claims beyond the defaults above with suspicion | flagged UNVERIFIED 2026-07-23 |

---

## Narrowing triggers

What the checker watches (all one mechanism — guide Ch. 4):

| Trigger | Narrows on | Notes |
|---|---|---|
| `typeof x === "…"` | primitives | the original guard |
| `x instanceof C` | class instances | prototype-chain based |
| `"k" in x` | object unions by member presence | |
| `x === literal` / `switch` | literal types; whole objects via a shared tag (discriminated union) | tag must actually discriminate — two members sharing a tag value merge in that branch |
| truthiness `if (x)` | strips `null`/`undefined`/`""`/`0` per type | beware: `0`/`""` are valid values of `number`/`string` |
| `Array.isArray(x)` | arrays | |
| user predicate `f(x): x is T` | whatever you claim | the claim is on you — a wrong predicate is a promise in proof's clothing |
| assertion fn `f(x): asserts x is T` | rest of scope after the call | narrows by *not throwing* |
| inferred predicates | simple boolean-returning functions narrow **without** annotation | since TS 5.5 — `xs.filter(x => x !== undefined)` narrows ([TS 5.5 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-5.html), verified 2026-07-23) |
| assignment | type narrows to what was assigned until next merge point | |

**Where narrowing dies:** across function boundaries without a predicate annotation · through index arithmetic (`findIndex` then `arr[i]`) · through mutation the checker can't rule out · on `obj[key]` unless object+key are effectively constant (works since TS 5.5, [verified 2026-07-23]).

---

## The escape-hatch matrix

| | checks the value? | changes the type? | runtime effect | failure mode | reach for it when |
|---|---|---|---|---|---|
| annotation `: T` | yes (assignability) | widens to `T` | none | over-widening loses literals | you *want* the general type |
| `satisfies T` | **yes** | **no** (keeps inferred) | none | none beyond a compile error | verify a literal, keep its exact type |
| `as T` | no | overrides to `T` | none | silent rot: stays "true" as code drifts; detonates at use-site | you know better than the checker, and accept the risk |
| `x!` | no | strips `null`/`undefined` | none | crash at first property access when wrong | provably-initialized things the checker can't see |
| `any` | disables | infects downstream | none | contagion — spreads through everything it touches | last resort; quarantine it |
| `unknown` | forces later proof | top type | none | none — refuses use until narrowed | honest arrival type for edges |

[semantics verified against handbook + TS 4.9/3.0 release notes, 2026-07-23]

---

## type vs interface

| Property | `type` | `interface` |
|---|---|---|
| unions, tuples, primitives, computed/mapped/conditional | ✅ | ❌ |
| declaration merging (same-name re-open) | ❌ (duplicate = error) | ✅ (silently merges) |
| module augmentation target | ❌ | ✅ (this is *the* reason it exists in lib types) |
| `extends` chains | via `&` intersection | `extends` clause (marginally better perf/caching at scale; identical semantics for identical shapes) |
| error messages | can inline the whole shape | usually named in errors |
| community default (2026) | **`type` by default, `interface` when you need merging/augmentation** — consensus, not an official rule | [totaltypescript type-vs-interface](https://www.totaltypescript.com/type-vs-interface-which-should-you-use), verified 2026-07-23 |

---

## Decision trees

**Which shape declaration?**
Need union/tuple/computed? → `type`. Will consumers augment it (plugin surface, lib public API)? → `interface`. Neither → house style (default `type`).

**Which escape hatch?** (guide Ch. 8)
Data from outside the process? → **none** — parse at the edge (`unknown` + schema). Verifying a literal you wrote? → `satisfies`. Want the widened general type? → annotation. Checker provably blind, you have receipts? → `as` / `!` + comment. Migrating untyped code? → `any` at the seam, `unknown` at the surface, shrink over time.

**Which narrowing costume?** (guide Ch. 4)
Closed set of variants you control? → discriminated union + `switch`. Reusable boolean check? → predicate (`x is T`). Invariant that should halt the program? → assertion function. One-off local check? → built-in guards.

**Enum-shaped need?** (guide Ch. 12)
New code? → `const X = {…} as const` + `type X = typeof X[keyof X]`. Legacy codebase already enum-heavy? → follow the stratum; don't churn. Need reverse value→name lookup? → numeric enum has it built-in (the one thing the modern form lacks — write a lookup map).

**Wrong third-party types?** (guide Ch. 10)
Gap is additive? → module augmentation (`declare module "lib" { … }`). Shipped types plain wrong? → local override `.d.ts` (via `types`/`paths`), dated comment + upstream link. Lib dead? → patch-package / vendor / replace. Never: `as any` per call site.

**Runtime validation library?** (guide Ch. 9)
Schema-first with type inference (zod-style) when TS is the source of truth for humans; JSON-Schema/standards-first when contracts are shared across languages; hand-rolled predicates only for tiny, stable payloads. Landscape (dated): zod remains the default choice in the TS ecosystem [ecosystem consensus, verified 2026-07-23]; alternatives (valibot — smaller bundles; arktype — TS-syntax runtime types) are live and shifting — re-verify before standardizing.

---

## tsconfig — the meaning-changers

Current official baseline: `tsc --init` (5.9+) emits a minimal strict config; TS 6.0 made `strict` **the default** and removed the legacy escape flags. Full emitted list: `module: nodenext` · `target: esnext` · `types: []` · `sourceMap` · `declaration` · `declarationMap` · `noUncheckedIndexedAccess` · `exactOptionalPropertyTypes` · `strict` · `jsx: react-jsx` · `verbatimModuleSyntax` · `isolatedModules` · `noUncheckedSideEffectImports` · `moduleDetection: force` · `skipLibCheck` ([TS 5.9 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-9.html), verified 2026-07-23).

| Option | Meaning change when ON | Date/status |
|---|---|---|
| `strict` | null/undefined enter the types (`strictNullChecks`), no implicit `any`, strict function types, & more | **default since 6.0** ([6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/), verified 2026-07-23) |
| `noUncheckedIndexedAccess` | `arr[i]` / `obj[k]` gains `\| undefined` | **not** part of `strict`; in `--init` output since 5.9; proposal to fold into strict declined ([#49169](https://github.com/microsoft/TypeScript/issues/49169), verified 2026-07-23) |
| `exactOptionalPropertyTypes` | `{x?: T}` no longer accepts explicit `undefined` assignment | in `--init` since 5.9 [verified 2026-07-23] |
| `module` / `moduleResolution` | which specifiers resolve & how | modern set: `nodenext` · `node20` · `node18` · `bundler`; `classic` **removed**, `node10` deprecated in 6.0 [verified 2026-07-23] |
| `verbatimModuleSyntax` | type-only imports must be written `import type`; emit is WYSIWYG | recommended default [verified 2026-07-23] |
| `erasableSyntaxOnly` | errors on enum/namespace-with-code/param-properties/`import =` | since 5.8; Node-alignment flag ([TS 5.8 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-8.html), verified 2026-07-23) |
| `target` / `lib` | which globals/methods exist on the type plane | 6.0 default `es2025`, floats with ES year; `es5` target deprecated [verified 2026-07-23] |
| `types` | which `@types` load globally | `[]` in modern configs — global auto-inclusion is off; per-import resolution still works [verified 2026-07-23] |
| `paths` | compiler-side import aliases | `baseUrl`-as-lookup-root deprecated in 6.0 [verified 2026-07-23] |
| `references` + `composite` | monorepo sub-projects consume each other's **built `.d.ts`**, not sources | pair with `declarationMap: true` or IDE go-to-def lands in `dist` [project-references handbook; moonrepo guide, verified 2026-07-23] |
| `skipLibCheck` | don't type-check `.d.ts` files themselves | hides broken lib types; near-universal for build speed |

**`extends` chains:** the real rules may live in a shared base (`@tsconfig/*`, workspace root). Always resolve the chain. `${configDir}` template variable (5.5+) makes shared bases portable [verified 2026-07-23].

## Numbers & limits

| Number | Value | Source/date |
|---|---|---|
| Checker instantiation budget (TS2589 trigger) | `instantiationCount` limit **5,000,000** (TS 5.x line) | [#53514](https://github.com/microsoft/TypeScript/issues/53514), verified 2026-07-23 |
| TS 7 native compiler speedup | 8–12× full builds vs 6.0; memory −6–26%; editor diagnostics 13×+ | [7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), verified 2026-07-23 — vendor-reported |
| DefinitelyTyped scale | 8,000+ packages with community types | [DT repo](https://github.com/DefinitelyTyped/DefinitelyTyped), verified 2026-07-23 |
| TS 6.x LTS / support window | **not published** — the 7.0 announcement makes no LTS commitment for 6.x | verified 2026-07-23 |

## Version landscape

State of the world, 2026-07-23 (re-verify before relying — this is the fastest-aging table here):

| Line | Status | What it means for you |
|---|---|---|
| **7.0.2** (`latest`) | GA 2026-07-08 — the native Go compiler ("Corsa") | same type system & syntax as 6.0, dramatically faster; **no stable programmatic API yet** (expected 7.1) — API-dependent tooling (Vue/MDX/Astro/Svelte language plugins) may need 6.0 until then ([7.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/), verified 2026-07-23) |
| **6.0** | GA 2026-03-23 — the bridge release, last JS-codebase compiler | strict-by-default, legacy flags/formats removed (`outFile`, amd/umd/system, `moduleResolution classic`); API-compatible with 5.9 ([6.0 announcement](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/), verified 2026-07-23) |
| **5.5 → 5.9** | the last feature wave before the port | inferred type predicates (5.5) · `erasableSyntaxOnly` (5.8) · minimal `--init` (5.9) · `import defer` (5.9) [release notes, verified 2026-07-23] |

## Current vs legacy

What tutorials still teach that is no longer true — the tutorial-graduate's detox table:

| Legacy (tutorials still show) | Modern replacement | Migration note | Date |
|---|---|---|---|
| `enum Color { Red }` | `const Color = { Red: "red" } as const` + `type Color = typeof Color[keyof Color]` | official handbook wording: "you may not need an enum" — an object with `as const` "keeps your codebase aligned with the state of JavaScript" | [enums handbook](https://www.typescriptlang.org/docs/handbook/enums.html), verified 2026-07-23 |
| `namespace App { … }` + `/// <reference>` | ES modules (`import`/`export`) | handbook: namespaces not deprecated, but "we recommend ES Modules to align with JavaScript's direction"; legacy `module Foo {}` keyword **errors** in 6.0 | [modules handbook](https://www.typescriptlang.org/docs/handbook/2/modules.html) + 6.0 notes, verified 2026-07-23 |
| `private field` | `#field` (runtime privacy) — `private` survives as checker-only convention | `private` is erased & bypassable; `#` is real | [TS 3.8 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-8.html), verified 2026-07-23 |
| `@Component()` with `experimentalDecorators` | standard (TC39 stage-3) decorators, no flag, since TS 5.0 | different semantics — frameworks pin one dialect; check before flipping the flag | [decorators handbook](https://www.typescriptlang.org/docs/handbook/decorators.html), verified 2026-07-23 |
| `moduleResolution: "node"` (=node10) | `nodenext` / `node20` / `bundler` | `classic` removed, `node10` deprecated in 6.0 | verified 2026-07-23 |
| loose/`any`-heavy default configs | strict-by-default | 6.0 flipped the default; `esModuleInterop:false` no longer even permitted | verified 2026-07-23 |
| `React.FC<Props>` everywhere | type props directly: `function C({x}: Props)` | React 18 removed implicit `children`; `React.FC` no longer harmful, just unnecessary — ecosystem consensus, not a Microsoft ruling | [totaltypescript](https://www.totaltypescript.com/you-can-stop-hating-react-fc) + [react-ts cheatsheet](https://react-typescript-cheatsheet.netlify.app/docs/basic/getting-started/function_components/), verified 2026-07-23 |
| "install @types for everything" | most maintained libs bundle their own types; `@types` for the long tail (`@types/node` still standard) | check the lib's package.json for `types`/`exports` before reaching for `@types` | [type-declarations handbook](https://www.typescriptlang.org/docs/handbook/2/type-declarations.html), verified 2026-07-23 |
| `x as T` to check a literal | `x satisfies T` | `satisfies` checks without widening or lying; `as` rots on refactor | [TS 4.9 notes](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-9.html), verified 2026-07-23 |
| triple-slash `/// <reference path>` | imports + tsconfig `types` | `no-default-lib` form unsupported in 6.0 | verified 2026-07-23 |

## Term decoder

Full deflation table — term → the familiar thing it secretly is → the one difference → verdict → nearest JS concept. (~80% verdict: *just a complex name*.)

**Type-system core** [handbook pages verified 2026-07-23]

| Term | Secretly is | The one difference | Verdict | Nearest JS thing |
|---|---|---|---|---|
| structural typing | duck typing | checked before running, shape-only | name | `if (obj.swim) obj.swim()` |
| inference | the compiler guessing from the initializer | you didn't write it | name | reading `const x = 5` |
| annotation | a shape note after the name | deleted at build | name | enforced JSDoc `@param` |
| narrowing | type shrinking after a check | checker tracks control flow | **concept** | mental `typeof` tracking |
| widening | `let` generalizes a literal | automatic on mutable slots | name | "it can be reassigned" |
| type guard | a runtime check the checker watches | double duty | name | your existing `typeof` checks |
| assertion function | a guard that throws instead of branching | narrows by returning at all | **concept** | Node `assert()` |
| discriminated union | union with a shared literal tag | tag auto-narrows the whole object | name (pattern) | Redux `switch(action.type)` |
| union `\|` / intersection `&` | or / and, as sets | only-common-ops until narrowed / all-members-merged | name | either-or params / `Object.assign` shape |
| literal type | a one-value type | single constant as a set | name | allowed-constants list |
| tuple | fixed-length, per-slot-typed array | type remembers positions | name | `const [a, b] = pair` |
| index signature | "any key of this type → this value type" | unnamed members | name | dictionary object |
| indexed access `T["k"]` | bracket lookup on a *type* | one level up | name | `obj["k"]` |
| `keyof` | the union of a type's keys | type-plane `Object.keys` | name | `Object.keys` |

**Generic machinery** [verified 2026-07-23]

| Term | Secretly is | The one difference | Verdict | Nearest JS thing |
|---|---|---|---|---|
| generic / type parameter | a function argument that is a type | filled per call, erased | name | a function parameter |
| constraint `extends` | a bound: "assignable to" | **not** inheritance — overloaded keyword | name | a precondition |
| default type param `<T = X>` | default argument | — | name | `f(x = 5)` |
| conditional type | ternary over types | evaluated by the checker | **concept** | `?:` |
| `infer` | capture a matched piece | new variable mid-pattern | **concept** | regex group / destructuring |
| mapped type | `.map()` over keys | builds a new shape | **concept** | `Object.fromEntries(keys.map(…))` |
| key remapping `as` | rename/filter keys in the loop | — | name | new key in a `.map` |
| template literal type | backtick interpolation over types | expands across unions | **concept** | template strings |
| distributive conditional | conditional auto-fans over union members | suppress with `[T]` brackets | **concept** | `.map` over an array |
| variance (co/contra/bi/in) | when `Box<Dog>` counts as `Box<Animal>` | outputs same-direction, inputs flip; methods deliberately loose (bivariant) | **concept** | Dog[] readable-as Animal[], unsafe to write |
| `const` type parameter `<const T>` | infer as if caller wrote `as const` | call-site literal pinning | name | const-vs-let inference |

**Escape hatches & modifiers** [verified 2026-07-23]

| Term | Secretly is | The one difference | Verdict | Nearest JS thing |
|---|---|---|---|---|
| `any` | plain untyped JS | disables checking, both directions, contagious | name | vanilla JS variable |
| `unknown` | `any` with a seatbelt | holds anything, permits nothing until narrowed | **concept** | unvalidated `JSON.parse` result |
| `never` | the empty set / "can't happen" | assignable to all, accepts none | **concept** | a function that always throws |
| `void` | "return value ignored" | a `() => void` slot *accepts* value-returning fns | name (one gotcha) | `forEach` callback |
| `as` | "trust me" with zero runtime effect | silent when wrong | name | a comment-lie |
| `!` | "not null, trust me" | no runtime change | name | hoping |
| `!:` definite assignment | "will be assigned before use" | silences the analyzer | name | init the analyzer can't see |
| `satisfies` | check without changing the type | annotation widens, `as` lies, this neither | **concept** | validator returning input unchanged |
| `as const` | freeze to most-specific readonly literals | no widening, readonly tuples | name | `Object.freeze` + exact values |
| `?:` optional | may be absent | present ⇒ stated type | name | missing key / optional arg |

**Declaration & module world** [verified 2026-07-23]

| Term | Secretly is | The one difference | Verdict | Nearest JS thing |
|---|---|---|---|---|
| `.d.ts` | a header file | types only, no program | name | `.h` file |
| `declare` / ambient | "exists at runtime, here's its shape" | emits nothing — a promise | name | typing `window.myGlobal` |
| `declare module "x"` | typing a module with no file behind it | described by name | name | `require("fs")` with no local fs.js |
| declaration merging | same-name declarations combine | interfaces stack silently | name | reopening an object |
| module augmentation | adding to someone else's module types | patch-only | name | typed monkey-patching |
| global augmentation | `declare global` from a module | — | name | `window.foo = …` |
| triple-slash directive | a comment that is a compiler instruction | top-of-file only | name | pragma comment |
| `@types` / DefinitelyTyped | types-as-a-package, community-written | separately versioned from the lib | name | `npm i @types/node` |
| declaration maps `.d.ts.map` | source maps for declarations | go-to-def tunnels to source | name | `.js.map` one layer up |
| `import type` | an import guaranteed erased | — | name | comment-only import |
| `verbatimModuleSyntax` | WYSIWYG import emit | ends elision guessing | name | explicit over clever |
| `isolatedModules` | every file transpilable alone | bans whole-program constructs | name | per-file Babel |
| project references / `composite` | sub-projects consuming each other's built `.d.ts` | build-order + incremental | name | monorepo package builds |
| type stripping | run TS by deleting types | whitespace-for-syntax | name | Babel TS preset, checking off |

**Collapse groups — ≥3 terms, one thing** [verified 2026-07-23]

| Group | The one thing | Members (the costumes) |
|---|---|---|
| A | a runtime check the checker watches (narrowing) | built-in guards · predicates · assertion fns · tag switches |
| B | a promise with zero runtime backing | `as` · `!` · `declare`/ambient (`satisfies` **excluded** — it checks) |
| C | a tiny pure functional language over types | conditional · `infer` · mapped · template-literal · key remapping · distribution |
| D | the standard library of language C | `Partial` `Required` `Readonly` `Record` `Pick` `Omit` `Exclude` `Extract` `NonNullable` `ReturnType` `Parameters` `Awaited` `InstanceType` |

**Utility types in one line each** [utility-types handbook, verified 2026-07-23]: `Partial` all-optional · `Required` all-required · `Readonly` all-readonly · `Record<K,V>` typed dictionary · `Pick` keep keys · `Omit` drop keys · `Exclude` filter union out · `Extract` filter union in · `NonNullable` drop null/undefined · `ReturnType` what a call gives back · `Parameters` the args tuple · `Awaited` what `await` resolves · `InstanceType` what `new` produces.

## Symptom → cause → fix

| Symptom (what you see) | Likely cause | Fix | Why (guide) |
|---|---|---|---|
| `TS2322: Type 'X' is not assignable to type 'Y'` — many lines | one atomic subset failure inside nested shapes | read **bottom-up**; last line = the mismatch; climb to the first name you own | Ch. 7 |
| `TS2589: Type instantiation is excessively deep` | a type-level program blew the 5e6 instantiation budget (deep generics: query builders, i18n maps, selector chains) | annotate an intermediate type to cut the computation; simplify the generic soup; check lib issues — [reselect #534](https://github.com/reduxjs/reselect/issues/534), [supabase-js #1372](https://github.com/supabase/supabase-js/issues/1372) [verified 2026-07-23] | Ch. 7 |
| `'T' could be instantiated with a different subtype` | your generic code returns one specific type where callers may demand any subtype | return the parameter's type honestly, or redesign the constraint; the checker is defending unseen callers | Ch. 5 |
| `Property 'x' does not exist on type 'A \| B'` | operating on a union without narrowing | narrow first (tag switch / guard) | Ch. 4 |
| `'x' is possibly 'undefined'` right after you checked | the check happened where the checker can't see (index arithmetic, other function) | restructure (`.find` over `findIndex`+index), predicate function, or `!` with receipts | Ch. 4 |
| object literal errors on an extra property, variable doesn't | excess-property check fires only on *fresh literals* | deliberate freshness fence; fix the typo or name the value | Ch. 3 |
| `"hello"` accepted where `{}` expected | `{}` = any non-nullable value, not "empty object" | `Record<string, never>` for truly-empty | Ch. 3 |
| hover shows an unreadable computed wall | checker showing a type-level program's source, not result | evaluate one layer by hand; `Prettify<T> = { [K in keyof T]: T[K] } & {}` to force expansion ([#35246 open](https://github.com/microsoft/TypeScript/issues/35246), verified 2026-07-23) | Ch. 6 |
| go-to-definition lands in `.d.ts` | lib shipped no declaration maps, or monorepo serving stale built output | read the `.d.ts` (you can); for workspaces: fresh build + `declarationMap` + reference wiring | Ch. 10–11 |
| JSX `'X' cannot be used as a component` after upgrade | mismatched/stale `@types` (e.g. react vs react-dom versions) | align `@types` versions; check lib's bundled types first — [DT #61319](https://github.com/DefinitelyTyped/DefinitelyTyped/issues/61319) [verified 2026-07-23] | Ch. 10 |
| same file: clean in repo A, errors in repo B | dialect delta (strict family, `noUncheckedIndexedAccess`, resolution) | diff the tsconfigs (follow `extends`) | Ch. 11 |
| import resolves in dev, fails in CI/build | `moduleResolution`/`paths` differ between tools (tsc vs bundler vs Node) | align module settings with the actual runtime; `bundler` vs `nodenext` chosen by who resolves at runtime | Ch. 11 |
| Node refuses to run a `.ts` file | non-erasable syntax (enum/namespace/param-props/legacy decorators) | replace with erasure-clean forms; `erasableSyntaxOnly` finds them all | Ch. 12 |
| runtime `TypeError` where types were green | a promise lied (`as`/`!`/`any`/stale `.d.ts`) or an unparsed edge | promise audit (`grep` for ` as `, `!`, `: any`, `declare`); parse edges | Ch. 8–9 |
| value silently wrong (no crash) | `any` contagion or out-of-set value from an unparsed edge (env, wire) | `unknown` + narrow; schema-parse at the door | Ch. 8–9 |
| `Object.keys` gives `string[]` not `keyof T` | deliberate: values may carry extra keys (types are floors, not censuses) | cast with receipts, or design around it — [#32321](https://github.com/microsoft/TypeScript/issues/32321) [verified 2026-07-23] | Ch. 9 |

## Real-world patterns

| Pattern | Stack shape | Where on the trees |
|---|---|---|
| **Typed API boundary** (every serious service, incl. Relay) | `unknown` at ingress → schema parse (zod-style) → branded IDs inside → discriminated-union results | edge tree: parse; hatch tree: never `as` at ingress |
| **SDK package** (Relay's `sdk`) | bundled `.d.ts` + `declarationMap`; `interface` for augmentable public surfaces, `type` internally; `satisfies` for config defaults | shape tree: interface-for-consumers; Ch. 10 |
| **Monorepo workspace** | project references + composite; shared `tsconfig.base.json` via `extends`; per-package dialect deltas minimized | Ch. 11; go-to-def issues → fresh builds |
| **Gradual JS→TS migration** | `allowJs` + JSDoc era → per-file conversion; `any` quarantined at module seams, `unknown` at surfaces; strictness ratcheted per-directory | hatch tree: migration column |
| **Legacy stratum maintenance** (2015–2019 codebases) | enums/namespaces/experimental decorators in place; new code erasure-clean beside them; no churn refactors | Ch. 12 etiquette |
| **Event-map typing** (Relay's registry; every emitter lib) | template-literal keys + mapped handler types + `Extract` per tag | Ch. 6 pattern, language-C |

## Quick reference card

| I want to… | Use |
|---|---|
| see what the checker thinks | hover (then ask *says who?*) |
| accept "A or B" and use it safely | union + narrow (tag switch if closed set) |
| verify a literal without losing its exactness | `satisfies` |
| type external/untrusted data | `unknown` + schema parse at the edge |
| keep output tied to input | generic `<T>` (read it at call sites) |
| derive one shape from another | mapped/conditional utility (`Pick`, `Omit`, …) |
| make same-shaped IDs incompatible | brand: `string & { readonly __brand: "X" }` |
| fix a lib's wrong types | augment → override `.d.ts` → patch (in that order) |
| know what a repo's green checkmarks are worth | read tsconfig (strict? `noUncheckedIndexedAccess`?) + promise-density grep |
| run TS directly | Node ≥22.18/23.6 (erasable syntax only) |
| replace an enum | `as const` object + `typeof …[keyof …]` union |
| real private field | `#field`, not `private` |

## Field notes

- 💡 A green build measures *consistency with the claims*, not truth — promise density is the metric nobody prints.
- 💡 `skipLibCheck: true` is why broken `@types` hurt at call sites instead of failing loudly at install — most repos run with lib-checking off.
- 💡 The bottom line of a TS error and the *first* line of a JS stack trace play the same role; everything between is anatomy.
- 💡 When a lib's hover is unreadable, check if it exports a `*Input`/`*Output` pair — authors often pre-flatten the types users actually need.
- 💡 `as const` on your event/config tables up front prevents 90% of later widening fights.
- 💡 In PR review, every new ` as ` deserves one question: "what's the proof, and where does it live?"
- 💡 Monorepo IDE weirdness: before debugging the code, rebuild the workspace — stale `.d.ts`/`.d.ts.map` masquerade as type errors.
- 💡 An `enum` in a diff dates the file, not the author — translate, don't sneer (and don't churn).

## Concordance

| Reference section | Guide chapter |
|---|---|
| What erases vs what emits · Node stripping | 1, 12 |
| Inference/widening (in decoder + narrowing tables) | 2 |
| Assignability, type-vs-interface | 3 |
| Narrowing triggers | 4 |
| Variance rows, generic terms | 5 |
| Term decoder groups C/D, `Prettify` | 6 |
| Symptom index (error rows) | 7 |
| Escape-hatch matrix | 8 |
| Edge patterns, validator tree, brands | 9 |
| Declaration-world decoder, @types symptom rows | 10 |
| tsconfig meaning-changers, version landscape | 11 |
| Current-vs-legacy, fossil rows | 12 |

---

*Every row above dated individually where it can drift. On re-verification, corrections get marked ✏️ so re-readers can diff their memory.*


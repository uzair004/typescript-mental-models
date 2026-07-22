# Trim receipts — TypeScript guide (2026-07-23)

## Earn-its-place test, per chapter (destroyed a misconception / explained a weirdness / enabled a prediction)

| Ch | Receipt |
|---|---|
| 1 | destroys "runtime type safety" + "symbol soup = complex logic"; enables what-survives-compilation predictions; prediction that dies without it: "what does Node run?" |
| 2 | explains the weirdness "types exist that nobody wrote"; installs hover-as-instrument; enables literal-vs-widened predictions |
| 3 | destroys "names are identity", "`{}` = empty object", "interface vs type folklore"; explains the excess-property fence (Chesterton); enables assignability predictions in set language |
| 4 | explains "same variable, three types" + "but I just checked!"; collapses 4 guard terms into 1 concept; enables per-line type predictions + the discriminant-collapse predict |
| 5 | destroys "TS generics = Java generics"; installs call-site resolution (the reading ritual); explains the bivariance wart + "different subtype" error smell |
| 6 | destroys "utility types are magic"; converts hover walls into hand-executable programs; enables Exclude/mapped/template evaluation predictions |
| 7 | destroys "errors are noise"; installs bottom-up ritual; explains TS2322 novels + TS2589 as budget exhaustion — top purgatory item (error walls) resolved |
| 8 | destroys "compiles = correct" + "any ≈ unknown"; installs proven-vs-promised audit; enables detonation-site predictions (Law 7) |
| 9 | destroys "response type validates the API"; explains Object.keys honesty + brands; installs parse-at-the-door; env-var predict shows silent-wrong-behavior class |
| 10 | destroys "types live where the code is"; explains go-to-def-lands-in-.d.ts; installs 3-source lookup + escalation ladder for wrong @types |
| 11 | destroys "TypeScript is one language"; explains red-here-green-there; installs tsconfig-first ritual; closes Ch10 monorepo cliffhanger |
| 12 | destroys "enums are the proper way"; explains all law-violations as geology; enables codebase dating + what-emits predictions |

## Cuts and deferrals (what didn't ship in the guide, and where it went)

- **13th chapter eliminated at blueprint stage** (error-reading folded to Part-II capstone position, not a separate part) — pace contract.
- **Ch3+Ch4 of original skeleton merged** (structural typing + sets) — one failure (wrong-class acceptance) births both; pace contract.
- **Variance depth** → reference (variance rows). Guide carries only the bivariance wart + error smell. Rationale: reader-blind learner reads variance errors, doesn't design variance-heavy APIs (profile floor/ceiling).
- **Error-tooling catalog** (ts-error-translator, Pretty TS Errors) → reference symptom rows; guide says "tooling exists" only. Names would date the guide.
- **Validator landscape** (zod/valibot/arktype comparisons) → reference decision tree, dated. Guide teaches the pattern (parse, don't validate) with zod named once as pattern-bearer.
- **Version numbers, flag catalogs, tsc --init contents, Node version matrix** → reference, per-row dated. Guide carries only one flag name (`erasableSyntaxOnly`) as evidence of the purification arc, and `noUncheckedIndexedAccess` (load-bearing in two chapters' predictions + the dialect table).
- **Utility-types full table** → reference; guide teaches the collapse (stdlib of language C) + two derivations (Partial, Exclude).
- **Enum runtime-shape detail** (reverse mapping, const-enum inlining) → reference rows; guide carries one parenthetical.
- **JSX typing machinery, lib.d.ts targets, import defer, iterator helpers, decorators mechanics, @types authoring** → reference-only per blueprint (accident, not essence).
- **No analogies in Ch3, 5, 6, 9, 11, 12** — judged not to earn their place (Ch6's value-plane-twin table does the mapping work; Ch12's geology IS the frame, not a decoration).

## Diagnostics (informational, never targets)

- New concepts per chapter: ≤3 (Ch6 heaviest: language-C + distribution + stdlib — mitigated by the twin-table).
- Predicts: 1 per chapter × 12 + 3 clinics; all 4 learner intake FAQs spent (Ch1 types-vs-runtime + soup; Ch6 soup; Ch8 gotchas; Ch10 fragmented pieces).
- Reference leakage in guide: 2 flag names (justified above), 1 library name (zod, pattern-bearer), 0 version numbers outside the verification stamps.
- Protected list untouched: master map re-shown at all 4 part boundaries + closing ×2 (complete + skeleton); center/forces re-invoked via 🔎 blocks and law callbacks; affect lines present (v0 map, Ch6 wall reframe, closing).

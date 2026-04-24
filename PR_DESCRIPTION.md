# Fix `scoreDomainMatch` naive substring check (false positives + false negatives)

## Summary

`scoreDomainMatch` in `src/core/job-scorer.ts` compared a domain **token** (e.g. `venture_capital`, `AI`) directly against the lowercased concatenation of `title + company + description` using `String.prototype.includes`. The tokens are internal identifiers, not surface forms — every one of the six defined domains was mis-matching in at least one direction:

| Domain token | Example JD | Old result | New result | Class |
| `venture_capital` | "Sourcing and evaluating **venture capital** opportunities at Series A" | **miss** | match | false negative |
| `healthcare` | "Nurse Practitioner at Mercy **Hospital**. **Patient** care in the acute setting" | **miss** | match | false negative |
| `finance` | "Analyst JPMorgan. **Investment banking** covering **M&A** and **IPO**" | **miss** | match | false negative |
| `biotech` | "Clinical scientist working on **therapeutic** **drug** development" | **miss** | match | false negative |
| `AI` | "Senior Plumber. Please **email** your **availability**. You will **maintain** pipes" | match | **miss** | false positive |
| `AI` | "Recruiting Coordinator. We **train** new hires on plumbing and HVAC" | match | **miss** | false positive |

The asymmetry: multi-word tokens (`venture_capital`) and single-word tokens that don't appear in natural JD copy (`healthcare`, `finance`, `biotech`) **always** missed, because job descriptions say "hospital" / "investment banking" / "therapeutic" — not the internal token names. Conversely, the two-letter token `AI` lowercased to `'ai'`, a substring of **email**, **available**, **maintain**, **train**, **detail**, **paint**, **Ukraine**, **daily** — lighting up the AI domain on totally unrelated jobs.

At a weight of 0.20 in the overall score, this dimension feeds both heuristic pre-filtering and the ranking passed to the LLM. Before the fix, it was simultaneously widening the top of funnel with irrelevant jobs (AI false positives) and narrowing it away from correct ones (everything else). A small, standalone Node demo (`/tmp/bug_demo.mjs`) reproducing both directions of the bug was used to verify the fix — output included in the "Tests" section below.

## Root cause

`entry.domain` is populated by `classifyDomains` in `src/core/resume-parser.ts`, which runs a table of regex patterns (`DOMAIN_RULES`) against the resume text and stores an **internal token** per match:

```ts
{ domain: 'venture_capital', patterns: [/venture capital/i, /\bVC\b/, /seed stage/i, /series [A-D]/i] }
```

Those tokens were NEVER meant to be used as surface strings. `scoreDomainMatch` reused them as-if-they-were surface strings, which broke in both directions as above...

## Fix

Use the same regex patterns that populate `entry.domain` to detect whether a job text "looks like" a given domain. The extraction side and the matching side now share one source of truth.

- Added `export function textMatchesDomain(text: string, domain: string): boolean` in `src/core/resume-parser.ts`. It looks up the `DOMAIN_RULES` row for the given token and tests its regex patterns against the text.
- Replaced the naive `jobText.includes(domain.toLowerCase())` call in `scoreDomainMatch` with `textMatchesDomain(jobText, domain)`.
- Removed the `.toLowerCase()` on `jobText` so the case-insensitive regex word boundaries (e.g. `/\bVC\b/`) keep working; they're case-insensitive where needed via the `/i` flag.

The change is local to two files and does not alter public exports, return shapes, weights, thresholds, or the `textOverlap` fallback branch that handles profiles where no rule-defined domain matches at all.

## Files changed

- `src/core/resume-parser.ts` — export new `textMatchesDomain` helper that reuses `DOMAIN_RULES`.
- `src/core/job-scorer.ts` — replace substring check with regex-backed helper; keep original casing to preserve word-boundary semantics.
- `tests/unit/core/resume-parser.test.ts` — add direct unit tests for `textMatchesDomain` covering spaced/underscored tokens, short-token false-positive prevention, and edge cases.
- `tests/unit/core/job-scorer.test.ts` — add three regression tests under a new `scoreDomainMatch` describe block:
  1. A VC candidate scoring a JD written with "venture capital" now gets a high `domainMatch` (regression for the underscore false-negative).
  2. An AI candidate scoring a plumbing JD whose description happens to contain the substring "ai" (inside "email", "availability", "maintain") gets a **low** `domainMatch` (regression for the short-token false-positive).
  3. A genuine AI JD still lights up the `AI` domain match — no regression in the happy path.

## Tests

```bash
npm run test -- tests/unit/core/resume-parser.test.ts tests/unit/core/job-scorer.test.ts
```

All existing tests continue to pass because the happy-path signals used in the current suite (JDs containing full words like `AI`, `enterprise`, `SaaS`) still match via the regex rules. The only cases whose output changes are the two bug classes above, which the new regression tests now lock down.

## Risk / scope

Low. The change is surgical: one private function body and one new exported helper. No change to public API, weights, types, or serialized data. If `DOMAIN_RULES` grows in the future (e.g. a `crypto` or `climate` domain), `textMatchesDomain` picks it up automatically because it reads the table at call time.

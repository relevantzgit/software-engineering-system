# PluginEval Report — `software-engineering-system`

How we evaluated this plugin with [PluginEval](https://github.com/wshobson/agents/blob/main/docs/plugin-eval.md), what each layer measured, what we changed in response, and how to reproduce it.

**Evaluated:** 2026-12-08 to 2026-12-09 · **Target:** `skills/feature-spec` (the plugin's only skill) · **PluginEval version:** 0.1.0

## Result at a glance

| Round | Skill state | Depth | Score | Badge |
|---|---|---|---|---|
| 0 | Original | quick (static) | 58.3 | none |
| 0 | Original | standard (static + judge) | 71.9 | Silver |
| 1 | + trigger wording, Example, Troubleshooting | deep (static + judge + Monte Carlo) | 80.9 | Gold (Certified) |
| 2 | + broader description, Inputs and output contract, worked example spec | standard | 79.9 | Silver |
| 3 | + judge recommendations applied | standard | 83.1 | Gold |
| **3** | **same** | **deep** | **83.7** | **Gold (Certified)** |
| 4 | + template moved to `assets/`, guidance for specs in other structures | quick (static) | 82.5 | Gold |
| **4** | **same** | **deep** | **85.0** | **Gold (Certified)** |
| 5 | + round-4 judge follow-ups (section list, API-spec exclusion, fill-vs-ask examples) | quick (static) | 82.4 | Gold |
| **5** | **same** | **deep** | **84.2** | **Gold (Certified)** |

At `deep` depth, the certified score went from **80.9 to 84–85** across rounds 1, 3, 4 and 5. Rounds 4 and 5 (85.0 and 84.2) are the same result within run-to-run variation. Like-for-like at `standard` depth, it went from **71.9 to 83.1**. The static lint, the only part identical on every run, went from **58.3 to 82.5**.

`deep` and `standard` scores are not directly comparable: `deep` adds a Monte Carlo robustness score that `standard` does not measure.

## 1. What PluginEval is

PluginEval scores a Claude Code skill or plugin from 0 to 100 using up to three layers:

| Layer | What it does | Cost | Runs at depth |
|---|---|---|---|
| **Static lint** | Regex and heuristic checks on `SKILL.md`: frontmatter, trigger phrasing, length, headings, code blocks, references, anti-patterns | No model calls, under 2 s | quick, standard, deep |
| **LLM judge** | 4 calls: Haiku tests triggering from the description alone; Sonnet rates orchestration fitness, output quality and scope | 4 calls | standard, deep |
| **Monte Carlo** | Generates 15 trigger prompts and runs the skill 50 times, measuring activation, consistency, failure rate and token use | ~51 calls | deep (50 runs), thorough (100 runs) |

The layers are blended into 10 weighted dimensions: triggering accuracy 25%, orchestration fitness 20%, output quality 15%, scope 12%, progressive disclosure 10%, token efficiency 6%, robustness 5%, structural completeness 3%, code templates 2%, ecosystem coherence 2%. Each anti-pattern found removes 5%. Badges: Platinum ≥ 90, Gold ≥ 80, Silver ≥ 70, Bronze ≥ 60.

> PluginEval's own docs state that the judge and Monte Carlo layers are **experimental and not validated against human labels**. Treat the score as a guide, not a verdict.

## 2. How it was applied to this plugin

### 2.1 Plugin directory vs. skill directory

Pointing PluginEval at the plugin root (`software-engineering-system/`) always runs **static only** (55.4 at baseline), whatever depth is requested. To get the judge and Monte Carlo layers we evaluated `skills/feature-spec/` directly. Since the plugin ships one skill, the skill score is effectively the plugin score.

### 2.2 Round 0 — baseline (58.3 static, 71.9 standard)

| Static sub-score | Value | Why |
|---|---|---|
| frontmatter_quality | 0.41 | Description said "Use **it** when…"; the trigger regex only accepts "Use when…" |
| orchestration_wiring | 0.75 | Baseline worker score; no explicit input/output wording |
| progressive_disclosure | 0.75 | 203 lines, plus one file in `references/` |
| structural_completeness | 0.25 | No fenced code blocks, no `## Example` or `## Troubleshooting` heading |
| token_efficiency | 1.00 | Few MUST/NEVER/ALWAYS, no repetition |
| ecosystem_coherence | 0.50 | No related/companion skills referenced |
| harness_portability | 1.00 | `SKILL.md` is over the 8 KB cap but not flagged, because it has a `references/` folder; no Claude-specific tool references |

**Anti-pattern:** `MISSING_TRIGGER`, caused only by the word "it" in "Use it when". It cost points twice: in frontmatter quality and as a 5% penalty.

The judge showed the skill already **worked** well: triggering F1 = 1.0 on 10 test prompts, output quality 0.78, orchestration and scope 0.75 each.

### 2.3 Round 1 — mechanical fixes, then deep run (80.9, Gold)

| Change | Static score after |
|---|---|
| "Use it when" → "Use when" | 67.0 (Bronze) |
| + `## Example` (one user story with Gherkin acceptance criteria) and `## Troubleshooting` table | 74.3 (Silver) |

The `deep` run then certified the skill at **80.9 Gold**: 50/50 Monte Carlo runs activated with no errors (robustness 1.00), triggering 0.91, output quality 0.90.

It also found one **missed trigger**: *"Create a detailed requirements document for our new analytics feature…"*. The description never said "requirements document".

### 2.4 Round 2 — content improvements (79.9 standard)

Chosen because they improve the skill itself, not only the score:

1. **Broader, accurate description** that covers "feature spec", "requirements document", turning a rough idea into stories, and readiness checks. This closes the missed trigger.
2. **"Inputs and output" section** near the top of `SKILL.md`: what the skill accepts, what it returns (a draft spec or a readiness verdict), and what it does not do.
3. **Worked example spec** in `references/example-feature-spec.md`: a complete 14-section password-reset spec, including provisional entries, open questions and a partly ticked Definition of Ready.

The static score rose to 80.0. The judge's notes on this run raised three points:
- The **review output format was unspecified**.
- The skill did not say clearly **when to fill a gap vs. raise an open question**.
- There was one **false positive**: "What's the best design pattern for a notification system?" was predicted to trigger the skill.

### 2.5 Round 3 — judge recommendations applied (83.1 standard, Gold)

| Recommendation | Change in `SKILL.md` |
|---|---|
| Review output format unspecified | Added a Markdown template for reviews: verdict, what is solid, gap table with "Blocks a Must story?", next steps |
| Fill a gap vs. ask | Added a rule: fill only what follows from stated facts or agreed decisions; business choices go to §13 Open Questions, with an optional **⚠ provisional** proposal |
| False positive on technical design | Added "Not for technical design, architecture, or implementation questions." to the description |

**Round 3 results (standard):**

| Layer | Round 0 | Round 3 |
|---|---|---|
| Static | 0.583 | **0.809** |
| LLM judge | 0.820 | **0.845** |
| Composite | 71.9 Silver | **83.1 Gold** |

| Dimension | Weight | Round 0 | Round 3 | Grade |
|---|---|---|---|---|
| Triggering accuracy | 25% | 0.78 | **0.89** | B+ |
| Orchestration fitness | 20% | 0.75 | **0.86** | B |
| Output quality | 15% | 0.78 | 0.78 | C+ |
| Scope calibration | 12% | 0.75 | 0.75 | C |
| Progressive disclosure | 10% | 0.75 | 0.75 | C |
| Token efficiency | 6% | 1.00 | 0.99 | A+ |
| Robustness | 5% | — | — | needs `deep` |
| Structural completeness | 3% | 0.25 | **0.90** | A− |
| Code template quality | 2% | — | — | not measured by any layer |
| Ecosystem coherence | 2% | 0.50 | 0.50 | F |

**What the judge said in round 3:**
- **Triggering: perfect (F1 = 1.0).** All five spec prompts triggered, including "create a requirements document". All five technical prompts were correctly rejected: DB choice, webhook code, production debugging, schema design and RBAC.
- **Orchestration 0.75 → 0.85:** credited the explicit input/output contracts and the absence of tool or agent coordination.
- **Output quality:** credited the "fill vs. ask" discipline, the ⚠ provisional proposals and the exact review template. Its remaining concern is that the skill gives little guidance on *how* to judge readiness beyond pointing at §14. That checklist lives in the template file, which the judge cannot see.

### 2.6 Round 3 — deep re-certification (83.7, Gold)

| Dimension | Weight | Round 1 deep | Round 3 deep |
|---|---|---|---|
| **Composite** | | 80.9 | **83.7** |
| Triggering accuracy | 25% | 0.91 | 0.93 |
| Orchestration fitness | 20% | 0.77 | 0.86 |
| Output quality | 15% | 0.90 | 0.92 |
| Scope calibration | 12% | 0.75 | 0.75 |
| Progressive disclosure | 10% | 0.75 | 0.75 |
| Token efficiency | 6% | 0.44 | 0.44 |
| Robustness | 5% | 1.00 | 1.00 |
| Structural completeness | 3% | 0.85 | 0.90 |
| Ecosystem coherence | 2% | 0.50 | 0.50 |

- **Monte Carlo:** 50/50 runs activated, 0 errors, median about 107k tokens per run.
- **Judge triggering:** precision 1.0, recall 0.8. The one miss, *"Create requirements documentation … for the new checkout flow"*, is a judge prediction. The round-3 `standard` run triggered correctly on a near-identical prompt, so we treat it as run-to-run noise.
- **Judge notes:** the skill did not say what to do with a spec that does **not follow the template** (different section names, merged sections). This led to round 4.

**Where the remaining 16 points go** (points lost = weight × shortfall, renormalized):

| Dimension | Points lost | Recoverable? |
|---|---|---|
| Token efficiency | 3.4 | **No.** Monte Carlo counts every token of a full Claude Code session, including its system prompt and cache reads, against an 8,000-token cap. Pinned at 0 whatever the skill says. |
| Scope calibration | 3.1 | Only by splitting the skill (see below) |
| Orchestration fitness | 2.9 | Only by splitting the skill |
| Progressive disclosure | 2.6 | Partly: fixed in round 4 |
| Triggering accuracy | 1.8 | Mostly judge noise; the rest needs pushy keywords |
| Output quality | 1.2 | Already high |
| Ecosystem coherence | 1.0 | Only with companion skills |
| Structural completeness | 0.3 | Not worth chasing |

### 2.7 Round 4 — template to `assets/`, guidance for specs in other structures (82.5 static)

| Change | Why |
|---|---|
| Moved `references/feature-spec-template.md` → `assets/feature-spec-template.md` | The template is the skeleton copied into the output, which is the conventional purpose of `assets/`. Static scoring credits an `assets/` folder: progressive disclosure 0.75 → 0.90. |
| New `SKILL.md` subsection, **"Existing specs that use a different structure"** | Answers the round-3 judge note: map sections by content and show the mapping; keep the author's content without rewording agreed decisions; flag conflicts as open questions instead of resolving them; review readiness through the mapping. |

Static score: **80.2 → 82.5**, no anti-patterns.

### 2.8 Round 4 — deep re-certification (85.0, Gold)

| Dimension | Weight | Round 1 deep | Round 3 deep | Round 4 deep |
|---|---|---|---|---|
| **Composite** | | 80.9 | 83.7 | **85.0** |
| Triggering accuracy | 25% | 0.91 | 0.93 | 0.93 |
| Orchestration fitness | 20% | 0.77 | 0.86 | 0.86 |
| Output quality | 15% | 0.90 | 0.92 | 0.90 |
| Scope calibration | 12% | 0.75 | 0.75 | 0.75 |
| Progressive disclosure | 10% | 0.75 | 0.75 | **0.90** |
| Token efficiency | 6% | 0.44 | 0.44 | 0.44 |
| Robustness | 5% | 1.00 | 1.00 | 1.00 |
| Structural completeness | 3% | 0.85 | 0.90 | 0.90 |
| Ecosystem coherence | 2% | 0.50 | 0.50 | 0.50 |

- **The gain came from the deterministic static layer**, as projected: progressive disclosure 0.75 → 0.90 adds about +1.5 points. Judge and Monte Carlo scores were within normal run-to-run variation.
- **Monte Carlo:** 50/50 runs activated, 0 errors, median about 116k tokens per run.
- **Judge triggering:** precision 0.83, recall 1.0. One false positive: *"Write an API specification for the multi-language support endpoints"* was predicted to trigger. An API spec is technical design, which the skill excludes, but the description does not name it explicitly.
- **Judge output-quality notes:**
  - `SKILL.md` never lists the 14 section names. It names only §5, §13 and §14, so fidelity to the template depends on the model opening the template file.
  - The line between "follows directly" (fill in) and "needs sign-off" (open question) is still a judgment call. The judge's example was whether a 10,000-row export limit is obvious enough to state outright.
  - The review output format is "unambiguous", and the judge called it the strongest-specified behaviour.

### 2.9 Round 5 — round-4 judge follow-ups (82.4 static)

| Judge note | Change in `SKILL.md` |
|---|---|
| False positive on "Write an API specification…" | Description now reads "Not for API specifications, technical design, architecture, or implementation questions." |
| The 14 section names are not listed | "The template" section now lists all 14 sections (§1 Feature Summary … §14 Definition of Ready & Done) on one line |
| "Follows directly" vs. "needs sign-off" left to judgment | Four worked examples added to the fill-vs-ask rule: export permissions, link expiry, a 10,000-row export limit, and data retention after account deletion |

These changes target the judge's concerns, not the static rules, so the static score is essentially unchanged (82.5 → 82.4, a rounding effect in token efficiency).

### 2.10 Round 5 — deep re-certification (84.2, Gold)

| Dimension | Weight | Round 1 | Round 3 | Round 4 | Round 5 |
|---|---|---|---|---|---|
| **Composite** | | 80.9 | 83.7 | 85.0 | **84.2** |
| Triggering accuracy | 25% | 0.91 | 0.93 | 0.93 | **0.96** |
| Orchestration fitness | 20% | 0.77 | 0.86 | 0.86 | 0.77 |
| Output quality | 15% | 0.90 | 0.92 | 0.90 | **0.93** |
| Scope calibration | 12% | 0.75 | 0.75 | 0.75 | 0.75 |
| Progressive disclosure | 10% | 0.75 | 0.75 | 0.90 | 0.90 |
| Token efficiency | 6% | 0.44 | 0.44 | 0.44 | 0.44 |
| Robustness | 5% | 1.00 | 1.00 | 1.00 | 1.00 |
| Structural completeness | 3% | 0.85 | 0.90 | 0.90 | 0.90 |
| Ecosystem coherence | 2% | 0.50 | 0.50 | 0.50 | 0.50 |

**What the follow-ups achieved:**
- **Triggering was perfect (F1 = 1.0).** *"Write the OpenAPI specification for our REST API endpoints"* was correctly rejected, which confirms the API-spec exclusion works. All five spec, requirements-document and review prompts triggered. Schema design, code review, microservices architecture and backend design were all correctly rejected.
- **Output quality rose to 0.93**, the highest of any run. The judge called the fill-vs-ask heuristic "clear enough to apply well" and the review format "fully and precisely specified".

**Why the composite did not rise:** the judge's orchestration score fell from 0.85 to 0.75, costing about 1.6 points. This time it counted the fill-vs-ask rule as "a small internal decision rule". The rule is the same content it credited in rounds 3 and 4, so this is judge variation, not a regression.

**Judge truncation now affects new content.** The judge reads only the first 3,000 characters of `SKILL.md`. Its notes say the fill-vs-ask table "only covers two patterns" and that content "cuts off". The table actually has four rows, and the guidance for specs in other structures is present further down the file. This is a limit of the framework, not a gap in the skill: Claude reads the whole file when the skill is used.

**Monte Carlo:** 50/50 runs activated, 0 errors, median about 81k tokens per run.

**Conclusion:** the round-5 changes measurably improved the two dimensions they targeted (triggering and output quality), but the composite is flat. At 84–85, the remaining movement is dominated by judge variation and the pinned token-efficiency score. Further `deep` runs are unlikely to show meaningful change without structural changes such as splitting the skill.

**Option considered and not taken: splitting the skill** into `feature-spec` (write) and `feature-spec-review` (check readiness). The scope and orchestration rubrics favour single-purpose skills, and the two skills could reference each other, so this could reach roughly 86–90. We did not split because the gain depends mostly on subjective judge scores. It would also mean two skills to maintain with duplicated rules. Revisit only if the team wants separate write and review skills for their own sake.

## 3. Interpreting the results

**Strengths**
- **Precise triggering:** fires on spec, requirements-document and readiness requests, and stays out of technical design, coding and debugging.
- **Robust:** in the round-1 deep run, every Monte Carlo run produced a response with no failures.
- **Honest output by design:** the business-language rule, "fill vs. ask", ⚠ provisional content and open questions guard against invented requirements, which is the main failure mode for spec-writing tools.

**Low scores that reflect the framework rather than the skill**
- **Token efficiency at `deep` depth (F in round 1):** PluginEval benchmarks against about 8,000 tokens per run. Each Monte Carlo run is a full Claude Code session that writes a complete spec (median about 169k tokens), so this caps the deep score whatever the skill says.
- **Scope 0.75 and orchestration below 1.0:** the rubric's top marks are for "minimal surface area" and "pure worker" skills. This is intentionally one coherent authoring and review skill.
- **Ecosystem coherence 0.50:** there are no companion skills to link to yet.
- **Judge comments about missing guidance:** the judge reads only the first 3,000 characters of `SKILL.md` and none of the reference files.

**Why we stopped at 84–85 rather than chasing 95.** The maximum score this skill can reach is about 96.6, because Monte Carlo token efficiency is pinned at 0. Reaching 95 would need near-perfect subjective judge scores on every run, plus changes PluginEval's own guide lists but which would make the skill worse:
- making `SKILL.md` longer than 400 lines;
- "proactively" / "automatically" keywords that raise false triggers;
- extra code blocks in three or more languages;
- cross-references to skills that don't exist.

**Limits of the measurement**
- Judge scores vary between runs by a few points; the judge writes new test prompts each time.
- Monte Carlo "activation" only checks for a non-empty reply, and "consistency" is based on reply length, so a perfect robustness score is a weak signal.
- A Gold badge says the skill is well-formed and triggers correctly. It does **not** prove the specs it writes are good; that still needs human review of real outputs.

## 4. Cost

| Run | Model usage (tokens) |
|---|---|
| standard (each round) | ~105–145k Sonnet, ~25–50k Haiku |
| deep (round 1) | ~105k Sonnet, ~51k Haiku, **~8.4M Opus 5.5** (Monte Carlo) |
| deep (round 3) | ~105k Sonnet, ~51k Haiku, **~6.2M Opus 5.5** (Monte Carlo) |
| deep (round 4) | ~146k Sonnet, ~51k Haiku, **~6.4M Opus 5.5** (Monte Carlo) |
| deep (round 5) | ~105k Sonnet, ~50k Haiku, **~5.9M Opus 5.5** (Monte Carlo) |
| **Total, 4 deep runs** | **~27M Opus 5.5** |

The Monte Carlo layer runs through the `claude` CLI on whatever model the local Claude Code login defaults to. Here that was Opus, which made the deep run expensive. Use `quick` (free) or `standard` (4 calls) for routine checks, and keep `deep` for release certification.

## 5. Files changed

| File | Change |
|---|---|
| `skills/feature-spec/SKILL.md` | Trigger wording and broader description, including the API-spec exclusion; "Inputs and output" section with review format and fill-vs-ask rule plus worked examples; list of the 14 template sections; link to the worked example; "Existing specs that use a different structure" subsection; `## Example` and `## Troubleshooting` sections |
| `skills/feature-spec/assets/feature-spec-template.md` | Moved from `references/` (content unchanged) |
| `skills/feature-spec/references/example-feature-spec.md` | New: complete worked example spec |
| `README.md` | New template path; lists the example file |

## 6. How to reproduce

Prerequisites: Python ≥ 3.12, [uv](https://docs.astral.sh/uv/), and a Claude Code login (or `ANTHROPIC_API_KEY`) for the judge and Monte Carlo layers.

```bash
# Get only the plugin-eval package
git clone --depth 1 --filter=blob:none --sparse https://github.com/wshobson/agents.git
cd agents
git sparse-checkout set plugins/plugin-eval
cd plugins/plugin-eval
uv sync --extra llm

SKILL="<path-to>/software-engineering-system/skills/feature-spec"

uv run plugin-eval score "$SKILL" --depth quick                   # static only, free
uv run plugin-eval score "$SKILL" --depth standard                # + LLM judge (4 calls)
uv run plugin-eval score "$SKILL" --depth deep --output json      # + Monte Carlo (~55 calls)
uv run plugin-eval certify "$SKILL" --output markdown             # deep run + badge
uv run plugin-eval score "$SKILL" --depth quick --threshold 75    # CI gate: exit 1 if below 75
```

**Windows note:** the report printer crashes with `UnicodeEncodeError` on non-ASCII characters such as `→` when the console uses cp1252. This happens *after* all model calls finish, so the whole run is lost. Always force UTF-8 on Windows:

```bash
PYTHONUTF8=1 PYTHONIOENCODING=utf-8 uv run plugin-eval score "$SKILL" --depth standard --output json > result.json
```

PluginEval's report does not generate per-skill recommendations. Useful advice comes from two places:
- the judge's `quality_notes` and `reasoning` fields in the JSON output (`layers[].metadata`), which is where round 3's changes came from;
- the general guide `skills/evaluation-methodology/references/improving-scores.md` in the PluginEval package.

## 7. Recommended next steps

1. **Add a CI gate:** `plugin-eval score … --depth quick --threshold 75`. It is free and deterministic (currently 82.5), and catches regressions such as a lost trigger phrase or a broken template link.
2. **Re-certify at `deep` only before a release** (current: 84–85 Gold, rounds 4 and 5). Check which model the CLI will use first: each deep run here cost 6–8M Opus tokens.
3. **Review real outputs:** keep a small set of specs and reviews generated by the skill, including one from a spec in a non-template structure, and have a product owner rate them. This is the only true measure of output quality.
4. **Optional:** add a short "how to judge what blocks a Must story" note to the review workflow. This is the only judge note not yet addressed, and the §14 checklist in the template covers most of it.

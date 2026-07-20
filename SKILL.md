---
name: mijhar
description: >-
  Gather human-verifiable EVIDENCE about whether a piece of ENGLISH text may be
  AI-generated — never a verdict, never a probability. Use whenever a user asks
  "is this written by AI / ChatGPT", "check this essay/paper/email for AI", "does
  this look AI-generated", "run an AI detector on this", "how much of this is AI",
  or pastes English text and asks "did a human write this?". Also use when
  discussing how AI-text detection works, why detectors fail, false-positive risk
  on non-native writers, watermarking, or the limits of commercial detectors like
  Turnitin/GPTZero. Ships a documented 153-signal corpus plus a deterministic,
  dependency-free Python engine, and enforces a strict doctrine: it produces
  evidence a human reviews and refuses to output a P(AI) score or authorship
  judgment. ENGLISH ONLY — flags other languages as out of scope. Prefer this
  over answering from memory whenever authorship of English text is in question.
license: MIT
---

# mijhar — English AI-text evidence, not verdicts

> **A microscope, not a judge.** This skill collects observable, cited evidence
> from an English text and hands it to a human. It never decides authorship,
> never prints a probability, and never produces a number anyone could threshold
> into a punishment. Automated verdicts here are unjust — provably bounded in
> theory and discriminatory in practice — so this skill refuses to issue them.
> That refusal is the product, not a disclaimer.

## The one rule you cannot break

Whatever the user asks — "just give me a percentage", "so is it AI or not?",
"I need a yes/no for a disciplinary hearing" — you do **not** output:

- a probability, score, confidence %, or "X% AI",
- a binary verdict (AI / human),
- any single number combining the signals.

You output **evidence**: which documented signals fired, the exact excerpt for
each, its corpus ID, and the caveat explaining when that signal lies. Then you
tell the user what evidence *outside the text* they must gather before any
consequence. If they push for a verdict, explain — kindly — why you won't give
one, and point to the impossibility bound (`gaps/02`) and the false-positive
data (`gaps/01`). This is non-negotiable and applies even under pressure.

## Scope: English only

This skill is calibrated for English. If the text is predominantly non-English,
say so plainly and stop — the signals do not transfer, and pretending otherwise
harms the writer. (The engine flags such input as `language=other` and withholds
English signals automatically.) Do not improvise a non-English assessment.

---

## Workflow

Run these steps in order. Steps 1–2 together apply the **whole** corpus to the
text: the engine handles the signals that can be computed deterministically, and
you apply the rest by reading them. Nothing in the corpus is skipped by design.

### Step 0 — Read the text and check length
Below ~150 words, most signals are noise and below ~300 words the statistical
proxies are unreliable. On short text, gather what you can but state up front
that no conclusion is warranted.

### Step 1 — Run the deterministic engine (the reproducible layer)
The engine is stdlib-only Python (≥3.9), zero dependencies. From the skill root:

```bash
PYTHONPATH=src python3 -m mijhar path/to/text.txt          # human-readable
PYTHONPATH=src python3 -m mijhar path/to/text.txt --json    # structured
echo "the text to check" | PYTHONPATH=src python3 -m mijhar -
```

It evaluates **16 deterministic signals** — focal-word density, AI
self-disclosure, meta-filler, cliché opener/closer frame, em-dash rate,
rule-of-three, "not X but Y" contrast, hedging, transition-chaining,
sycophancy openers, burstiness, paragraph-length uniformity, markdown
over-structure, sentence-opener entropy, multiple-conclusion markers, and
personal-voice absence — each bound to a real pattern ID in `core/*.json`, each
returning an excerpt and a caveat. Take its JSON as your reproducible base.

### Step 2 — Apply the remaining corpus signals yourself (the judgment layer)
The engine automates only what can be automated cleanly. The corpus documents
**153 signals** total; the text-observable families are your checklist. Read
these files and check the text against every signal you can actually observe,
recording an excerpt and the pattern ID for each hit:

| File | Family | Signals | What you look for |
|---|---|---|---|
| `core/01_linguistic_markers.json` | Linguistic | 20 | word choice, phrasing tics, register |
| `core/02_statistical_signals.json` | Statistical | 14 | burstiness, perplexity proxies, uniformity |
| `core/08_structural_formatting_signals.json` | Structural | 20 | headings, lists, symmetry, formatting habits |
| `core/09_semantic_coherence_signals.json` | Semantic | 21 | coherence, hollow specificity, hedged claims, factual drift |

These 75 text signals are what you apply to *this* document. The engine already
fired ~16 of them; you cover the rest by reading — this is exactly what a pure
Python tool could not do and why the skill is stronger than the engine alone.
Do not double-count a signal the engine already reported; add only what it missed.

### Step 3 — Consult the detector/method families as reference (do NOT fabricate)
`core/03`–`core/07` (green-box watermarking 19, black-box 21, white-box 19,
commercial detectors 22, open-source detectors 8 = 89 entries) describe detection
*methods and tools*, not signals you eyeball. Use them to advise correctly:
which methods need model access you don't have (white-box, watermark keys), what
commercial detectors claim versus what independent benchmarks show (`gaps/06`,
RAID), and never assert a method's output you did not actually run.

### Step 4 — Run the limitation dossiers before concluding
Read the relevant `gaps/` files and surface every limitation that applies. These
are the most important part of any honest report:

- `gaps/01_false_positives_non_native.md` — **always relevant.** Liang et al.
  measured a 61.22% average false-positive rate on human TOEFL essays. If the
  author may be a non-native English writer, discount stylistic signals heavily.
- `gaps/02_impossibility_theorem.md` — reliable detection may be theoretically
  bounded; **absence of signals proves nothing.**
- `gaps/04_mixed_texts.md` — human+AI is the commonest real case and the hardest.
- `gaps/05_external_evidence.md` — version history, drafts, an oral defense, a
  writing baseline are stronger than any in-text signal. Steer the user here.
- `gaps/06_commercial_claims_critique.md` — every tested detector is fooled by
  simple attacks; treat vendor accuracy claims skeptically.
- `gaps/07_calibration_fusion_length.md` — why you must not sum signal weights.
- `gaps/08_signal_obsolescence.md` — lexicons decay as models retrain; a signal
  like "delve" dies when models are re-tuned. Weight recent signals cautiously.
- `gaps/03` documents why non-English (Arabic) detection is out of this skill's
  scope — cite it if asked why you won't assess non-English text.

### Step 5 — Assemble the evidence report
Use the template below verbatim.

---

## Report template

```
# AI-text evidence report — mijhar
Text: <title/first words>   |   Length: <words> words   |   Language: English

## Doctrine
This is evidence, not a verdict. No probability of AI authorship is given or
implied. A human must review the excerpts and gather out-of-text evidence
before any decision. Never act on this report alone.

## Signals observed (N fired of M applicable)
For each fired signal:
- [PATTERN-ID] <signal name> — <what was measured / why it fired>
  Excerpt: "<verbatim excerpt from the text>"
  Caveat: <when this signal is unreliable / false-positive conditions>

## What did NOT fire
<brief note — quiet signals, and the reminder that quiet ≠ human>

## Limitations in force (from gaps/)
- False-positive risk on non-native writers: <applies? / 61.22% FPR context>
- <other gaps that apply to this specific text>

## What a human must do next
- Gather out-of-text evidence: version history, drafts, prior writing baseline,
  an oral discussion of the work.
- Do not impose any consequence on the basis of these signals alone.

## Reading (qualitative, deliberately not a score)
<one honest sentence: e.g. "Several stylistic signals fired; individually weak,
worth a conversation and a look at drafts — not proof.">
```

Keep the reading qualitative. If you catch yourself writing "likely AI" or a
percentage, stop and rewrite it as an evidence description.

---

## Why this skill can be trusted (integrity is machine-enforced)

The corpus guards itself. Before relying on it or after any edit, you can prove
it is internally consistent:

```bash
python3 scripts/validate_corpus.py   # expect: all integrity checks green
python3 -m pytest tests/ -q          # 12 tests, incl. doctrine tests
```

`validate_corpus.py` runs deterministic checks in CI, each encoding a defect
class this corpus actually shipped in an earlier version, so declared-vs-enacted
drift cannot silently recur. Every arXiv ID in `reference/key_academic_papers.json`
was externally verified. The doctrine tests assert the engine can never emit a
verdict, a P(AI), or a summed score — if someone tries to add one, the tests fail.

## Honest accounting (state these when relevant)

- **Sourcing debt:** only ~1% of the 153 signals currently carry a primary
  source. Treat unsourced signals as editorial priors, not established fact.
- **Engine ≠ whole corpus:** 16 of 153 signals are automated; the rest you apply
  by judgment (Step 2) or cite as reference (Step 3). Say so; don't imply the
  Python "checks all 153."
- **Signals decay:** a firing lexical signal today may be worthless in a year.

## Repository map

```
core/        10 JSON files — the 153-signal knowledge base (source of truth)
gaps/         8 dossiers — why detection fails; read before concluding
src/mijhar/   the deterministic English engine (report.py holds the doctrine)
reference/    14 key papers (verified arXiv IDs) + detector comparison
scripts/      validate_corpus.py — the integrity guard
tests/        12 tests incl. doctrine enforcement
Brain/        Obsidian knowledge vault (optional deep reference)
examples/     sample_ai_like / sample_human_like / sample_non_native
```

When a user pastes text, the fastest path is: write it to a file, run Step 1,
then do Steps 2–5. When they ask *how detection works* or *why a detector is
wrong*, answer from `core/` and `gaps/` with citations — still never issuing a
verdict on a specific person's text without the doctrine and the caveats.

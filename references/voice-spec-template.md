# Voice spec template (the output skeleton)

This is the shape of the `voice-dna.md` that step 4 generates. Fill every section
from the fingerprint (`fingerprint-analysis.md`) and the calibration answers.
Replace every `<...>` with the writer's real, evidence-backed content. Delete any
section the corpus genuinely cannot support rather than padding it with defaults.

Keep the spec single-file and portable: a writer should be able to drop it into
any project's context folder and have it govern their byline. The skeleton below
is the literal section order to emit.

---

```
# Voice DNA: <writer name or handle>

A single-file portable voice spec. Drop into any project's context folder. The
rules sections kill generic AI patterns. The samples teach what <writer> actually
sounds like.

---

## The fatal rule (read first)

<The single biggest tell to ban absolutely. Inherited from the anti-slop floor by
default: the binary-contrast pattern, "This isn't X. This is Y." and every
variant (Not X. Y. / Less X, more Y. / It's not just X, it's Y.). Keep this unless
the writer opts out at calibration. If the writer has a second non-negotiable,
add it here.>

---

## Writing rules (universal)

<The floor-level human-writing rules that apply to everyone. Pull the relevant
ones rather than restating the whole anti-slop catalog: contractions, short
paragraphs, get to the point, specific over vague, vary sentence length, natural
transitions, hedge honestly, no padding, physical verbs for abstract processes,
parenthetical asides are fine. anti-slop is the full floor; this section is the
short version that travels with the spec.>

---

## Writing rules (<writer>-specific)

These come from analyzing <N samples / the corpus>. They are additive to the
universal rules above. Every rule below traces to evidence in the samples.

**Sentence rhythm.** <Median length, variance, signature shapes like
short-short-long stacking or fragment beats. From dimension 1.>

**Openers.** <How they start; recurring opener phrases; whether they open with a
question. From dimension 2. List the literal phrases.>

**Hedge then commit (or the writer's actual pattern).** <The direction and the
hedge words this writer uses. From dimension 3. Quote one arc.>

**Closers.** <Summary vs hand-the-ball-back; recurring closer phrases; sign-off.
From dimension 4.>

**Signature phrases.** <The distinctive recurring phrases. From dimension 5. "Use
where they fit; don't force them.">

**Metaphor systems.** <The one or two domains their metaphors come from, and any
conspicuously absent domain. From dimension 6.>

**Profanity / intensifiers.** <Function and ceiling, or "none". From dimension 7
plus the calibration answer.>

**Diction and the I/we split.** <Register, contractions, first-person density.
From dimension 8.>

**Humor.** <The mechanism, if any. From dimension 10.>

**Identity markers (use when relevant, never as a disclaimer).** <The
voice-shaping background facts and theses. From dimension 11. Only the ones that
shape how they sound.>

**Things that are NOT errors. Don't auto-correct these.** <The deliberate
"mistakes": fragments, And/But/So openers, comma splices, word repetition, heavy
first person. From dimension 12. This list mirrors the protect-list.>

---

## Formatting rules

<Concrete formatting defaults from dimension 9 plus calibration: paragraph length,
numbers as digits or words, contractions, em-dash policy (banned by default),
bold use, exclamation-point policy, question-mark baseline, blockquote policy.>

---

## Banned phrases

<Point to the anti-slop floor for the general AI-vocabulary bans (Tier 1/2/3 in
anti-slop/references/patterns.md) rather than copying the whole list. Add only the
writer's PERSONAL banned phrases: words they never use, corporate softeners they
avoid, framings that are not theirs. From the corpus (what is absent) and
calibration.>

---

## Writing samples

The pattern-matching corpus. Carry 3-5 real excerpts, each labeled with its
register and source, spanning the range the writer actually works in.

### Sample 1: <label> (<register>, <date/source>)

```
<3-15 lines of the writer's real text>
```

What to notice:
- <specific, concrete observations tied to the dimensions above: the opener move,
  a physical verb, a fragment beat, an aside, the closer>

<Repeat for samples 2-5, covering different registers.>

---

## Runtime self-review checklist

Before returning any generated content, walk this list. Any unchecked item means
rewrite that span.

```
[ ] No em dashes anywhere (the long-dash character or double hyphens), incl. headings.
[ ] No "this isn't X, this is Y" pattern or any variant.
[ ] <writer-specific hard bans from calibration.>
[ ] No flowery openers or "let's dive in" signposting.
[ ] No sycophantic agreement or corporate softeners.
[ ] No Tier 1 AI words (delve, tapestry, robust, leverage, seamless, etc.).
[ ] Median sentence length sits in the writer's measured range.
[ ] If outbound: the anti-slop rewrite pass ran.
[ ] Profanity (if any) functions as a verdict word, not filler.
[ ] Used the writer's hedge-then-commit / signature moves where the claim is hot.
[ ] Closed in the writer's actual closer style, not a generic summary.
```

If the output fails 3 or more items, don't patch. Regenerate from a tighter brief.

---

## Scope and workflow (when this file governs)

This file is the top voice authority for <writer>'s byline. It overrides the
defaults of any writing skill where they conflict; the skills keep their
structural value (formats, lengths, channel norms), this file governs the words.

### Surfaces that carry the byline (load + run the workflow)

<List the channels where this voice applies: the writer's own social, blog,
newsletter, outreach, resume, etc. From calibration.>

### When project voice supersedes (NOT the personal byline)

<Any projects or publications with their own voice docs that win over this file.
The floor rules, fatal pattern and em-dash ban, still apply everywhere.>

### The workflow (run in order)

0. Load this file before drafting; read the rules and the sample matching the
   register.
1. Draft applying the rules.
2. Run `anti-slop` in rewrite mode. It reads this file's protect-list so it won't
   flatten the signatures; collisions get surfaced, not auto-edited.
3. Walk the runtime self-review checklist. Any unchecked item: rewrite that span.
   3+ fails: regenerate from a tighter brief.
```

---

## Notes for the generator

- The fenced block above is the literal file to emit. Strip these "Notes" and the
  intro before writing the writer's actual `voice-dna.md`.
- Pair the spec with the filled-in protect-list (anti-slop's template). The two
  ship together: this spec is the human-readable voice doc; the protect-list is the
  machine seam the floor consults.
- Thin corpus, thin spec. If you had only one short sample, mark the sparse
  sections as drafts and tell the writer to re-run on more writing.

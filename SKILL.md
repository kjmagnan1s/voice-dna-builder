---
name: voice-dna-builder
description: >
  Build a personal voice spec from a writer's own samples, plus the matching
  protect-list for the anti-slop floor. Use when the user wants to capture their
  writing voice, onboard to anti-slop, create a "voice-dna" / voice profile /
  voice fingerprint, or set up a personal protect-list so de-slopping never
  flattens their signatures. Triggers on "build my voice", "voice onboarding",
  "capture my writing voice", "set up anti-slop for me", "make my voice spec".
  Four steps: gather a corpus, extract the fingerprint, calibrate with a few
  questions, generate the spec. Companion to the anti-slop skill.
version: 0.1.0
license: MIT
metadata:
  companion: anti-slop
  status: stable
---

# voice-dna-builder

Generates a single-file voice spec for one writer, from that writer's real
samples. The output is a portable doc any project can load, plus a protect-list
that pairs with the `anti-slop` floor so a generic de-slop pass never strips the
writer's genuine signatures.

The order matters: analyze the writing FIRST, ask questions SECOND. Most voice
tools open with a questionnaire, and people describe the voice they wish they had,
not the one they actually write in. The samples are the ground truth. Questions
are only for the calls the samples cannot settle.

## What it produces

Two files, written wherever the user wants them (default `~/.claude/`):

1. **`voice-dna.md`** — the voice spec. Structure follows the reference model in
   `references/voice-spec-template.md`: a fatal rule, universal + person-specific
   writing rules, formatting rules, banned phrases, a writing-samples corpus, a
   runtime self-review checklist, and a scope/workflow section.
2. **`protect-list.md`** — the filled-in version of the anti-slop template
   (`anti-slop/references/protect-list.md`): the specific signatures the floor
   must never strip from this writer's byline.

Both are plain markdown. The writer owns them and edits them over time.

## The flow

Run these four steps in order. Do not skip step 1 to a questionnaire.

### Step 1: gather the corpus (open-ended, no scraping assumed)

Ask the writer to paste or point to real samples. Range beats volume. Good
sources, in rough order of signal:

- dictation or voice-memo transcripts (unedited rhythm, the truest signal)
- published writing (blog posts, newsletter issues, essays)
- social posts (LinkedIn, X, threads) in their own words
- emails or DMs they are comfortable sharing
- anything else they have written, in any register

Do NOT assume scraping infrastructure (no firecrawl, no API pulls). The writer
pastes the text, or points to local files / a folder you can read with your file
tools. Aim for a few thousand words across at least two registers (for example,
one polished and one casual). If they offer only a single short sample, say so
plainly and note the spec will be thinner and should be revisited later.

Read the whole set before analyzing. The fingerprint emerges from the corpus as a
whole, not sample by sample.

### Step 2: extract the fingerprint (the dissection)

Run the analysis in `references/fingerprint-analysis.md` across the full corpus.
For every dimension, state the finding and quote 1-2 lines from the writer's own
samples as evidence. No quote, no claim: a dimension you cannot ground in their
text does not go in the spec.

Output a short fingerprint summary the writer can sanity-check before you
generate anything. This is the moment to catch a misread (you flagged a one-off
as a habit, or missed a tic). Let them correct it.

### Step 3: calibrate (AskUserQuestion, the few calls samples cannot settle)

Use AskUserQuestion here, and only here. This step is NOT the elicitation engine;
the samples already did that. Ask only the questions whose answer the writing
cannot decide on its own. Keep it to one round. Typical calls:

- **Default register.** Which sample best represents how they want to sound by
  default (polished / working / casual)? Offer the registers you actually found.
- **Profanity.** None / surgical (verdict-only, after a setup) / open.
- **Formality range.** How far the voice should flex between channels.
- **Em dashes and exclamation points.** Confirm the hard bans (the anti-slop floor
  bans em dashes by default; confirm exclamation policy).
- **Anything the corpus left genuinely ambiguous** (a phrase that might be a tic or
  might be a one-off; whether an identity marker belongs in the spec).

Recommend an option per question from what you saw in the samples. Do not invent a
register the corpus did not show.

### Step 4: generate the two files

Fill `references/voice-spec-template.md` from the fingerprint plus the calibration
answers. Then fill the anti-slop protect-list template from the same fingerprint.
Rules for generation:

- Every rule traces to evidence in the corpus or to a calibration answer. No
  imported defaults the writer did not exhibit or choose.
- Carry 3-5 real excerpts into the writing-samples corpus, each labeled with its
  register and a short "what to notice" list (see the template).
- The fatal rule and the em-dash ban are inherited from the anti-slop floor by
  default; keep them unless the writer opts out at calibration.
- Write the files to the chosen location. Show the writer where they landed and
  how to wire them in (load the voice spec for byline work; anti-slop reads the
  protect-list as its seam).

## After generation

- Point the writer at `anti-slop`: the floor strips general AI tells, this spec is
  the overlay that protects their signatures. They run together.
- Tell them the spec is alive. As they write more, new tics surface; re-run this
  flow on fresh samples, or hand a new sample to anti-slop's ingest mode.
- A spec built from one thin sample is a draft, not a fingerprint. Note it and
  revisit when more writing exists.

## References

- `references/fingerprint-analysis.md`: the dissection. The dimensions to measure
  and how to ground each one in the corpus.
- `references/voice-spec-template.md`: the output skeleton. The structure the
  generated `voice-dna.md` follows, section by section.

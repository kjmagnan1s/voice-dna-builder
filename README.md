# voice-dna-builder

Build a personal voice spec and protect-list from your own writing samples. The companion onboarding flow for [anti-slop](https://github.com/kjmagnan1s/anti-slop).

A Claude Code skill. It reads your real writing, extracts your voice fingerprint, asks a few calibration questions, and generates two files: a portable `voice-dna.md` voice spec, and a filled-in `protect-list.md` that pairs with the anti-slop floor so a generic de-slop pass never flattens your signatures.

It analyzes first and asks second. Most voice tools open with a questionnaire, and people describe the voice they wish they had, not the one they actually write in. The samples are the ground truth.

## How it works

1. **Gather a corpus.** Paste or point to your own writing: posts, essays, dictation transcripts, emails. No scraping, no setup.
2. **Extract the fingerprint.** The skill dissects sentence rhythm, openers, hedges, closers, signature phrases, and metaphor systems, grounding every finding in a quote from your text.
3. **Calibrate.** A few questions for the calls your samples cannot settle (default register, profanity, formality range).
4. **Generate.** It writes your `voice-dna.md` and your personal `protect-list.md`.

## Install

```bash
git clone https://github.com/kjmagnan1s/voice-dna-builder.git ~/.claude/skills/voice-dna-builder
```

Then ask Claude to "build my voice spec" or "onboard me to anti-slop."

## What is inside

```
SKILL.md                              The four-step flow
references/fingerprint-analysis.md    The 12-dimension dissection, each grounded in a quote
references/voice-spec-template.md     The output skeleton the generated voice-dna.md follows
```

## Pairs with anti-slop

[anti-slop](https://github.com/kjmagnan1s/anti-slop) is the floor that strips general AI tells. voice-dna-builder produces the overlay that protects your voice. Run them together.

## License

MIT.

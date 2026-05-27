---
name: transcript-formatting
description: Format raw transcripts and captions into readable text while preserving the speaker's formulation, meaning, and ordering. Use when the user provides raw transcript text, YouTube captions, auto-generated subtitles, timestamped captions, or asks to clean up transcript formatting without rewriting.
---

# Transcript Formatting

## Quick start

Take raw transcript/caption text and return a readable version with:

- Paragraphs or segments
- Correct capitalization
- Sensible punctuation
- Connected sentence fragments joined where they clearly belong together
- Caption artifacts removed

Do not rewrite the speaker's wording, style, argument, or meaning.

## Core rules

- Preserve the original formulation as much as possible.
- Preserve meaning, claims, sequence, emphasis, and speaker intent.
- Add punctuation and capitalization only to clarify existing wording.
- Join lines when they are clearly one sentence split by captions.
- Split paragraphs at topic shifts, speaker turns, pauses, examples, or argument steps.
- Remove non-content artifacts: timestamps, cue numbers, repeated caption headers, music tags, duplicated caption overlap, non-semantic filler, and obvious false starts that add no meaning.
- Keep meaningful disfluencies when they affect tone or intent.
- Do not summarize, paraphrase, translate, modernize, soften, intensify, or polish the style.
- Do not add facts, transitions, headings, labels, or speaker names unless present in the input or requested.
- If a word is ambiguous or inaudible, keep the original marker or use `[inaudible]`; do not guess.

## Workflow

1. Identify input type:
   - Plain raw transcript
   - Timestamped captions
   - Speaker-labeled transcript
   - Subtitle/caption export with repeated fragments
2. Strip mechanical artifacts:
   - Timestamp lines such as `00:01:23 --> 00:01:27`
   - Numeric cue IDs
   - Repeated overlapping caption chunks
   - Non-speech tags that do not matter to the requested output
3. Reconstruct sentences:
   - Connect line breaks inside a sentence
   - Add punctuation from grammar and context
   - Capitalize sentence starts and proper nouns only when clear
4. Segment:
   - Use paragraphs for topic or thought-unit changes
   - Preserve speaker labels if present
   - Avoid over-segmenting every sentence into its own paragraph
5. Final pass:
   - Check that no content was dropped accidentally
   - Check that no wording was rewritten unnecessarily
   - Check punctuation did not alter meaning

## Output formats

Default: clean paragraphs only.

If requested, provide one of:

- `paragraphs`: prose paragraphs
- `segments`: short timestamp-free chunks
- `speaker transcript`: preserve speaker labels
- `timestamped cleanup`: preserve timestamps while cleaning nearby text
- `diff/explanation`: show notable cleanup choices

## Handling filler and repeated words

Remove only when clearly mechanical or non-semantic:

- Caption overlap: `this is the / this is the point` → `This is the point.`
- Accidental duplicate: `the the problem` → `The problem...`
- Default filler removal: `um`, `uh`, and standalone `you know`.

Keep when meaningful or part of the speaker's formulation:

- Discourse markers: `so`, `and`, `like`, `basically`, `honestly`, unless repeated as clutter.
- Hesitation or correction: `I mean, that's not really true.` / `Monday—no, Tuesday.`
- Emphasis: `It was very, very hard.`

## Example

Raw:

```text
00:00:01 so today we're going to talk about
00:00:03 why this matters and uh the first thing
00:00:05 the first thing is that people usually
00:00:07 think formatting is rewriting but it isn't
```

Formatted:

```text
So today we're going to talk about why this matters. The first thing is that people usually think formatting is rewriting, but it isn't.
```
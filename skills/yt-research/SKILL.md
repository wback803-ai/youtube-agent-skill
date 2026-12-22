---
name: yt-research
description: >-
  Research a video from its primary source before anything is written: a cited
  brief of what the source actually says, then an independent fact check of the
  finished script. Use for history, mythology, scripture, science or any video
  that retells a text or a record - "research this", "what does the original
  say", "fact check my script", "is this accurate", "find the source".
allowed-tools: Bash(python3 ${CLAUDE_SKILL_DIR}/sourcekit.py *)
---
## Active channel profile

When working in the FUTELVO repository, read `profiles/futelvo/voice.md` before drafting or evaluating content. Outside this repository, read the creator's configured voice file if available. Apply the selected video's language and content pillar; do not assume English or force every pillar into every upload.


# yt-research

A retelling channel lives or dies on one promise: what you say happened is what the source says
happened. This skill keeps it. It works in two passes, and the second is done by someone who did
not do the first.

```bash
python3 ${CLAUDE_SKILL_DIR}/sourcekit.py index source.txt          # sections with line ranges
python3 ${CLAUDE_SKILL_DIR}/sourcekit.py find  source.txt "phrase"   # where the source says it
python3 ${CLAUDE_SKILL_DIR}/sourcekit.py show  source.txt "Canto XLV"
```

The tools live in this skill's folder. `${CLAUDE_SKILL_DIR}` is that folder in Claude Code; anywhere
it does not expand (claude.ai, Codex), use the folder this SKILL.md was loaded from.

## 1. Get the primary source

The text itself, not a summary of it and not a video about it. Prefer a public-domain translation
or the original record: Project Gutenberg, sacred-texts.com, archive.org, official transcripts.
Save it as plain text in the project and write down what it is: translator, year, edition, what it
leaves out. If the edition numbers its chapters differently from other editions, say so now, and
cite in this edition's numbering every time.

If the user cannot share or name a source, stop and say the video cannot be checked. Do not fall
back on memory and present it as the text.

## 2. The brief (`brief.md`)

Index the source, read the sections the video covers - in full, footnotes included - and write:

- **Events in order**, each with its section and line range: "Book III, Canto XLV, lines 32700-32790".
- **Words worth quoting**, short, with line numbers.
- **The careful list:** what is ambiguous, what the translator flags as a later insertion, what the
  source omits, and every famous detail that comes from a later retelling rather than this text.
  The script may mention those, but only as what they are ("later retellings add...").

The brief is what the script is written from. If it is not in the brief, it is not in the script.

## 3. The independent fact check (after the script is written)

Whoever wrote the script does not check it. Start a fresh agent that never saw the writing and give
it this, filled in:

> You are fact-checking a narration script against its source. You did not write it.
> Script: `<path>`. Source: `<path>`, lines `<a>-<b>` (`<edition>, <sections>`). Read those lines
> in full, footnotes included.
> For every factual claim (who did what, numbers, names, order of events, speech), return one row:
> `| Para | Claim | Verdict | Evidence (line numbers, short quote) |`
> Verdicts: SUPPORTED (the source says it) · NOT IN SOURCE (invention or later tradition; say which
> if you know) · CONTRADICTED (the source says otherwise) · OVERSTATED (true in spirit, stronger or
> more specific than the text) · FLAGGED (the source has it, but the editor calls the passage
> spurious).
> No line number, no SUPPORTED. Paraphrase is fine; changed meaning is not. Also list anything the
> script leaves out that would mislead a viewer. End with the count of each verdict.
> Write the table to `factcheck.md`. Do not edit the script.

**Gate:** nothing is recorded until `factcheck.md` has no CONTRADICTED, and every NOT IN SOURCE,
OVERSTATED and FLAGGED claim is fixed or said plainly in the narration.


## FUTELVO football research workflow

For real-world football videos, use this workflow in addition to the source-based process above.
Do not treat a general web summary, a fan account, a search snippet, or an unsourced social post as
proof of a match fact.

### 1. Define the exact event

Before researching, identify the competition, season, teams, match date, and whether the video is
a preview, live update, recap, history, or analysis. Resolve date and time-zone differences before
writing. If the event or season is ambiguous, ask for clarification rather than choosing one.

### 2. Prefer primary sources

Use the source closest to the fact being checked, in this order where available:

- Competition and governing-body records for fixtures, final scores, disciplinary decisions,
  official match reports, and competition statistics.
- Club and national-team channels for confirmed squad announcements, injuries, and statements.
- Official match data providers named by the competition for detailed statistics.
- Reputable independent reporting for context or facts not published by primary sources.

A club announcement can confirm what the club announced; it does not independently prove every
medical, transfer, or performance claim. Attribute statements to the speaker or publisher.

### 3. Keep an evidence ledger

For every material factual claim, record:

| Field | Required detail |
| --- | --- |
| Claim | One precise statement, not a bundle of claims |
| Source | Publisher and exact page or document title |
| Link | Direct URL to the supporting page |
| Published/updated | Date and time shown by the source, if available |
| Checked | Date the researcher accessed it |
| Evidence | Short quotation, table entry, or exact passage |
| Status | CONFIRMED, DISPUTED, UNVERIFIED, or OPINION |

For scores, line-ups, goals, cards, substitutions, and match dates, seek an official match record.
For statistics, preserve the provider's definition and units; do not mix providers as if their
definitions were identical. If reliable sources disagree, show the disagreement and do not choose
the more dramatic number.

### 4. Separate fact from analysis

Label tactical explanations, player ratings, predictions, and personal judgments as analysis or
opinion. A prediction is never a confirmed outcome. For previews, distinguish confirmed absences
from reports, expectations, and probable line-ups. For recaps, verify the final result and event
sequence before drafting.

### 5. Recheck time-sensitive claims

Check current fixtures, availability, transfers, standings, and breaking news close to publication.
A source can be authoritative but outdated. Record when it was checked and qualify information
that may change. Never describe a scheduled match as completed or a provisional result as final.

### 6. Gaming and simulated football

For FC/FIFA career mode and other football games, use supplied gameplay, screenshots, save data,
or creator notes as evidence. Clearly label in-game results and fictional career events. Do not
use real-world match records to fill gaps in a simulation, or present gameplay as real match footage.

### 7. Final publication gate

Before a FUTELVO football script is handed over:

- Every material factual claim has a direct source and a check date.
- Scores, dates, competition names, player names, and event order agree with the cited record.
- Statistics include their provider and definition when needed.
- Unverified claims are removed or explicitly qualified.
- Analysis and predictions are clearly distinguished from confirmed facts.

If these checks cannot be completed from accessible evidence, report what remains unverified.
Do not invent a source, a URL, a quotation, or a checked date.

## What to hand back

The brief, the source's line ranges, and the careful list. After the check: the verdict counts and
each claim that needs fixing, with the line that settles it.

## Before you hand it over

This skill drafts; you publish. End with the copy-ready block and one question: **post it as is,
or another pass?**

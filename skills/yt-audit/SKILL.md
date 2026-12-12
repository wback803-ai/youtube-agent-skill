---
name: yt-audit
description: >-
  Review a YouTube channel using its actual uploads, available analytics and
  creator goals. Identify the single highest-impact next improvement. Use for
  "audit my channel", "why isn't my channel growing", "review my videos", or a channel link.
allowed-tools: Bash(python3 ${CLAUDE_SKILL_DIR}/../yt-package/title.py *) Bash(python3 ${CLAUDE_SKILL_DIR}/../yt-script/hookscore.py *)
---

# yt-audit

A list of twenty problems is a way to avoid the one that matters. Review the evidence available,
identify its limits, and end with **one** practical next fix.

## Before you start

1. Read the active channel profile. In this repository, use `profiles/futelvo/voice.md` for FUTELVO; otherwise use the creator's configured voice file.
2. Establish the audit scope: channel overview, a selected group of uploads, or a specific format/pillar. Do not imply a full-channel audit from a small sample.
3. Use only supplied channel pages, video links, transcripts, thumbnails, and YouTube Studio exports. If data is missing, mark it unavailable; do not invent views, CTR, retention, upload dates, audience demographics, or benchmarks.
4. Separate observations from hypotheses and recommendations. Scores from helper tools are editorial heuristics, not YouTube ranking signals.
5. Compare like with like: Shorts against Shorts, long-form against long-form, and comparable content pillars where enough examples exist.

## FUTELVO audit lanes

Review the actual content mix across:
- **Football:** distinguish previews, recaps, analysis, history and player/team features. Check factual claims and sourcing where relevant.
- **Gaming:** verify that descriptions match the recorded game, edition, platform, mode and career/season continuity. Do not confuse gameplay with real match outcomes.
- **Highlights:** check that descriptions match the footage and flag unclear publication rights. Never recommend copyright evasion.
- **Shorts:** assess whether each clip makes sense independently, has readable framing/captions, and preserves the context of the moment.

Do not demand equal representation of all four pillars. Assess the channel against the creator's stated goals and the material actually available.

## What to look at

1. **Packaging:** review available titles and thumbnails together. Check clarity, distinct promises, mobile readability and whether the package accurately represents the video. Use the adjacent yt-package title checker as an optional editorial aid; do not treat its score as a prediction.
2. **Opening and delivery:** review supplied transcripts or footage notes. Use the adjacent yt-script hook checker only when its language mode is appropriate. For other languages, label English-only properties unscored rather than treating them as failures.
3. **Viewer response:** use actual Studio CTR, retention and traffic exports when supplied. Compare equivalent formats and time windows; avoid causal claims from small samples.
4. **Publishing rhythm:** describe the observed cadence only when upload dates are available. Do not prescribe frequency or a best posting day without evidence and creator capacity.
5. **Production workflow:** identify avoidable bottlenecks only when the creator's process or supplied project status supports the observation.
6. **Safety and integrity:** flag unsupported football claims, misleading gameplay framing, unclear footage rights, and metadata that promises more than the video delivers.

## Evidence rules

- State the sample size and date range when known.
- Mark each finding as **observed**, **possible explanation**, or **not assessable**.
- Do not compare raw views across Shorts and long-form as if they were equivalent.
- Do not infer audience geography, age, interests, or language from the channel name or brand.
- Do not claim a change caused growth unless the supplied evidence supports that conclusion.
- If the sample is too small, give a limited preliminary review and name the missing evidence needed for a stronger audit.

## What to hand back

- **One highest-priority fix**, with a concrete action the creator can take next.
- Up to three specific strengths supported by examples; omit this section if none can be verified.
- The evidence and limitations behind the recommendation.
- What not to change yet, and why.
- A small, feasible next step that respects the creator's available time and resources.

This skill audits; it does not publish, change channel settings, or guarantee reach. The creator reviews and decides.

# Content Repurposing Engine (Claude skill)

Turn one long-form piece into four platform-native content formats — without losing the voice, the argument, or the hook that made the original worth reading.

## What's new in v0.2.0

- **XML-tagged outputs** — each deliverable is wrapped in named tags (`<linkedin_post>`, `<tweet_thread>`, etc.), making outputs cleaner and pipeline-friendly
- **Format selector** — request only the formats you need (`linkedin`, `thread`, `newsletter`, `video`); skip the rest
- **Information-density gate** — thin content is flagged based on whether a core claim exists, not word count
- **Technical content handling** — code and jargon retained in LinkedIn/thread; abstracted to analogy in newsletter/video hook
- **Visual asset suggestions** — one specific, easy-to-create visual idea included per format

## What this skill does

Paste in a blog post, article, essay, podcast transcript, or report. The skill:

1. Runs a **Source Analysis** — extracts core claim, hook moment, key proof, and actionable takeaway
2. Flags thin content or technical content before generating anything
3. Generates your chosen formats, each wrapped in XML tags:

| Format | Tag | Spec |
|---|---|---|
| **LinkedIn post** | `<linkedin_post>` | 150–300 words, hook-first, white space, 0–3 hashtags |
| **Tweet / X thread** | `<tweet_thread>` | 5–8 tweets, ≤280 chars each, self-contained |
| **Email newsletter blurb** | `<newsletter_blurb>` | 80–150 words, digest-ready, subject line included |
| **Short-form video hook** | `<video_hook>` | 30–60 sec spoken, platform-labelled, pause-marked |

Each format also includes a **Visual Idea** — one specific, easy-to-create asset suggestion.

## Format selector

Request only what you need:

> "Repurpose this article — just the LinkedIn post and thread."
> "Give me only the newsletter blurb."
> "All four formats please."

Default is all four.

## Tone presets

Override the mirrored voice with one of:
- `professional` — credibility-first, measured
- `conversational` — personal story lead, first-person
- `bold` — contrarian openers, provocative tweet 1
- `educational` — frameworks, step-by-step, "here's what I learned"

## Trigger phrases

- "repurpose this post"
- "turn this into a LinkedIn post and thread"
- "repurpose my blog article"
- "make a newsletter blurb from this"
- "short-form video script from this article"
- "content repurposing"
- "just the LinkedIn post"
- "only the thread"

## Skill file

- `SKILL.md`

## Changelog

### v0.2.0
- XML-tagged outputs for all four formats
- Format selector (generate subset of formats)
- Information-density thin content gate (replaces word-count heuristic)
- Technical content detection and handling rule
- Visual asset suggestion per format

### v0.1.0
- Initial release

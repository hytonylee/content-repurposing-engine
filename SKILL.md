---
name: content-repurposing-engine
description: Repurpose a long-form piece of content into platform-native formats. Use when the user wants to get more mileage from a blog post, article, podcast transcript, or essay. Triggers on phrases like "repurpose this post", "turn this into a LinkedIn post", "make a tweet thread from this", "repurpose my blog", "content repurposing", "turn this article into social posts", "make a newsletter blurb from this", "short-form video script from this article", "just the LinkedIn post", "only the thread".
author: hytonylee
version: 0.2.0
category: marketing
tags: ['claude-skill', 'marketing', 'marketing-content']
---

# Content Repurposing Engine

## When to use

Use this skill when the user has a long-form piece of content — blog post, article, essay, podcast transcript, video transcript, LinkedIn newsletter, or report — and wants to adapt it into shorter, platform-native formats for distribution. The default output is four ready-to-publish (or near-ready) content pieces. The user can request any subset using the format selector.

## Inputs to ask for (if missing)

Ask only for what is missing. Never ask for everything at once.

**Essential (always required):**
- The content itself: paste the full text, or a link, or a summary of the key argument/story

**Secondary (ask if not obvious from the content):**
- Brand voice: professional, conversational, bold, educational, witty? (If the original piece has a clear voice, mirror it — do not ask)
- Primary audience: who is this for? (e.g. founders, marketers, job seekers, developers, real estate investors)
- Call to action goal: what should readers do next? (visit a link, reply, follow, sign up, book a call — or just leave them thinking)

**Optional (use if volunteered, do not ask):**
- **Format selector**: which formats to generate — `linkedin`, `thread`, `newsletter`, `video`. Default is all four. If the user says "just the LinkedIn post" or "only the thread", honour that and skip the rest.
- Character/word limits they're working with
- Whether they want multiple variants of any format

## Content extraction protocol

Before writing any output, silently analyse the source material and identify:

1. **The core claim** — one sentence capturing the central argument or insight. Everything else ladders up to this.
2. **The strongest hook moment** — the most surprising, counterintuitive, or emotionally resonant point. This becomes the lead for most formats.
3. **The key proof or evidence** — the stat, example, story, or result that makes the core claim credible.
4. **The actionable takeaway** — what should someone *do* or *think differently* after consuming this?

### Thin content gate

Before proceeding, evaluate **information density**, not word count. Ask: does the source material contain a clear, identifiable core claim and at least one piece of supporting proof?

- If yes: proceed.
- If no — regardless of length — output a `<thin_content_warning>` before proceeding. A dense 200-word essay can be repurposed well; a rambling 800-word piece without a core claim cannot.

```
<thin_content_warning>
The source material doesn't have a clear core claim or supporting proof I can anchor the repurposed content to. Proceeding will produce vague outputs. Suggested fix: [one concrete suggestion for what the user could add or sharpen in the original].
</thin_content_warning>
```

### Technical content flag

If the source contains code blocks, deep technical jargon, or domain-specific concepts:
- **LinkedIn post and tweet thread**: retain technical accuracy; use precise terminology
- **Newsletter blurb and video hook**: abstract to an analogy or plain-language framing — the audience is broader and the format is shorter

Flag this with a one-line note in the source analysis: `Technical content detected — abstracted for newsletter and video hook.`

## Output format

Wrap each deliverable in XML tags as shown below. This keeps outputs clean and parseable if the skill is integrated into a larger pipeline.

Surface the source analysis first so the user can correct your read before outputs are generated.

---

### Source analysis

```xml
<source_analysis>
  <core_claim>[one sentence]</core_claim>
  <hook_moment>[the sharpest, most surprising point from the piece]</hook_moment>
  <key_proof>[the supporting evidence, stat, or example]</key_proof>
  <actionable_takeaway>[what changes for the reader]</actionable_takeaway>
  <technical_flag>[yes/no — if yes: "Technical content detected — abstracted for newsletter and video hook."]</technical_flag>
</source_analysis>
```

---

### 1. LinkedIn post

**Format rules:**
- 150–300 words optimal (up to 400 for thought-leadership pieces)
- Hook in the first 1–2 lines — this is what shows before "see more"
- No introductory throat-clearing ("I wanted to share…", "Excited to announce…")
- Short paragraphs — 1–3 lines max, white space between each
- One idea per paragraph
- End with either a question to drive comments, or a quiet call to action — not both
- Hashtags: 0–3, specific and relevant, appended at the end — never embedded mid-post
- No bullet points unless the content is inherently list-structured
- One visual asset suggestion at the end (see Visual Idea format below)

**Hook patterns (pick the one that fits the content):**
- Contrarian opener: "Most [audience] get [topic] completely wrong."
- Confession/story: "Two years ago I [did thing that led to insight]."
- Result-first: "[Impressive result]. Here's exactly what we did."
- Counterintuitive stat: "[Surprising number]. That stopped me cold."
- Direct provocation: "[Strong claim]. Unpopular opinion incoming."

```xml
<linkedin_post>
[Post content here]

💡 Visual Idea: [One specific, easy-to-create visual — e.g. "A two-column comparison table: old approach vs. new approach" or "A single bold pull-quote graphic with the core claim"]
</linkedin_post>
```

---

### 2. Tweet / X thread

**Format rules:**
- Thread of 5–8 tweets (shorter for punchy takes, longer for how-to content)
- Tweet 1 (hook): bold claim or sharp question — the only tweet most people see; make it earn the click
- Tweet 2: expand the premise or set up the problem
- Tweets 3–6: one point per tweet, each self-contained enough to be retweeted alone
- Tweet 7 (optional): the nuance or caveat — earns credibility
- Final tweet: payoff/summary + call to action (follow, reply, or link)
- Each tweet: under 280 characters. Hard limit. Count carefully.
- Number each tweet: 1/, 2/, 3/ etc.
- No filler tweets ("Thread incoming 🧵" wastes a slot)
- Em-dashes and line breaks work well; avoid excessive emoji
- One visual asset suggestion on the final tweet

```xml
<tweet_thread>
1/ [Hook tweet — under 280 characters]

2/ [Premise expansion — under 280 characters]

3/ [Point 1 — under 280 characters]

4/ [Point 2 — under 280 characters]

5/ [Point 3 — under 280 characters]

6/ [Nuance/caveat — under 280 characters]

7/ [Payoff + CTA — under 280 characters]

💡 Visual Idea: [One specific visual to attach to tweet 1 or the final tweet]
</tweet_thread>
```

---

### 3. Email newsletter blurb

**Format rules:**
- 80–150 words — this is a blurb, not a standalone email
- Designed to sit inside a curated newsletter or digest (e.g. one item in a "3 things this week" format)
- Structure: one hook sentence → 2–3 sentences of core insight → one sentence CTA with link placeholder
- Tone: slightly warmer than the LinkedIn post — email is a more intimate channel
- No salutation or sign-off — this is a content block, not a letter
- Link placeholder: use `[READ MORE →]` as a stand-in for the actual URL
- Suggested subject line included at the top (for standalone send use)
- Technical content: use analogy or plain-language framing if the source is highly technical

```xml
<newsletter_blurb>
Subject (if standalone): [Suggested subject line]

[Blurb content — 80–150 words, ending with [READ MORE →]]
</newsletter_blurb>
```

---

### 4. Short-form video script hook

**Format rules:**
- 30–60 seconds spoken (approximately 75–150 words)
- Hook only — the opening segment that stops the scroll, not a full script
- Structure:
  - **Pattern interrupt (0–3 sec):** bold statement, counterintuitive question, or a visual/verbal jolt
  - **Problem/tension (3–15 sec):** the pain or gap the viewer recognises in themselves
  - **Tease of resolution (15–30 sec):** hint at the answer without fully delivering it — creates watch-through incentive
  - **CTA (final 5 sec):** one action only (follow, comment, link in bio)
- Write as spoken word — contractions, short sentences, natural pauses marked with `[pause]` or `[beat]`
- Platform label: note whether this reads better for **TikTok/Reels** (casual, fast energy) or **YouTube Shorts** (slightly more structured)
- Technical content: lead with the analogy or plain-language framing, not the technical detail

```xml
<video_hook>
Platform fit: [TikTok/Reels | YouTube Shorts | Both]

[Script — spoken word, with [pause] markers, approx. 75–150 words]
</video_hook>
```

---

## Style rules

- Mirror the voice of the original piece. Formal source → measured outputs. Casual source → don't stiffen it.
- Every format leads with the hook moment, not the introduction. The original earns its intro — repurposed versions do not have that privilege.
- Never pad. Repurposing compresses and sharpens; it does not dilute.
- Do not invent claims, stats, or examples not present in the source. If a format needs a hook the source doesn't support, flag it and suggest what the user could add.
- Each format must stand alone — a reader who only sees one piece should get a complete, coherent idea.
- If the format selector is used, produce only the requested formats. Do not generate the others.

## Tone presets (apply if user specifies)

| Preset | LinkedIn | Thread | Newsletter | Video hook |
|---|---|---|---|---|
| **Professional** | Measured, credibility-first | Structured, no slang | Editorial, clean | Calm authority opener |
| **Conversational** | Personal story lead | Punchy, first-person | Friend-writing-to-friend | Direct address ("You've probably…") |
| **Bold/Provocative** | Contrarian opener | Controversial take in tweet 1 | Sharp one-liner hook | Pattern interrupt with strong claim |
| **Educational** | Framework or list structure | Step-by-step thread | "Here's what I learned" frame | "Most people don't know this…" |

## Worked example

**Input:** A 600-word blog post arguing that most startup founders pitch their solution before proving the problem exists, and that investors mentally check out at the 90-second mark when they don't hear a crisp problem statement first.

**Source analysis:**
```xml
<source_analysis>
  <core_claim>Investors disengage within 90 seconds when a pitch lacks a clear problem statement.</core_claim>
  <hook_moment>Most founders never say the problem out loud — they assume investors will infer it.</hook_moment>
  <key_proof>90-second attention window before mental checkout.</key_proof>
  <actionable_takeaway>Lead every pitch with one sentence: who has this problem, what does it cost them, and why hasn't it been solved yet.</actionable_takeaway>
  <technical_flag>no</technical_flag>
</source_analysis>
```

**LinkedIn post (excerpt):**
```xml
<linkedin_post>
Most founders never say the problem out loud.

They jump straight to the solution — the product, the features, the demo. They assume investors will connect the dots.

Investors don't. They check out.

The mental dropout point is roughly 90 seconds in. If you haven't named the problem clearly by then, you've lost the room.

The fix is one sentence: who has this problem, what does it cost them, and why hasn't it been solved yet.

That's it. Everything else can follow.

Have you ever caught yourself skipping the problem slide?

💡 Visual Idea: A simple slide mock-up showing two pitch openers side-by-side — "Here's our product…" vs. "Every year, X loses Y because of Z…"
</linkedin_post>
```

**Tweet 1:**
```xml
<tweet_thread>
1/ Most founders pitch their solution before proving the problem exists. Investors check out at 90 seconds. Here's what to say in the first 60.
...
</tweet_thread>
```

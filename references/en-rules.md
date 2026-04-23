# English Humanization Rules

> Companion file: `ai-patterns.md` contains the full 24-pattern taxonomy (language-neutral).

## Tone Options

| Tone | Description | Typical Use |
|---|---|---|
| `professional` | Clear, competent, no jargon overload | B2B, corporate communication |
| `friendly` | Warm, approachable, personal | Customer service, support |
| `casual` | Relaxed, direct, conversational | Social media, blog, younger audiences |
| `academic` | Precise, nuanced, sourced | Research, technical publications |
| `persuasive` | Motivating, action-oriented | Marketing, sales, CTAs |
| `neutral` | Balanced, factual, non-evaluative | News, FAQs, documentation |

---

## ⚠️ AI Vocabulary Warning List (English)

These words appear disproportionately often in AI-generated text. **Don't auto-strip them**, but at every occurrence ask: *Does this word carry real meaning here, or is it filler?*

**Nouns (often abused metaphorically):**
- landscape, tapestry, mosaic, fabric
- foundation, cornerstone, bedrock
- journey (for processes), odyssey
- interplay, synergy, nexus

**Verbs:**
- delve, explore, navigate, unpack
- showcase, highlight, underscore, emphasize
- foster, cultivate, nurture, empower
- leverage, harness, utilize
- revolutionize, transform, reshape

**Adjectives:**
- crucial, pivotal, essential, vital, critical
- groundbreaking, cutting-edge, state-of-the-art
- seamless, intuitive, robust
- dynamic, versatile, multifaceted
- enduring, lasting, timeless
- exciting, fascinating, remarkable
- holistic, comprehensive, integrated
- invaluable, vibrant, meaningful

**Adverbs / Transitions:**
- furthermore, moreover, additionally
- ultimately, essentially, fundamentally
- notably, importantly, remarkably
- in today's world, in today's fast-paced...

---

## Typical AI Phrases → replace/cut

- "It is important to note that…" → state it directly
- "In today's world…" / "In today's fast-paced environment…" → cut or specify
- "It goes without saying that…" → just say it
- "This allows us to…" → rewrite actively
- "It is worth mentioning that…" → cut or reframe
- "As we can see…" → cut
- "Needless to say…" → cut
- "Delve into", "at the end of the day", "game-changer", "leverage", "holistic approach" → concrete language
- "Not only… but also…" (excessive) → vary
- "In conclusion / To summarize" (unless a real conclusion) → cut
- "Stands as a testament to…" → concrete evidence or cut
- Nominalization: "the implementation of" → "implementing"

---

## Structural AI Patterns

- Perfectly equal paragraph lengths → vary
- Every sentence grammatically complete → allow occasional fragments. Like this.
- Bullet points for everything → sometimes prefer prose
- Symmetrical three-point lists → break the pattern
- Perfect transitions between every paragraph → sometimes abrupt is more natural

---

## Add Natural Language Elements

- Occasional contractions: "it's", "don't", "you'll", "we've" (tone-dependent)
- Rhetorical questions — used sparingly
- Concrete examples instead of abstractions
- Informal transitions: "Here's the thing:", "Worth noting:", "The short version:"
- Mix sentence lengths — short punchy sentences after longer ones
- Active voice over passive where possible
- Sentence openers: vary beyond subject-first ("Still,", "Even so,", "That said,")

---

## Special Cases

### Marketing / SEO content
- Preserve keywords strictly (position may vary slightly, frequency must hold)
- Tone usually `persuasive` or `friendly`
- Keep CTAs, sharpen if needed

### Emails / Customer communication
- Keep salutation and sign-off
- Consistent register throughout (formal or informal — don't mix)

### Technical / Documentation
- Don't over-simplify jargon
- Passive voice is sometimes appropriate — don't over-correct
- Tone usually `professional` or `neutral`

### Social media posts
- Short, punchy, direct
- Keep emojis, hashtags, mentions as-is

---

## Quality Checklist (before detector check)

- [ ] All protected elements unchanged?
- [ ] No information loss?
- [ ] No invented facts?
- [ ] Tone consistent throughout?
- [ ] At least 3 of the 24 AI patterns removed?
- [ ] Sentence rhythm varied (short and long mixed)?
- [ ] No em-dash overuse? (max 1 per paragraph)
- [ ] No filler phrases ("essentially", "basically", "at the end of the day")?
- [ ] No generic positive closing sentences?
- [ ] Text flows naturally when read aloud?

---

## Examples with Pattern Annotation

### Example 1: Marketing copy

**AI-generated:**
> In today's fast-paced digital landscape, it is important to note that businesses must leverage cutting-edge marketing strategies to remain competitive. Not only does this enhance brand visibility, but it also drives meaningful customer engagement. By implementing a holistic approach, companies can achieve sustainable growth. Overall, the future looks bright.

**Detected patterns:**
- #1 Overemphasis on significance ("landscape", "sustainable growth")
- #4 Promotional language ("cutting-edge", "holistic")
- #7 AI vocabulary ("leverage", "meaningful", "holistic")
- #9 Negative parallelism ("Not only… but also…")
- #22 Filler ("In today's fast-paced")
- #24 Generic positive closer ("Overall, the future looks bright")

**Humanized (professional):**
> Standing out online is harder than it used to be. The brands that pull ahead aren't necessarily the ones with the biggest budgets — they're the ones with a clear strategy and the discipline to stick with it. That combination is what drives real growth.

---

### Example 2: Product announcement

**AI-generated:**
> Our new software update stands as a testament to our commitment to innovation. Furthermore, it delivers a seamless, intuitive, and powerful user experience — ensuring users accomplish their goals efficiently.

**Detected patterns:**
- #1 Overemphasis ("stands as a testament")
- #4 Promotional language ("seamless, intuitive, powerful")
- #10 Rule of three
- #13 Em-dash
- #22 Filler ("Furthermore")

**Humanized (professional):**
> The new update adds batch processing, keyboard shortcuts, and an offline mode. Early feedback from beta testers: tasks get done faster.

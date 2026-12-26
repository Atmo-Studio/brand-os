# Taglines: BRND-11
*Voice & Messaging, dimension 4 of 4*

**Fills:** Active Taglines table, Retired Taglines table

**Goal.** Two to five short lines, each compressing one pillar, each with a place to run. They're campaign copy that will be replaced, so aim for sharp and not for permanent.

## Upstream Dependencies

Messaging Pillars and Voice & Tone. If the pillars are unfinished, stop: "Taglines are the compression of your messaging pillars. Without pillars to anchor them, we're writing clever lines with nothing underneath. Let's finish pillars first."

## Context Check

`AskUserQuestion`, exact text:

```
Before we start, do you have any existing taglines or short phrases you've used? A website header, a social media bio, a pitch deck title slide, a phrase that shows up on your business card or email signature.
```

- I have something to share
- Starting fresh: no existing taglines

## Cover each of these

1. Lines used before: where they ran, how people reacted, and why any were dropped. Retired lines go on the page with the reason.
2. What customers say about their own situation, in words short enough to repeat. Phrases the team says out loud.
3. Lines, words or claims that are off limits, and why.
4. Where a line has to work first, and what limits that place sets.
5. Which pillar needs a line most.

**Then write.** Show two or three candidates per pillar, in different directions. Put the tension in the line, not the resolution. Ask which ones stop them and which feel false, and why. Pick the idea before polishing the words, then sharpen the finalists. A reaction that adds a new fact is worth another round.

## Gap Check

- Each line traces to a pillar, and the pillar's proof supports it.
- With a competitor's name swapped in, it breaks.
- A customer could say it to a friend, and it holds with no context around it.
- It follows the voice and vocabulary.
- If two lines share a pillar and another has none, say so.

`AskUserQuestion` options:
- Looks solid: write it
- Let me revisit [element]

---

## Fill Targets

| Field | Heading | Format |
|---|---|---|
| Active Taglines | `## Active Taglines` table | Table: Tagline \| Pillar \| Where it runs \| Since. Each tagline is connected to a specific pillar from BRND-10. "Where it runs" describes where and how it's being used (e.g., "Website hero," "Q3 launch campaign," "Social bio"). "Since" is a date: enables rotation tracking. |
| Retired Taglines | `## Retired Taglines` table | Table: Tagline \| Pillar \| Where it ran \| Retired \| Why. The first retired line replaces the `None yet` row. Preserves institutional memory: prevents reinvention of retired lines and captures the reasoning behind the rotation. |

*Active Taglines: every tagline traces to a pillar. No orphan taglines — if it can't connect to a pillar, it doesn't belong here. When the founder keeps one anyway, write `Open` under Pillar.*
*Active Taglines: "Since" enables rotation — a tagline active for 18+ months should be evaluated for staleness.*
*Retired Taglines: "Why" is the most useful column — it prevents the next person from proposing the same line.*

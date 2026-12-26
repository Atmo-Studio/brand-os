# Visual Identity: what the page holds at each phase

## Lifecycle Phase

BRND-7 is the *first step* toward a complete visual identity, not the identity itself. The page carries a phase marker so everyone (founder, designer, agent) knows what they're reading:

- **`brief`** — the identity hasn't been designed yet. The page is a constraint spec that the `visual-identity` skill builds from. This is where a first interview lands.
- **`developed`** — design rounds have produced an approved concept. The page's open forks are resolved; constraints reflect the chosen direction.
- **`delivered`** — the identity shipped (logo, palette, type, assets exist as decided artifacts). The page is the high-level entry point; specs live in the design file and the `brand/` library.

**Set the phase at the top of the page on every write.** On a fresh interview, it's `brief`.

**Re-run path:** if the page is `brief` or `developed` but the founder says the identity has since been designed or delivered ("we got our branding done," "the logo's finished"), don't re-run the interview from zero. Say: *"Since your identity has been designed, let's update this page."* Then: confirm which open forks were resolved and how, convert the winning decisions into decided constraints, refresh the guardrails against the delivered identity, and advance the phase marker. Without this, the page silently goes stale the moment real design work happens.

### What each section holds at each phase

**The section set never changes.** Heading skeletons are read-only, so every heading any phase will ever need ships at `brief` and stays there, empty if it has nothing yet. What changes across phases is what each section *holds*, not which sections exist.

| Section | `brief` | `developed` | `delivered` |
|---|---|---|---|
| Source of Truth | A link to a design file or brand folder that already exists, or `Open` | Links the working design file | Links the design file and the `brand/` library; the page becomes the entry point and the specs live there |
| Concept | The bet, stated as a hypothesis | The concept as approved: the chosen direction named, and what it turned out to be | Unchanged from `developed` |
| Personality → Visual Bridge | Drafted implications the founder reacted to | Refined where design proved an implication wrong | Stable |
| Decided Constraints | Only what the founder actually decided; the rest marked open | Grows as resolved forks convert into decided constraints | Complete: anchors named here, specs in the design file |
| Brand Motifs | Candidates, each labeled as one | Realized, rejected, or replaced: say which, and why, per motif | The motifs as shipped |
| System Logic | Mixed `decided` / `proposed` | Mostly `decided`; development resolves the proposals | `decided`; behavior here, detail in the design file |
| Guardrails | Brand-level hard don'ts + element-level don'ts | Refreshed against the approved concept; most survive unchanged | Refreshed against the shipped identity, the longest-lived content on the page |
| Direction Forks | One or two genuinely open either/ors | Each fork rewritten as its resolution: which direction won, and why | Historical record: never delete it; this is the provenance a later designer needs to understand why the identity is what it is |
| Assets | Pre-existing material, each marked deliberate or inherited; empty for a from-scratch brand | Adds what design development produced | The asset manifest: what exists, and where it lives |

**Three headings are deliberately phase-neutral.** `Concept` (not "Concept Hypothesis"), `Direction Forks` (not "Open Forks"), and `Assets` (not "Existing Assets") are named for what they hold across all three phases rather than for their `brief`-phase state. A heading that asserts a stage goes stale the moment the stage advances, and because it can't be renamed afterward the page would spend most of its life lying about its own contents.

**Never delete a section, including on a from-scratch brand.** Leave it empty. A brand with no pre-existing assets still reaches `delivered`, and a deleted heading can't be restored by any skill.

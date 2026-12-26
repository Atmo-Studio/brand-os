<div align="center">

# Brand OS

**A living brand that grows with you.**

[![Latest release](https://img.shields.io/github/v/release/Atmo-Studio/brand-os?label=release&labelColor=444444&color=1f1f1f)](https://github.com/Atmo-Studio/brand-os/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Atmo-Studio/brand-os/total?label=downloads&labelColor=444444&color=1f1f1f)](https://github.com/Atmo-Studio/brand-os/releases)
[![Stars](https://img.shields.io/github/stars/Atmo-Studio/brand-os?style=flat&label=stars&labelColor=444444&color=1f1f1f)](https://github.com/Atmo-Studio/brand-os/stargazers)
[![License](https://img.shields.io/github/license/Atmo-Studio/brand-os?label=license&labelColor=444444&color=1f1f1f)](./LICENSE)

![Brand OS](docs/brand-os_hero_2x1.png)

</div>

Brand OS is a modular brand operating system. It structures brand intelligence across the tools you already use into a shared system of principles, rules, and behaviors your team and agents can act on to create campaigns, assets, and product experiences.

It starts with a guided interview that captures what your brand stands for in a knowledge base you own. Your agents work from that knowledge base to weigh decisions, write in your brand's voice, and shape a visual identity any person or agent can build from.

## Install

In Claude Code, run both commands:

```
/plugin marketplace add Atmo-Studio/brand-os
/plugin install brand-os@atmo-studio
```

To receive new releases automatically, open `/plugin`, choose **Marketplaces**, then **atmo-studio**, and enable auto-update.

<details>
<summary><strong>Claude desktop app and Cowork</strong></summary>

Open **Customize**, then **Plugins**. Choose **Add marketplace**, enter `Atmo-Studio/brand-os`, and install Brand OS from it. Turn on **Sync automatically** to receive new releases.

</details>

<details>
<summary><strong>Manual install, for any agent</strong></summary>

Download the source code from the [latest release](https://github.com/Atmo-Studio/brand-os/releases/latest), unzip it, and copy what's inside into your agent's configuration folder (`.claude/` for most). Keep the folders together so the skills can reach their writing rules in `STYLE.md`.

To update, copy `skills/`, `agents/`, `expertise/` and `STYLE.md` again. Keep your own `SOUL.md`, and your own `STYLE.md` if you wrote one.

</details>

<details>
<summary><strong>Update by hand in Claude Code</strong></summary>

Run both commands in your terminal, in this order:

```
claude plugin marketplace update atmo-studio
claude plugin update brand-os@atmo-studio
```

</details>

<details>
<summary><strong>Move from a file to the marketplace</strong></summary>

Remove the Brand OS you installed from the file, so you don't run two copies. Then install it again with the steps above. Your brand stays where it is, in your own storage.

</details>

## Get started

Open a session and tell your agent:

1. **"Set up my workspace."** Your agent builds a home for each of your projects, one at a time.
2. **"Run brand discovery."** You talk through your brand one question at a time. Stop at the end of any section and pick up there next time.
3. **"Write this in our brand voice."** Your agent writes from the brand you documented. Ask "Does this fit our brand?" or "Build my visual identity" next.

**Starting a new workspace?** Copy [`SOUL.md`](https://github.com/Atmo-Studio/brand-os/blob/main/SOUL.md) into your agent's workspace instructions before you begin.

**Already have a workspace?** Leave `SOUL.md` out. Your own `CLAUDE.md` or `AGENTS.md` takes precedence.

## Modules

Brand OS is a complete agent workspace. Each module adds a layer to it, and every layer draws on the same brand.

### Core

Start here. Core sets up a workspace for your projects and gives your agent a personality and a way of working. Each session closes with a log, and a prompt for the next one when there's work left, so your work carries forward without being explained twice.

**Skills:** `workspace-setup`, `agent-persona`, `session-handover`

### Memory

Your brand's living record. A guided interview documents the brand across eleven dimensions, from purpose and positioning to voice, in storage you own. New hires onboard from it and agents read from it, so the brand no longer depends on you being there to explain it.

**Skills:** `brand-discovery`<br>
**Resources:** [Knowledge Base](https://www.notion.com/templates/brand-knowledge-base?clientBuildTarget=client)<br>
**Connections:** Notion, optional

### Worldview

Your brand develops conviction. Test a campaign or a partnership against what you've documented, write in the brand's voice, and brief a designer or another AI tool with the context they need. The judgment you carry becomes something your team can use when you're not in the room.

**Skills:** `brand-filter`, `on-voice`, `brand-brief`

### Identity

Your brand takes a visible form. You settle color, type, motifs and motion in rounds you can see, and they come together in a brand folder with a token library, a DESIGN.md and a standards sheet. Designers, developers and agents all build from that one source. If a designer already made your identity, it's kept exactly as it is.

**Skills:** `visual-identity`, `design-tokens`, `design-md`, `brand-library`<br>
**Agents:** `design-director`<br>
**Connections:** Figma, optional

---

See what's new in the [changelog](./CHANGELOG.md). Brand OS is free to use, modify, and build on under the [MIT license](./LICENSE).

Built by [Atmo Studio](https://atmo.studio).

Have a question or a feature request? Email [hello@atmo.studio](mailto:hello@atmo.studio).

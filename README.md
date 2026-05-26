# Chainmail Skill for Claude Code

A Claude Code skill that gives Claude deep knowledge of chainmail and chain maille jewelry — weave selection, aspect ratio math, ring suppliers, scale maille, and wearable garment construction (bra, halter top, bikini top).

## What's included

- **Weave quick-reference** — 20+ weaves with family, form, difficulty, and AR ranges
- **Ring sizing & AR math** — gauge charts, formulas, worked examples, springback by metal, cutting methods
- **Suppliers** — 25+ suppliers with gauge standard, cut type, metals, precious metals, and scale availability
- **Bra & halter top construction** — scale maille bra (full tutorial), ring-only bra (4-triangle method), contractions, 45° seaming, neckline gather, strap styles
- **Weave taxonomy** — M.A.I.L. family/form breakdown, attribute tags, notation (C/O/R), chainmailbasket.com reference
- **Weave specs** — detailed specs for specific weaves

Sources: *Chained* (Mojica), *Advanced Chain Maille Jewelry Workshop* (Karon), M.A.I.L. community database, Chainmailbasket.com, Ironskin.com, Chainmaillers.com, Back to Earth Creations.

## Installation

Add to `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "chainmail-skill": {
      "source": {
        "source": "github",
        "repo": "sh4dgun/chainmail-skill"
      }
    }
  },
  "enabledPlugins": {
    "chainmail@chainmail-skill": true
  }
}
```

Then run `/reload-plugins` in Claude Code.

## Triggers

The skill activates when you ask about chainmail, chain maille, jump rings, scale maille, weaves, aspect ratio, ring sizing, suppliers, or any wearable maille project (bra, halter top, bikini top, garment construction).

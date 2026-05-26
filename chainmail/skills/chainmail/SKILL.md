---
name: chainmail
description: >-
  Use whenever the user mentions chainmail, chain maille, jump rings, scale maille, or maille of any kind — including weave selection (Byzantine, Half Persian, European 4-in-1, Box, Dragonscale, etc.), ring sizing and aspect ratio (AR) math, gauge conversions (AWG vs SWG), materials (sterling silver, aluminum, copper, niobium), tools, suppliers, or exploring the weave taxonomy via M.A.I.L./mailleartisans.org.

  Also use for chainmail garment questions: bra construction, halter tops, bikini tops, scale maille cups, contractions (shaping/tapering), joining cups, tensioning chains, 45-degree bias seams, ring-only bra patterns, and any wearable chain maille project.

  Trigger on phrases like: "chainmail", "chain maille", "jump rings", "scale maille", "weave", "aspect ratio", "AR", "inner diameter", "Byzantine", "Half Persian", "European 4-in-1", "chainmail bra", "maille top", "scales and rings", "contractions in maille", "ring sizing", "maille supplier", "mailleartisans", "M.A.I.L."
---

# Chainmail Reference Guide

## Overview

Chainmail (also spelled chain maille) is the craft of linking jump rings — small metal loops — into interlocking patterns called weaves. This guide is sourced from two books (*Chained* by Rebeca Mojica and *Advanced Chain Maille Jewelry Workshop* by Karen Karon) and the M.A.I.L. community database at mailleartisans.org, which catalogs 2,000+ weaves.

## Tools & Materials

**Essential tools:** Two flat-nose (chain-nose) pliers for opening and closing rings. Round-nose pliers for coiled/spiral work. Flush wire cutters for making rings by hand.

**Metals:** Sterling silver (premium, tarnishes slowly), copper (soft, easy for beginners, patinas), aluminum (lightweight, colorful, budget-friendly), niobium (hypoallergenic, anodized colors), brass (warm tone, harder than copper), bronze (warm reddish-gold, harder than brass, good durability), titanium (extremely lightweight, hypoallergenic, high springback — ID will be significantly larger than mandrel diameter).

**Jump rings:** Buy from a specialty chain maille supplier who sells by inner diameter (ID). Avoid vendors who sell by outer diameter (OD) — the OD-to-ID conversion loses precision. Key suppliers: The Ring Lord (Canada, widest selection), Metal Designz (Canada), Creating Unkamen (USA, best precious metals), Aussie Maille (Australia), Toms Ringshop (Austria), WraithMaille (UK). For a full supplier comparison by country, gauge standard, metals, and scale availability, see `suppliers.md`. Making your own rings requires a mandrel and coiling wire.

## Weave Quick-Reference

| Weave | Family | Form | Difficulty | AR (16g AWG SS) | Notes |
|---|---|---|---|---|---|
| European 4-in-1 (E4-1) | European | Sheet/Chain | Beginner | 4.0–4.5 | Foundation of most European weaves; classic armor pattern |
| Box | European | Chain | Beginner | 3.5–4.0 | Modified E4-1; good second project |
| Japanese 12-in-2 | Japanese | Sheet | Beginner | 4.0–5.5 | Horizontal-links-vertical; flexible and flat |
| Byzantine | European | Chain | Intermediate | 3.5–4.2 | Box units linked with connector rings; very popular |
| Helm (Parallel) | Japanese | Chain | Intermediate | 3.5–4.5 | Captive/orbital rings sandwiched between smaller rings |
| Coiled | — | Chain | Intermediate | varies | Requires consistent tension; technique-dependent |
| Half Persian 3-in-1 (HP31) | Persian | Chain | Advanced | 4.5–5.0 | TE/AE distinction critical; mirror-image variant exists |
| Great Southern Gathering (GSG) | Persian | Chain | Advanced | 4.6–4.7 | Two rows of HP31S6 woven on the bias |
| GSG Sheet (HP31S6) | Persian | Sheet | Advanced | 5.0–5.1 | Vertical construction method; parallelogram-shaped ends |
| Arkham | Persian | Chain | Advanced | 5.4 | GSG variant; eye-rings alternate direction |
| Crotalus | Persian | Chain | Advanced | 4.6–4.7 | Persian weave; rows alternate sets of 2 and 3 rings |
| Viperscale | Persian | Chain | Advanced | 5.9–6.2 | Open, airy; elliptical profile |
| Elfweave | European | Chain | Advanced | 3.7 | Flat chain; AR-sensitive for stability |
| Elfsheet | European | Sheet | Advanced | 3.9–4.1 | Sheet form of Elfweave; front/back awareness required |
| Tiffany | European | Sheet | Advanced | 4.3–4.4 | Elfsheet variant; tighter, thinner, intricate |
| Interwoven 4-in-1 | European | Chain | Advanced | 4.3–4.4 | Two E4-1 strips woven together; TE/AE critical |
| Interwoven Sheet | European | Sheet | Advanced | 4.6–4.7 | Dense and flexible |
| Dragonback | Hybrid | Chain | Advanced | 4.9–5.0 | Hybrid weave |
| Persian Dragonscale | Hybrid | Chain | Advanced | 4.9–5.0 | Dragonback variant; differs only in closing |
| Scale Maille | — | Sheet | Intermediate | N/A | Metal scales + rings; two methods (traditional/linear) |

**AR column** = aspect ratio for 16g AWG sterling silver. For other gauges or metals, see `ring-sizing.md`.

## Decision Logic

```dot
digraph chainmail_routing {
    "User asks chainmail question" [shape=doublecircle];
    "Ring sizing, gauge,\nor AR math?" [shape=diamond];
    "Supplier, where to buy,\nor what a supplier carries?" [shape=diamond];
    "Bra, halter top,\nbikini top, or garment?" [shape=diamond];
    "Exact weave specs\n(specific ID, RPI, connection type)?" [shape=diamond];
    "Explore beyond\nthis weave list?" [shape=diamond];
    "Answer from\nthis file" [shape=box];
    "Load ring-sizing.md" [shape=box];
    "Load suppliers.md" [shape=box];
    "Load bra-halter.md" [shape=box];
    "Load weave-specs.md" [shape=box];
    "Load weave-taxonomy.md\n+ point to mailleartisans.org" [shape=box];

    "User asks chainmail question" -> "Ring sizing, gauge,\nor AR math?";
    "Ring sizing, gauge,\nor AR math?" -> "Load ring-sizing.md" [label="yes"];
    "Ring sizing, gauge,\nor AR math?" -> "Supplier, where to buy,\nor what a supplier carries?" [label="no"];
    "Supplier, where to buy,\nor what a supplier carries?" -> "Load suppliers.md" [label="yes"];
    "Supplier, where to buy,\nor what a supplier carries?" -> "Bra, halter top,\nbikini top, or garment?" [label="no"];
    "Bra, halter top,\nbikini top, or garment?" -> "Load bra-halter.md" [label="yes"];
    "Bra, halter top,\nbikini top, or garment?" -> "Exact weave specs\n(specific ID, RPI, connection type)?" [label="no"];
    "Exact weave specs\n(specific ID, RPI, connection type)?" -> "Load weave-specs.md" [label="yes"];
    "Exact weave specs\n(specific ID, RPI, connection type)?" -> "Explore beyond\nthis weave list?" [label="no"];
    "Explore beyond\nthis weave list?" -> "Load weave-taxonomy.md\n+ point to mailleartisans.org" [label="yes"];
    "Explore beyond\nthis weave list?" -> "Answer from\nthis file" [label="no"];
}
```

## Key Concepts

**Aspect Ratio (AR):** The ratio of a jump ring's inner diameter to its wire diameter (`AR = ID ÷ wire diameter`). Each weave requires a specific AR range. Too tight = rings won't seat; too loose = weave sags or distorts.

**TE vs AE connections (Through-the-Eye vs Around-the-Eye):** When two adjacent rings overlap, they form an "eye." A connecting ring can pass through the eye (TE, vertical plane) or wrap around it (AE, horizontal plane). HP31 and related weaves require precise TE/AE placement.

**Gauge standards:** AWG (American Wire Gauge) and SWG (Standard/British Wire Gauge) use different diameters for the same gauge number. Always confirm which standard your supplier uses before calculating AR. See `ring-sizing.md`.

**Speed weave (vs. ORAAT):** The baseline method is **ORAAT** (One Ring At A Time) — open one ring, seat it, close it, repeat. Speed weaving breaks a weave into its structure first: identify which rings are "inner" (active connectors — open these) and which are "outer" (passive holders — pre-close these), then load multiple pre-closed rings onto a single open ring before closing it. At least 2× faster once you know a weave well. **Key physical tip:** keep the open ring stationary and move the chain or work-in-progress around it — easier to control placement than trying to steer a loaded open ring into position. There is no one right speed weave method; if it works and saves time, it's correct.

**Inlay:** An image or pattern woven into a sheet weave by substituting rings of a different color in specific positions. Requires planning the design on graph paper or a tool like the Irregular Grid Painter (IGP) before weaving.

**Graduated maille:** Chainmail made with gradually increasing (or decreasing) wire diameter and/or inner diameter across the piece. Used to create tapered or shaped garments, graduated necklaces, or visual perspective effects.

## Design Tools & Online Resources

| Resource | URL | What it provides |
|---|---|---|
| M.A.I.L. | mailleartisans.org | 2,000+ weaves, community tutorials, AR data |
| Chainmailbasket.com | chainmailbasket.com | 1,600+ weave patterns with ring data and glossary |
| Chainmaillers.com | chainmaillers.com | Tutorials, AR charts, Maillepedia weave database |
| Irregular Grid Painter (IGP) | (search "IGP chainmail") | Grid-based pattern design for inlay work |
| Dragon Enchained | (search "Dragon Enchained chainmail") | Design resource and pattern tool |
| Mailleworks Graphpaper | (search "Mailleworks graphpaper") | Layout grid for planning sheet weaves |
| Tome of Weaves | (Joshua Diliberto's directory) | Curated weave directory with specs |
| Chainmaille Wiki | (search "chainmaille wiki") | Collaborative weave documentation |

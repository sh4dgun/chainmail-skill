# Chainmail Ring Sizing Reference

Source: *Advanced Chain Maille Jewelry Workshop* (Karon), Chain Maille Math chapter.

---

## Wire Gauge Diameter Chart

AWG (American Wire Gauge) and SWG (Standard/British Wire Gauge) use different diameters for the same gauge number. Always confirm your supplier's standard before calculating AR.

| Gauge | AWG Diameter (mm) | SWG Diameter (mm) |
|---|---|---|
| 12g | 2.05 | 2.64 |
| 14g | 1.63 | 2.03 |
| 16g | 1.29 | 1.63 |
| 18g | 1.02 | 1.22 |
| 20g | 0.81 | 0.91 |
| 22g | 0.64 | 0.71 |

*Diameters are rounded. Source: Karon, Wire Scale Comparison Chart.*

**Key difference:** A 16g SWG ring has a wire diameter of 1.63 mm — the same as a 14g AWG ring. Mixing up the standard means your AR calculation will be wrong.

---

## Formulas

### Aspect Ratio (AR)
```
AR = Inner Diameter (mm) ÷ Wire Diameter (mm)
```
AR is dimensionless — it's a ratio, not a measurement. This means you can mix gauge standards in the formula as long as you use consistent units (both in mm).

### ID from AR (to find what rings to buy)
```
ID = AR × Wire Diameter (mm)
```

### ID from OD (when vendor only provides outer diameter)
```
ID = OD − (2 × Wire Diameter)
```

### OD from ID
```
OD = ID + (2 × Wire Diameter)
```

**Vendor note:** Avoid suppliers who sell by OD. The OD-to-ID conversion produces fractional results that must be rounded, losing precision. Reputable chain maille suppliers (The Ring Lord, Blue Buddha, Metal Designz, C&T Designs) sell by ID, which represents the mandrel size used to make the rings.

---

## Worked Example: Interwoven 4-in-1 with 20g AWG

**Goal:** Find the right ring ID for Interwoven 4-in-1 using 20g AWG wire.

**Step 1 — Find the weave's AR**

From the Interwoven 4-in-1 jump ring chart (16g AWG sterling silver): AR = 4.3–4.4.
AR is just a ratio — it doesn't change when you switch gauges.

**Step 2 — Find 20g AWG wire diameter**

From the Wire Gauge Diameter Chart: 20g AWG = 0.81 mm.

**Step 3 — Calculate the target ID**

```
ID = AR × Wire Diameter
ID = 4.3 × 0.81 = 3.48 mm  (lower bound)
ID = 4.4 × 0.81 = 3.56 mm  (upper bound)
```

**Step 4 — Select available ring size**

Target: 3.48–3.56 mm. Select **20g AWG, 3.5 mm ID** rings.

---

## Worked Example: Same Weave, Different Standard (20g SWG)

**Step 1 — AR is the same:** 4.3–4.4 (ratio doesn't change by gauge standard).

**Step 2 — Find 20g SWG wire diameter:** 0.91 mm.

**Step 3 — Calculate**

```
ID = 4.3 × 0.91 = 3.91 mm
ID = 4.4 × 0.91 = 4.00 mm
```

**Step 4 — Select:** **20g SWG, 4.0 mm ID** rings.

---

## Inches-to-Millimeters Quick Reference

Common fractional inch sizes used by aluminum ring suppliers:

| Fraction | mm |
|---|---|
| 3/16" | 4.76 |
| 7/32" | 5.56 |
| 1/4" | 6.35 |
| 9/32" | 7.14 |
| 5/16" | 7.94 |
| 11/32" | 8.73 |
| 3/8" | 9.53 |
| 7/16" | 11.11 |
| 1/2" | 12.70 |

---

## AR Types

Four distinct AR concepts appear in chainmail references — knowing which one is being cited avoids confusion:

| Term | Meaning |
|---|---|
| **Minimum AR** | The tightest AR at which rings can physically be seated. Below this, subsequent rings cannot fit. |
| **Maximum AR** | The loosest AR before the weave collapses and cannot be manually corrected. |
| **General AR** | The comfortable working range — the weave holds its shape and has good flexibility. |
| **Structural AR** | A tighter sub-range within General AR. Less flexible, more rigid. Preferred when you want a stiff, structural result (e.g., armor, box clasps). |

Most AR references in tutorials give the General AR range. When a source says "AR 4.0–4.5" they usually mean the General AR.

---

## Springback

When wire is coiled on a mandrel and then cut, the rings spring open slightly — the finished **inner diameter is always larger than the mandrel diameter**. This is called springback, and it varies significantly by metal.

| Metal | Springback (approx.) | Notes |
|---|---|---|
| Titanium | 15–27% | Extreme springback; buy rings rather than making your own unless you have calibrated mandrel data |
| Bronze | 6–15% | Varies by temper (full hard > 3/4 hard > half hard) |
| Stainless Steel (304/316) | 8–12% | Hard temper; springback notable at small gauges |
| Brass | 5–10% | Half-hard temper typical for maille |
| Copper (half-hard) | 3–7% | Dead soft copper has minimal springback |
| Aluminum | 2–5% | Low springback; mandrel size is close to final ID |
| Sterling Silver | 4–8% | Varies by temper |

**Practical implication:** If you make your own rings, you need per-metal/per-gauge springback tables (chainmailbasket.com/rings.html has extensive data) or must measure finished rings. If you buy pre-made rings, the supplier's listed ID is already the finished ID after springback — use it directly in AR calculations.

---

## Ring Cutting Methods

How a ring is cut affects closure quality, which affects whether a finished ring lies flat or has a visible gap:

| Method | Closure type | Quality | Notes |
|---|---|---|---|
| **Saw cut** | `‖` (flat, parallel faces) | Best | Saw blade removes a thin kerf; faces meet flush. Standard for quality suppliers. |
| **Score-n-break** | `‖` (near-flush) | Good | Mark cut position with pinch cutters, then twist the ring off. Better closure than straight pinch. |
| **Shear cut** | `//` (angled faces) | Fair | Shearing action leaves angled faces; harder to close cleanly. |
| **Pinch cut** | `><` (pinched, pointed) | Poor | Wire pinches to a point; creates a sharp, uneven closure. Fine for practice, not ideal for finished work. |

Saw cut rings are worth the small price premium for presentable finished pieces. Pinch-cut rings from home-coiled wire are fine for learning a weave before buying better rings.

---

## Tips

- **When in doubt, go slightly larger.** A slightly too-large AR produces a looser, drapier weave. A slightly too-small AR may make it impossible to seat rings correctly.
- **Weave a test sample.** Before committing to a full bracelet or necklace, weave 1–2 inches with your chosen ring size to verify drape and stability.
- **Tumbling affects AR feel.** After tumbling, rings work-harden and the weave tightens slightly. If your weave feels stiff post-tumble, consider a slightly larger ID next time.

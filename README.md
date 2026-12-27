# 🥗 Nutrition Steroid

**Calories, protein and macros from standard equations.**

Built for home cooks, athletes and anyone planning meals: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Meals & shopping** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Nutrition Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Resting calories (Mifflin): Weight (kg) = 72, Height (cm) = 175, Age (years) = 34, Sex offset (+5 men / -161 women) = 5 → **1,648.75 kcal/day**
- Daily calories with activity: Resting calories = 1669, Activity factor (1.2-1.9) = 1.55 → **2,586.95 kcal/day**
- Body mass index: Weight (kg) = 72, Height (m) = 1.75 → **23.51 kg/m²**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/nutrition-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Meals & shopping board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Resting calories (Mifflin)** (kcal/day)
- **Daily calories with activity** (kcal/day)
- **Body mass index** (kg/m²)
- **Protein target** (g/day)
- **Water guide** (litres/day)
- **Macro calories from grams** (kcal)
- **Fibre target** (g/day)
- **Sugar in teaspoons** (tsp)
- **Meal cost per person** (€)
- **Grocery budget per month** (€/month)
- **Weeks to weight goal** (weeks)
- **Protein per meal** (g/meal)

## Honest limits

- Estimates from population equations (Mifflin-St Jeor and similar), not personal medical or dietetic advice. Needs differ with health conditions, pregnancy, medication and activity; consult a clinician or registered dietitian for personal targets.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.

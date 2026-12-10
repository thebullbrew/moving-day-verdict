![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Moving Day Verdict

**Live:** https://thebullbrew.github.io/moving-day-verdict/

Rent the truck, hire the crew, or book the pod? This tool prices all three roads honestly — your own hours at your own rate, expected breakage, tips, storage, and supervision time included — and stamps one verdict: RENT THE TRUCK / HIRE THE CREW / BOOK THE POD / CLOSE CALL.

## What it does

- **Three honest ledgers** — DIY truck (rental + fuel + supplies + help + your hours + expected damage), pro movers (quote + tip + packing + your supervision hours + insured damage exposure), and pod (container quote + storage months + your unhurried loading hours + reduced damage risk).
- **Break-even time-value solver** — the exact $/hr at which your time stops making DIY the cheap road.
- **Time-value sensitivity table** — the winner at $0–$100/hr, so you can see exactly where the truck stops being a bargain.
- **4 presets** (studio across town, 3-bed house, cross-state, flexible downsize), saveable cases in localStorage, and a copy-ready summary.

## The method

A "free" Saturday spent hauling a couch is not free. Every road is charged the same currency: cash out of pocket, plus your hours at the rate you set, plus damage priced as expected value (chance × cost). Pros get credit for insurance — their breakage exposure shrinks but never vanishes. The pod gets credit for a slower, calmer load. Whichever road is cheapest on that honest math wins; within $150, it's a CLOSE CALL and your back makes the decision.

## How to run

Open `docs/index.html` in any browser, or serve the `docs/` folder with any static host. Installable as a PWA and works offline. No backend, no accounts, no data leaves your device.

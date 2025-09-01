ScentOrbit Lab

Local-only perfume design tool using the fragrance wheel and olfactory pyramid. Sketch a formula in drops from your organ, then scale to bulk with cost and IFRA checks.

Setup

Use a local web server. One option:
python3 -m http.server 5174

Then open:
http://localhost:5174/scentorbit-lab/

Structure

Designer: Build formulas from your organ. Live Top/Heart/Base, coverage, cost, and IFRA status.
Organ: Browse the Fragrance Wheel and add materials. Set role, density, drop size, cost, allergens, IFRA cap.
Bulk Calc: Input batch ml, strength, overage, water. Get per-ingredient g/ml/%, alcohol/water, and cost. Export CSV or print.
Preferences: Export/Import all data, auto-save toggle, forget backup reference.
Help: Guidance, math, and tips.

Data

All UI text is in data/strings.json.
Fragrance Wheel families and subfamilies are in data/wheel.json.
Strengths and default densities in data/presets.json.
Your organ and formulas persist in browser storage. Use Export regularly.

Design

Light-only UI, Tailwind via CDN.
Text logo uses brand initial S in a rounded square.
Cards use soft borders and shadows. Layout is responsive.

Notes

If you need additional subfamilies or typical materials, extend data/wheel.json.
IFRA caps are entered as finished-product maximum percentages for your target category.

# Shade Ledger

The shortest walk is not always the shadiest. Shade Ledger lets you compare walking time and estimated open-sky time for two routes, then see when uncertainty makes the comparison inconclusive.

[Open the live demo](https://sharonbasovich.github.io/shade-ledger-innovate-impact/) (no sign-in), or download and open `index.html` locally. The demo uses fictional routes and runs in the browser without an API key.

## Try two cases

1. Start with **Midday**, **Steady**, and **±12 points** of shade uncertainty. The direct crossing takes **6.4 minutes**, with **5.9 minutes** of estimated open-sky time. The canopy loop takes **8.6 minutes**, with **2.4 minutes** of estimated open-sky time. The respective ranges, **5.2–6.4** and **1.3–3.4 minutes**, do not overlap under these assumptions.
2. Keep **Steady**, change the time to **Morning**, and set shade uncertainty to **±30 points**. The ranges now overlap: **4.2–6.4** minutes for the direct crossing and **2.3–7.5** for the canopy loop. The comparison cannot distinguish the routes across the selected assumptions. Measure both routes before drawing a conclusion.

## What the model can and cannot tell you

For each segment, the demo divides distance by walking pace and multiplies that time by the assumed share outside shade. The range varies each segment’s shade estimate by the selected number of percentage points, bounded at 0% and 100%. These are sensitivity bounds, not confidence intervals.

The distances and shade assumptions are fictional. This is not measured shade, UV or heat exposure, an accessibility assessment, or route or safety advice. A campus facilities team could validate the idea by timing both routes, observing shade in matched time slots over several days, and documenting accessibility separately before publishing guidance.

# Educational SMC Bot Terminal (SMC Simulation)

This is a small static demonstration of an "SMC" (Smart Money Concepts) terminal simulation.
It contains:
- index.html — the UI shell (included for convenience)
- style.css — terminal styling
- script.js — simulation logic for the "SIMULATE SMC SCAN" button
- SMC_Gold_Bot.mq5 — example MQL5 function/EA to execute trades based on fixed USD risk/profit

How to run locally:
1. Clone the repo.
2. Serve the files from any static server (or just open index.html in a browser).
   - With Python 3: `python -m http.server 8000` then open http://localhost:8000
   - Or open `index.html` directly in a browser.

What this PR adds:
- Small interactive scan simulation for learning/demo purposes.
- Clean terminal UI and simple log output.

If you'd like changes (persist logs, configure risk/reward, convert to React), tell me and I will prepare an update.
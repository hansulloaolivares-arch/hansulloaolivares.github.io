# Mining Command & Intelligence Portal ⛏️

High-tech industrial portal for Mining 4.0 client engagement.

## Stack
- Pure HTML5 + CSS3 + Vanilla JS (zero build step)
- Chart.js — analytics charts
- Lucide Icons — high-fidelity mining icons

## Modules
1. **Simulation Engine** — Komatsu/CAT fleet dashboard with live status
2. **Strategic Planning** — Phase & bench scheduling progress
3. **Cost Analytics** — OPEX fuel & energy charts vs BHP benchmarks
4. **AI Production Modeler** — Live inference bars + route optimization map + terminal log

## Run locally
```bash
cd static/mining
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy to GitHub Pages
```bash
git init && git add . && git commit -m "mining portal"
git branch -M main
git remote add origin https://github.com/USER/mining-portal.git
git push -u origin main
# Settings → Pages → main / root → Save
```

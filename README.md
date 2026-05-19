# x402 Bazaar Agent — landing page

Placeholder static site for the Milan AI Week 2026 hackathon. Deploy to Vercel and wire `/api/ask` to the real agent later.

## Deploy

```bash
cd milan-hackathon-demo
npx vercel        # preview
npx vercel --prod # production
```

No build step — Vercel serves `index.html` as-is.

## TODO
- Replace the simulated `ask()` log with a real `fetch('/api/ask')`
- Add `api/ask.py` (Vercel Python function) that calls `agent.run_agent(query)`

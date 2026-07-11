# Fable 5 — Living Mirror · Grove 01 (Real X Signals Edition)

**SOTA Dramatized X Live Broadcast Environment**  
Barcelona-Extropic aesthetic · dc-runtime · Real-time undercurrent detection from X API signals.

## Quick Start (Local / OBS)

1. Open `Fable 5 - Living Mirror.dc.html` in Chrome/Edge (or serve the folder).
2. Keyboard: `Space` play/pause · `R` restart · `1–5` phases.
3. **New: Real X Signal Ingestion** — Click **Real X** button (bottom bar) and paste JSON from Grok tools or the bridge script.
4. Use as OBS Browser Source (1920×1080) for live X broadcasts.

## Real X Signals Workflow

### During Live Stream
- Tell Grok: “Pull real signals for @EtaThermo / broadcast 1nxeLLzpWlRJX / last 2h”
- Grok returns ready JSON.
- Paste into Grove “Real X” button → undercurrent card, meters, logs, tension update live.

### Local Bridge (Optional Auto-Poll)
```bash
# Requires X Bearer Token (env X_BEARER_TOKEN)
node bridge.js --user EtaThermo --interval 90
# Outputs signal JSON to clipboard or ./signals/latest.json
```

## Deployed Live URL
After Vercel deploy: see GitHub Actions / Vercel dashboard for production URL.

## Structure
- `Fable 5 - Living Mirror.dc.html` — Main Grove stage (patched with real ingest)
- `support.js` — dc-runtime engine
- `uploads/FontsCustom/` — Barcelona-Extropic brand system
- `bridge.js` — Optional Node poller for real X API
- `docs/` — PDF + XLSX operational package

## Poetic Signature
> “Even in the Grove… sometimes the quietest exits speak the loudest.”

## License / Ownership
Kovach Enterprises / Genesis Conductor — Igor Holt (@EtaThermo)  
Built for X Live revenue infrastructure + Fable SOTA dramatization.

## Next
- Full X API v2 metrics (Elevated access)
- Chat ingestion bridge
- Agent MCP endpoints for Owl-Scribe etc.

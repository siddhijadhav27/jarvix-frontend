# Jarvix Frontend — Next.js 14

JARVIS-style arc reactor UI for the Jarvix AI crypto assistant.

## Setup

```bash
# 1. Copy this folder to your machine
cp -r jarvix-frontend/ /home/siddhi/jarvix-frontend/

# 2. Install dependencies
cd /home/siddhi/jarvix-frontend
npm install

# 3. Create env file
cp .env.example .env.local
# Edit .env.local — set your backend URL

# 4. Run dev server
npm run dev
# Opens at http://localhost:3000
```

## Environment Variables

Create `.env.local`:
```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

## Project Structure

```
src/
├── app/
│   ├── layout.tsx          ← Root layout, imports global CSS
│   └── page.tsx            ← Main dashboard page (assembles all components)
├── components/
│   ├── ArcReactor.tsx      ← Center heart — 4 rings, ticks, hexagon, JARVIX text
│   ├── Header.tsx          ← Top bar — brand, clock, status dots
│   ├── LeftPanel.tsx       ← Portfolio + market data + system load
│   ├── RightPanel.tsx      ← Neural router + last intent + holdings
│   ├── BottomBar.tsx       ← Diagnostics + command input + system status
│   ├── DataRow.tsx         ← Reusable key-value row
│   ├── ModelStatus.tsx     ← Neural router model rows
│   ├── DiagnosticBar.tsx   ← Animated progress diagnostic rows
│   └── CommandInterface.tsx ← Input + transmit + response display
├── hooks/
│   ├── useClock.ts         ← Live IST clock
│   ├── useUptime.ts        ← Session uptime counter
│   └── useJarvixAPI.ts     ← All backend API calls + WebSocket prices
├── utils/
│   └── animations.ts       ← countUp, arcFlash, fillBars, setPulseSpeed, generateTicks
└── styles/
    └── globals.css         ← ALL styles — tokens, layout, components, animations
```

## Backend Integration

The frontend connects to your existing FastAPI backend.

### Required endpoints (add to main.py):

```python
# Portfolio data
@app.get("/api/portfolio")
async def get_portfolio():
    return {
        "total_value": 100000,
        "change_pct": 2.4,
        "holdings": [
            {"asset": "BTC", "amount": 0.5, "value": 36542},
            {"asset": "ETH", "amount": 100, "value": 199795},
            {"asset": "SOL", "amount": 500, "value": 76200},
        ]
    }

# System health
@app.get("/api/health")
async def get_health():
    return {
        "neural_engine": 78,
        "intent_router": 45,
        "memory_cache": 62,
        "commands_total": 284,
        "pass_rate": 100,
        "redis_status": "CONNECTED",
        "learning_db": "ACTIVE"
    }

# WebSocket for live prices
@app.websocket("/ws/prices")
async def prices_ws(websocket: WebSocket):
    await websocket.accept()
    while True:
        prices = await fetch_live_prices()  # CoinGecko API
        await websocket.send_json(prices)
        await asyncio.sleep(10)
```

### Existing endpoint used:
- `POST /api/ai/chat` — already exists ✅

## Pulse Data Hooks (Future)

```javascript
// In page.tsx — connect pulse to real data
import { setPulseSpeed, setPulseColor } from '@/utils/animations'

// Fear & Greed Index → pulse speed
setPulseSpeed(fearGreedIndex / 100)   // 0-1

// Market sentiment → pulse color
setPulseColor(sentimentScore)          // 0-1
// 0.0–0.4 = bearish = red (#ff3355)
// 0.4–0.6 = neutral = cyan (#00d4ff)
// 0.6–1.0 = bullish = green (#00ff88)
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| next | 14.2.3 | Framework |
| react | ^18.3.1 | UI library |
| framer-motion | ^11.2.10 | Smooth animations (future use) |
| recharts | ^2.12.7 | Charts (future portfolio charts) |
| lucide-react | ^0.383.0 | Icons (future use) |
# Force rebuild

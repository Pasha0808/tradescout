# TradeScout

A comprehensive daily trade planning and journaling platform for traders.

## Features

- **Daily Trade Planner** — Plan your trading day with market bias, key levels, and expectations
- **Fundamentals Tracker** — Log economic calendar events (time, country, event, actual vs forecast)
- **Trade Journal** — Record trades with entry/exit, stop/target, reasoning, and R-multiple results
- **Performance Analytics** — Track win rate, total R, and identify patterns
- **Daily Review** — Structured reflection: what went well, what didn't, and how to improve

## Project Structure

```
tradescout/
├── frontend/          # Web interface
│   └── tradescout.html
├── backend/           # Java Spring Boot API (coming soon)
│   └── src/
│       └── main/
│           ├── java/com/tradescout/
│           └── resources/
├── README.md
└── .gitignore
```

## Tech Stack

**Current (v1 - Local):**
- HTML, CSS, JavaScript
- Browser localStorage

**Planned (v2 - Full Stack):**
- Frontend: HTML/CSS/JS (later React)
- Backend: Java + Spring Boot
- Database: PostgreSQL (Supabase/Neon)
- Hosting: Railway/Render

## Getting Started

### v1 - Local Version
1. Download `frontend/tradescout.html`
2. Open in any browser
3. Start planning and logging trades

### v2 - Full Stack (Coming Soon)
Instructions will be added once the backend is built.

## Roadmap

- [x] Daily trade planner UI
- [x] Trade journal with R-tracking
- [x] Local storage persistence
- [ ] Java backend API
- [ ] PostgreSQL database
- [ ] User authentication
- [ ] Portfolio dashboard
- [ ] Watchlist with alerts
- [ ] Earnings calendar integration
- [ ] Mobile responsive improvements

## License

MIT

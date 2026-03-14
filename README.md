# DSA Tracker Bot

A serverless Telegram bot that automatically tracks your competitive programming progress across **LeetCode**, **Codeforces**, and **AtCoder**. Built for DSA accountability groups — it polls platform APIs, logs new solves, maintains leaderboards, and keeps everyone honest.

> **Live Bot:** [@DSA_Machaya_bot](https://t.me/DSA_Machaya_bot)

---

## What It Does

- **Auto-tracks submissions** — Every 5 minutes, the bot polls LeetCode, Codeforces, and AtCoder APIs to detect new accepted solutions. No manual input needed.
- **Point-based leaderboard** — Easy = 1pt, Medium = 2pt, Hard = 4pt. Weekly, monthly, and all-time rankings.
- **DSA Roadmap** — 122 curated LeetCode problems across 20 topics (Arrays, Trees, DP, Graphs, etc.) with progress tracking.
- **Accountability features** — See who's solving and who's slacking. Streaks, daily summaries, weekly reports.
- **Group notifications** — Real-time messages in your Telegram group when someone solves a problem.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| **Runtime** | [Cloudflare Workers](https://workers.cloudflare.com/) (serverless, edge-deployed) |
| **Database** | [Cloudflare D1](https://developers.cloudflare.com/d1/) (managed SQLite) |
| **Bot Framework** | [grammY](https://grammy.dev/) (Telegram Bot API) |
| **Language** | TypeScript |
| **Deployment** | [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/) |
| **Scheduling** | Cloudflare Cron Triggers (every 5 min + weekly) |

### External APIs

| Platform | API Used |
|----------|----------|
| **Codeforces** | [Codeforces API](https://codeforces.com/apiHelp) (`user.status`) |
| **LeetCode** | [alfa-leetcode-api](https://github.com/alfaarghya/alfa-leetcode-api) (deployed on Render) |
| **AtCoder** | [Kenkoooo's AtCoder API](https://github.com/kenkoooo/AtCoderProblems) |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                 Cloudflare Workers               │
│                                                  │
│  ┌──────────┐     ┌──────────┐    ┌──────────┐  │
│  │ Webhook  │     │  Cron    │    │   D1     │  │
│  │ Handler  │     │ Triggers │    │ Database │  │
│  │ (Bot)    │     │ (Polls)  │    │ (SQLite) │  │
│  └────┬─────┘     └────┬─────┘    └────┬─────┘  │
│       │                │               │         │
└───────┼────────────────┼───────────────┼─────────┘
        │                │               │
        ▼                ▼               │
   Telegram API    ┌─────────────┐       │
   (Bot Commands)  │  Platform   │◄──────┘
                   │    APIs     │  (stores results)
                   ├─────────────┤
                   │ Codeforces  │
                   │ LeetCode    │
                   │ AtCoder     │
                   └─────────────┘
```

### How Polling Works

1. **Cron trigger** fires every 5 minutes
2. For each registered user × platform, the bot:
   - Fetches submissions since the last poll timestamp
   - Deduplicates against existing records (unique constraint on `user_id + platform + problem_id`)
   - Inserts new solves into D1
   - Sends a Telegram notification to the group
3. Rate limits are respected per platform:
   - Codeforces: 2.1s between requests (API limit: 1 req/2s)
   - LeetCode: 1.5s + retry logic for Render cold starts
   - AtCoder: 1s between requests
   - Telegram: 3.1s between group messages (limit: 20 msgs/min)

### Error Resilience

- Failed polls increment `error_count` per user-platform
- After 5 consecutive failures → warning message sent to group
- Exponential backoff: skip 2^(error_count) polling cycles (capped at 64)
- State persists across restarts via D1 `poll_state` table

---

## Bot Commands

### Registration
| Command | Description |
|---------|-------------|
| `/register <platform> <handle>` | Link your Codeforces/LeetCode/AtCoder account (validates handle exists) |
| `/unregister <platform>` | Unlink a platform account (preserves history) |

### Leaderboard & Stats
| Command | Description |
|---------|-------------|
| `/leaderboard` | All-time leaderboard with points |
| `/leaderboard weekly` | This week's rankings |
| `/leaderboard monthly` | This month's rankings |
| `/stats` | Your personal solve count & points breakdown |
| `/today` | Problems solved today by everyone |
| `/whoslacking` | Who hasn't solved anything today |
| `/streak` | Your current and longest solving streak (90-day window) |
| `/weekly` | Weekly summary (also auto-sent Sunday 9 PM IST) |

### DSA Roadmap
| Command | Description |
|---------|-------------|
| `/roadmap` | View all 20 topics with progress bars |
| `/topic <name>` | See questions in a topic with solved/unsolved status |
| `/settopic <name>` | Set your current focus topic |
| `/mytopic` | Show progress on your current topic + next unsolved problem |

### Other
| Command | Description |
|---------|-------------|
| `/reset confirm` | Reset all your submissions (irreversible) |
| `/help` | Show all commands |
| `/start` | Welcome message |

---

## Scoring System

| Difficulty | Points |
|-----------|--------|
| Easy | 1 |
| Medium | 2 |
| Hard | 4 |

**Platform-specific difficulty mapping:**
- **LeetCode** — Mapped from roadmap question difficulty; defaults to 1pt if not in roadmap
- **Codeforces** — Rating ≤1200 = Easy, 1201–1800 = Medium, >1800 = Hard
- **AtCoder** — Default 1pt per solve

---

## DSA Roadmap

20 topics with 122 curated LeetCode problems:

**Fundamentals (10 topics):**
Arrays & Hashing, Two Pointers, Sliding Window, Stack, Binary Search, Linked List, Strings, Recursion & Sorting, Bit Manipulation, Math & Geometry

**Advanced (10 topics):**
Trees, Heap/Priority Queue, Backtracking, Graphs, Dynamic Programming, Greedy, Intervals, Tries, Advanced Graphs, Advanced DP

---

## Database Schema

```sql
users              -- Telegram users with platform handles
submissions        -- Every accepted solve (deduped by user+platform+problem_id)
poll_state         -- Last poll timestamp + error tracking per user-platform
groups             -- Telegram group chats
group_members      -- User ↔ Group membership
topics             -- 20 DSA roadmap topics
topic_questions    -- 122 curated LeetCode problems linked to topics
```

See [`schema.sql`](./schema.sql) for the full schema and [`seed-roadmap.sql`](./seed-roadmap.sql) for the roadmap data.

---

## Project Structure

```
src/
├── index.ts                    # Entry point — webhook + cron handlers
├── env.ts                      # Environment type definitions
├── types/
│   └── index.ts                # Core types (User, Submission, Platform, etc.)
├── bot/
│   ├── index.ts                # grammY bot setup + command registration
│   └── commands/               # One file per command
│       ├── register.ts         # /register, /unregister
│       ├── leaderboard.ts      # /leaderboard [period]
│       ├── stats.ts            # /stats
│       ├── today.ts            # /today
│       ├── whoslacking.ts      # /whoslacking
│       ├── streak.ts           # /streak
│       ├── weekly.ts           # /weekly
│       ├── reset.ts            # /reset confirm
│       ├── roadmap.ts          # /roadmap, /topic, /settopic, /mytopic
│       └── help.ts             # /help, /start
├── db/                         # Database access layer
│   ├── users.ts                # User CRUD
│   ├── submissions.ts          # Submissions + leaderboard queries
│   ├── poll-state.ts           # Poll state tracking
│   ├── groups.ts               # Group management
│   └── roadmap.ts              # Topics + questions + progress
├── pollers/                    # Platform API polling
│   ├── index.ts                # Orchestrator — polls all platforms
│   ├── codeforces.ts           # Codeforces API integration
│   ├── leetcode.ts             # LeetCode API integration (alfa-leetcode-api)
│   ├── atcoder.ts              # AtCoder API integration
│   └── types.ts                # Poller interfaces
├── notifications/
│   └── telegram.ts             # Telegram message sending + formatting
└── utils/
    ├── format.ts               # URL builders, markdown formatting
    ├── time.ts                 # Timezone-aware date helpers
    ├── rate-limit.ts           # Sleep/delay helpers
    └── validate.ts             # Handle validation via platform APIs
```

---

## Setup & Deployment

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [Cloudflare account](https://dash.cloudflare.com/) (free tier works)
- Telegram bot token (from [@BotFather](https://t.me/BotFather))

### Step 1: Clone & Install

```bash
git clone https://github.com/Goodest-ai/dsa-tracker-bot.git
cd dsa-tracker-bot
npm install
```

### Step 2: Create Cloudflare D1 Database

```bash
npx wrangler login
npx wrangler d1 create dsa-tracker
```

Copy the `database_id` from the output.

### Step 3: Configure

Update `wrangler.toml` with your database ID:

```toml
name = "dsa-bot"
main = "src/index.ts"
compatibility_date = "2024-12-01"

[triggers]
crons = ["*/5 * * * *", "30 15 * * SUN"]

[[d1_databases]]
binding = "DB"
database_name = "dsa-tracker"
database_id = "YOUR_DATABASE_ID"

[vars]
WEBHOOK_SECRET = "your-random-secret-string"
```

Create `.dev.vars` for local development:

```
BOT_TOKEN=your-telegram-bot-token
GROUP_CHAT_ID=-your-group-chat-id
```

### Step 4: Initialize Database

```bash
# Apply schema
npx wrangler d1 execute dsa-tracker --file=schema.sql --remote

# Seed roadmap (20 topics + 122 questions)
npx wrangler d1 execute dsa-tracker --file=seed-roadmap.sql --remote
```

### Step 5: Set Secrets & Deploy

```bash
# Store secrets in Cloudflare
npx wrangler secret put BOT_TOKEN
npx wrangler secret put GROUP_CHAT_ID

# Deploy
npm run deploy
```

### Step 6: Set Telegram Webhook

```bash
curl "https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=https://dsa-bot.<your-subdomain>.workers.dev/webhook/<YOUR_WEBHOOK_SECRET>"
```

### Step 7: Add Bot to Group

Search for your bot's username in your Telegram group and add it. Send `/start` to verify.

---

## Development

```bash
# Local dev server (http://localhost:8787)
npm run dev

# Stream live production logs
npm run tail

# Apply schema changes
npm run db:migrate

# Test cron locally
curl "http://localhost:8787/__scheduled?cron=*/5+*+*+*+*"
```

---

## Cron Schedule

| Schedule | UTC Time | IST Time | Purpose |
|----------|----------|----------|---------|
| `*/5 * * * *` | Every 5 min | Every 5 min | Poll all 3 platforms for new submissions |
| `30 15 * * SUN` | Sunday 3:30 PM | Sunday 9:00 PM | Send weekly summary to group |

---

## Known Limitations

- **LeetCode cold starts** — The alfa-leetcode-api on Render free tier takes ~30s to wake up. The bot includes retry logic (3 attempts with 5s/10s/15s backoff).
- **LeetCode difficulty** — The `acSubmission` endpoint doesn't return difficulty. Only problems in the roadmap get proper Easy/Medium/Hard mapping; others default to 1pt.
- **Small groups** — Designed for groups of <50 users. For larger groups, polling would need batching.

---

## License

MIT

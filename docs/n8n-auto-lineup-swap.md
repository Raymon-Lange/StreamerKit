# n8n: Automatic Lineup Swap

Supersedes the notify-only design in [`n8n-lineup-monitor.md`](n8n-lineup-monitor.md), now that
`POST /api/my-roster/swap` exists. This workflow evaluates the roster once a day and executes
optimizer-recommended swaps directly — no manual approval step, no notification.

Importable workflow: [`n8n-auto-lineup-swap.json`](n8n-auto-lineup-swap.json). In n8n:
**Workflows → Import from File**.

---

## Design

```
[Evening Schedule] → [Get Today's Schedule] → [Evaluate Lock] → [Not Locked Yet?]
                                                                        │ true
                                                    ┌───────────────────┴───────────────────┐
                                                    ↓                                        ↓
                                      [Get Optimizer Swaps]                        [Fetch My Roster]
                                                    └───────────────────┬────────────────────┘
                                                                        ↓
                                                              [Merge Roster + Swaps]
                                                                        ↓
                                                            [Match Players To IDs]
                                                                        ↓
                                                                [Execute Swap]
```

The `false` branch of `Not Locked Yet?` is left unconnected — a stale/late run simply stops
there. No notification, per the earlier design choice.

- **Evening Schedule** — once daily, 6:30 PM ET. Runs after most of the day's injury/lineup
  news has settled and produces tomorrow's lineup (see "Why evening-only" below).
- **Get Today's Schedule** — `GET` ESPN's public scoreboard endpoint (no auth) for *today's*
  date: `https://site.api.espn.com/apis/site/v2/sports/baseball/mlb/scoreboard?dates=yyyyMMdd`.
  Same endpoint `collectors/mlb_stats.py` already uses internally.
- **Evaluate Lock** (Code node) — finds the earliest `events[].date` in today's scoreboard and
  compares it to the current time. `safe_to_run: true` if today's first game hasn't started
  yet (or there are no games today); `false` if it already has.
- **Not Locked Yet?** (IF node) — only lets the run continue past this point if
  `safe_to_run === true`. This exists purely as a defensive check: the 6:30 PM trigger is
  already well before any game start under normal operation, so this only matters if the
  workflow fires unusually late (e.g. n8n was down and the run executes the next afternoon
  instead) — in that case, today's games may already be underway, the run is stale, and it
  aborts rather than swapping against outdated data.
- **Get Optimizer Swaps** — `GET /api/roster-optimizer?trend_games=10&min_gap=15.0`.
  `min_gap` is set higher than the API's own default (10.0) as a safety margin, since there's
  no human in the loop to sanity-check a marginal swap. Tune to taste.
- **Fetch My Roster** — `GET /api/my-roster`. Needed because `roster-optimizer` only returns
  player *names*, not the ESPN `player_id` the swap endpoint requires.
- **Merge (combine by position)** — joins the two single-item HTTP responses into one item
  carrying both `swaps` and `starters`/`bench`.
- **Match Players To IDs** (Code node) — for each entry in `swaps[]`, looks up
  `swap.sit.name` and `swap.start.name` against the merged roster to resolve
  `player_a_id` / `player_b_id`. Silently skips any swap it can't resolve.
- **Execute Swap** — `POST /api/my-roster/swap` with `{player_a_id, player_b_id}`. n8n runs
  this once per item, so every resolved swap gets its own request.

No Slack/webhook node — per your choice, this runs silently. n8n's own execution log is the
audit trail (Settings → check "Save successful executions" is on if you want a history).

---

## Why evening-only

`swap_lineup_slots` in `collectors/espn.py` always targets `scoringPeriodId + 1` — ESPN
rejects writes to the *current* day's lineup via this transaction type. So every swap this
workflow makes only ever sets **tomorrow's** lineup, regardless of when it runs. Running once
in the evening (rather than the twice-daily monitor cadence from the old doc) means each swap
reflects the day's final trend/injury data before committing to tomorrow.

---

## Setup

1. **Credential** — create an n8n **Header Auth** credential named `StreamerKit API Key`:
   | Field | Value |
   |---|---|
   | Header Name | `X-API-Key` |
   | Header Value | *(your API key from `.env`)* |

   After import, the three StreamerKit HTTP Request nodes (`Get Optimizer Swaps`,
   `Fetch My Roster`, `Execute Swap`) will show "credential not found" until you open each
   and re-select `StreamerKit API Key` from the dropdown — the JSON references it by name but
   n8n credential IDs aren't portable across instances. `Get Today's Schedule` hits ESPN's
   public scoreboard endpoint directly and needs no credential.

2. **Verify node versions** — the JSON was written against a recent n8n release (Schedule
   Trigger v1.2, HTTP Request v4.2, Merge v3, Code v2). If your instance is older, n8n will
   flag any node whose `typeVersion` it doesn't recognize on import; open it, the parameters
   map onto the older UI directly (method/URL/query params/body are unchanged).

3. **Merge node mode** — confirm it's set to *Combine → Combine by Position* after import.
   This node's parameter names have shifted across n8n versions more than most.

4. **Test with a dry run first** — before trusting the schedule, click "Execute Workflow"
   manually on a day you know has a pending swap, and check the `Execute Swap` node's output
   for `{"success": true, ...}`. `services/lineup_swap_service.swap_players()` supports a
   `dry_run` flag, but it isn't exposed over HTTP — the only way to verify from n8n is to run
   for real and check the response message (it names the two players and slots swapped).

5. **Activate** the workflow once you're confident in the threshold and credential setup.

---

## Tuning

| What | Where | Notes |
|---|---|---|
| Run time | `Evening Schedule` → `triggerAtHour`/`triggerAtMinute` | Currently 18:30 ET |
| Swap aggressiveness | `Get Optimizer Swaps` → `min_gap` query param | Higher = fewer, more confident swaps |
| Trend window | `Get Optimizer Swaps` → `trend_games` query param | Games considered for hot/cold trend |

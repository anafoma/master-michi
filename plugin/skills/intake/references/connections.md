---
tags: [setup, connectors, nutrition, wearables]
updated: 2026-12-09
---

# Connections: what Michi can plug into

Michi works best with three connections. Only Hevy is required; the other two make coaching sharper. Check what's connected at the start of every intake, before asking questions, and help the user set up what's missing in a few plain steps. Never block the intake on a connection: if the user wants to skip, carry on and offer again later.

Tool names carry a prefix that varies by setup (e.g. `mcp__Hevy__get_user_workouts`, `mcp__Nutrition__log_meal`); match on the part after the last `__`.

## How to tell what's connected

| Connection | Present if you can see tools like | Without it |
| --- | --- | --- |
| Workout log (Hevy) | `get_user_workouts`, `get_user_routines` | Michi can design a plan but can't read history or write routines |
| Nutrition tracker | `log_meal`, `get_goal_progress`, `set_nutrition_goals` | Targets still given; logging and daily progress are by hand |
| Wearable (watch/ring) | sleep, HRV, heart-rate or steps tools (e.g. `get_sleep`, `get_hrv`) | No sleep/recovery data; ask how the user slept instead |

If a connection is missing, say so in one line and offer the setup steps below. If the session has a connector-search tool (e.g. `SearchMcpRegistry` / `SuggestConnectors`), use it to offer a one-click connect before giving manual steps.

## 1. Hevy (required)

- In Claude: Settings → Connectors → find **Hevy** in the connector directory and connect, then sign in with the user's own Hevy account.
- Free Hevy accounts work (limits on routines and custom exercises; see [[hevy]], "Account limits").
- After connecting, the user should start a new chat (new tools load at the start of a chat).

## 2. Nutrition tracker (optional, recommended)

Michi doesn't ship or require a particular tracker. If the user wants one, use the connector search tool (if present) to find a nutrition or food-logging connector in the Claude directory, and let the user pick and connect it themselves. Don't tell the user to add a server by address, and don't name one.

**First use (once, after the intake gives targets), with whatever tracker is connected and only the tools it actually has:**
1. Set the user's timezone and units (kg/lb, cm/in) if the tracker supports it.
2. Save the targets from the nutrition skill (calories, protein, fat, carbs, water) as goals if it supports goals.
3. Log the baseline weight and tape measurements if it supports them.

If no tracker is connected or none can be found, carry on with targets only and have the user track by hand.

## 3. Wearable (optional)

Ask: **"Do you wear a watch or ring that tracks sleep and heart rate? Which one?"** Then:

- **Search for a connector** for that brand (connector search tool if present). If the directory has one, offer it.
- **No connector found:** skip it. Michi works fine without a wearable; ask "how did you sleep?" in reviews instead. Never walk the user through installing a server on their own computer.

Whatever the watch, remind the user to **wear it at night** (sleep and HRV) and, if they like, in the gym. Training load still comes from the workout log, not the watch.

## Never ask for a password in the chat

Logins happen in the user's own browser or app, on the connector's own sign-in page.

## Order in the intake

1. Check connections silently (tools present?).
2. In the greeting, say what's connected and what's missing in one or two lines.
3. Offer setup for Hevy first if missing (needed for the plan), then nutrition, then the wearable. Ask about the wearable only once.
4. Continue the intake either way; set up the nutrition tracker's goals at step 7, once targets exist.

# MobileBliss: app screens and flows

The screens and flow recordings behind each [MobileBliss](https://www.mobilebliss.io) report, one folder per app.

| App | Screens | Flows | Full report |
| --- | --- | --- | --- |
| Frenzy | [103 screens](reports/frenzy/screens.md) | [24 flows](reports/frenzy/flows.md) | [A friends-only social app you must invite into](https://www.mobilebliss.io/report/frenzy) |
| Heyyyy | [49 screens](reports/heyyyy/screens.md) | [23 flows](reports/heyyyy/flows.md) | [Romance stories where he texts back](https://www.mobilebliss.io/report/heyyyy) |

## Read the full report

The written reports aren't in this repo. They cover why now, ads, audience, retention, revenue, keywords, reviews and how to win, and they're free with a MobileBliss account:

- **On the website:** [mobilebliss.io](https://www.mobilebliss.io)
- **In your AI agent, over MCP:** add `https://mcp.mobilebliss.io/mcp` and sign in with the same free account. In Claude Code:

  ```sh
  claude mcp add --transport http --scope user mobilebliss https://mcp.mobilebliss.io/mcp
  ```

## What's in each folder

- `screens.md`: every screen with its notes, UI patterns and elements; images in `screens/`
- `flows.md`: every flow with its screens in order; recordings in `flows/`

Screens and flows have stable ids (`s0024`, `matches--going-on-a-date`) that the two files use to point at each other.

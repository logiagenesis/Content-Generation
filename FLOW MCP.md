# Flow MCP on Dennis's PC

Found on the PC on 25 December 2026 by reading its folder. It was not run during that check.

- What: https://github.com/GTAI-1/flow-mcp, commit `58487db`. A third-party tool, not made by Google.
- Where: `C:\Users\Dennis\flow-mcp`, already built (`dist\index.js` exists).
- It has been used: `C:\Users\Dennis\flow-mcp-out` holds De Wet stills and clips from 24 and 25 December.
- Not checked: whether Claude Code is already connected to it, and whether its Google sign-in is still valid.
- Its guide warns that it automates Flow's web page, which may be against Google's terms and can break when Flow changes.

This corrects older notes in this repo that say Flow has no MCP. That was only true of the cloud chat.

## Connecting

`.mcp.json` in this repo points Claude Code at it as `flow`. Open the repo folder in a local session and approve the
server when asked. If it does not appear, run this in PowerShell and start a new session:

    claude mcp add --scope user flow -- node C:\Users\Dennis\flow-mcp\dist\index.js

First call: `flow_status`. It shows sign-in, plan and credits and costs nothing. If it says not signed in, run
`npm run login` in `C:\Users\Dennis\flow-mcp`. Dennis signs in to Google himself, opens a Flow project and leaves that
Chrome window open. It is a separate Chrome from his everyday one. The PC must stay awake.

Do not have two sessions generating in the same Flow account on the same rings.

## Limits read from its code

| Thing | Limit |
|---|---|
| `flow_generate`, `reference_images` | **3** per scene. Flow's own page took 10 |
| `flow_agent_images`, `references` | **10** per batch, stills only, 0 credits |
| Start or end frame with reference images | Not together. The references are skipped |
| Clip length | 3 to 15 s with Omni 1.2 Flash |
| Resolution | 360p or 720p. `download_quality: "upscaled"` fetches 1080p |
| `max_credits` | Skips a scene priced above it. Default 25 |
| `flow_edit`, `flow_continue` | No price shown first, so the cap cannot protect you |

Prices in its guide: 720p costs 3 credits a second to 10 s, then 6. 360p costs a third of that. 8 s at 720p is 24.

## Giving Flow every photo despite the cap

This follows the method that produced v4 (rules 53 to 57). It has not been run through the MCP yet.

1. Pack all real photos of each ring into one sheet per ring.
2. Make a scene still with several rings standing in it, using `flow_agent_images` with up to 10 sheets as references. Free.
3. Check every ring against its real photos. Fix the still until it is right.
4. Use that still as `first_frame` for the camera flight in `flow_generate`. Read the price first.
5. Join flights where something covers the lens, such as silk, with `flow_assemble`. Turn the clips' own sound off and
   add the music. Add the real logo outside Flow.

## Useful tools

`flow_status`, `flow_generate`, `flow_wait`, `flow_agent_images`, `flow_extend`, `flow_assets`, `flow_download` (free),
`flow_techniques`, `flow_assemble` (local, free). If a clip was made but no file arrived, use `flow_download`. Never
generate it again and pay twice.

Its built-in playbook gives general advice. Where it clashes with `CLAUDE.md`, follow `CLAUDE.md`.

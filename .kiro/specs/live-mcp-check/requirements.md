# Requirements: live-mcp-check
Use MCP for real: a Playwright MCP server, configured in the repo, drives the LIVE app with the ready-made demo cards
and records what the screen shows. No app code changes.
## R1 MCP server
1. THE PROJECT SHALL have a Playwright MCP server configured in `.kiro/settings/mcp.json`, headless, with no tokens or
   secrets.
2. IF the server does not start, THE AGENT SHALL record the exact error and SHALL NOT report any check as run.
## R2 Live flow
1. WHEN the live check runs, THE AGENT SHALL open https://vishnu2663.github.io/Stock-Foil-Kiro/, go to Payday scan,
   upload both halves of each demo set from `demo-cards/` with the photo picker, and read the result shown on screen.
2. WHEN a set is done, THE AGENT SHALL tap "Start again" (or "Scan another") before the next set.
## R3 Expected results (from demo-cards/expected.json)
| Set | Expected verdict | Expected pay |
|---|---|---|
| 1-genuine (stock.jpg + foil.jpg) | Genuine pair, 22 days | ₹15,200 |
| 2-extra-hole (stock.jpg + foil.jpg) | Genuine pair, disputed: day 11 only on the worker half, ₹700 disputed, not paid | ₹15,200 |
| 3-wrong-half (stock.jpg + foil-from-another-card.jpg) | Not a pair (halves from different cards), nothing paid | none |
| 4-two-shifts (stock.jpg + foil.jpg) | Genuine pair, 20½ days, 1 advance | ₹14,250 |
1. THE verdict and pay shown SHALL match the table for every set. WHEN they do not, THE report SHALL say FAIL and
   quote what was shown.
## R4 Two widths
1. THE check SHALL run at 390 px (phone) and 1280 px (desktop) and SHALL save a screenshot of each result.
## R5 Page health
1. THE check SHALL record console errors, and whether the page scrolls sideways at 390 px.
## R6 Report
1. THE results SHALL be written to `docs/MCP_LIVE_CHECK.md` with the date, the URL, the MCP command, a PASS/FAIL table
   and links to the screenshots.
## R7 Re-run
1. A manual agent hook SHALL let anyone re-run the check with one click.

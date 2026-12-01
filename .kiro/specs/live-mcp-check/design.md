# Design: live-mcp-check
## Why MCP
Earlier, Kiro drove Chrome through hand-written DevTools-protocol scripts (in `.cache/e2e/`, not committed) with a fake
camera. Each check meant writing and maintaining a script. The Playwright MCP server gives Kiro direct browser tools it
can call from chat, on the real deployed site.
## Config
`.kiro/settings/mcp.json`: one server, `playwright`, run with `npx -y @playwright/mcp@latest --headless`. No env, no
tokens. `docs/mcp.proposed.json` stays as history.
## Flow (per width: 390 × 844, then 1280 × 800)
1. `browser_resize` to the width.
2. `browser_navigate` to the live URL; `browser_snapshot` until the app shell is there.
3. Navigate to `#/scan` (or click Payday scan).
4. For each set 1 → 4:
   - `browser_click` "Choose photos (one or both at once)", then `browser_file_upload` with the two absolute paths
     `/Users/apple/Downloads/Stock-Foil-Kiro/demo-cards/<set>/<file>`.
   - `browser_wait_for` the result text, then `browser_snapshot` to read the stamp, the days and the amount.
   - Compare with R3; note PASS or FAIL with the shown text.
   - `browser_take_screenshot` → `docs/screenshots/mcp/set<N>-<name>-<width>.png`.
   - `browser_click` "Scan another" / "Start again".
5. `browser_console_messages` for errors; `browser_evaluate` `document.documentElement.scrollWidth > innerWidth` for
   sideways scroll at 390 px.
## Report
`docs/MCP_LIVE_CHECK.md`: date, URL, MCP command, table (set, width, expected, shown, PASS/FAIL, screenshot), console and
scroll results, "How MCP helped", and anything that failed, quoted exactly.
## Error handling
If a tool fails, retry once, then record the tool name and error and move on. Never change app code to make a check
pass.
## Hook
`.kiro/hooks/live-check.kiro.hook`, userTriggered, askAgent: repeat the flow, compare with `demo-cards/expected.json`,
update the report and screenshots, report PASS/FAIL per set.

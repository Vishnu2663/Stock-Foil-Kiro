# Live check with the Playwright MCP

- **Date:** 1 December 2026
- **URL:** https://vishnu2663.github.io/Stock-Foil-Kiro/ (the deployed GitHub Pages site)
- **MCP server:** Playwright MCP 0.0.86, started by Kiro from `.kiro/settings/mcp.json` with
  `npx -y @playwright/mcp@latest --headless`
- **Spec:** [.kiro/specs/live-mcp-check/](../.kiro/specs/live-mcp-check/) · **Re-run:** the manual hook "Live check (MCP)"
- **Inputs:** the four demo card sets in [demo-cards/](../demo-cards/); expected values from
  [demo-cards/expected.json](../demo-cards/expected.json)

Kiro ran every step from chat with the MCP tools `browser_resize`, `browser_navigate`, `browser_wait_for`,
`browser_click`, `browser_file_upload`, `browser_evaluate` (to read the result text and the page width),
`browser_take_screenshot` and `browser_console_messages`. No script was written. For each set, Kiro clicked
"Choose photos (one or both at once)", uploaded both images of the set at once, waited for the result, read it,
took a screenshot, and clicked "Scan another".

## Results

| Set | Width | Expected | Shown on screen | Result | Screenshot |
|---|---|---|---|---|---|
| 1-genuine | 390 | Genuine pair, 22 days, ₹15,200 | "Genuine pair"; 22 days × ₹700 = ₹15,400 − 2 × ₹100 = ₹15,200 | PASS | [set1-genuine-390.png](screenshots/mcp/set1-genuine-390.png) |
| 2-extra-hole | 390 | Genuine pair, disputed: day 11 only on the worker half, ₹700 disputed, not paid; ₹15,200 | "Genuine pair, holes differ"; ₹15,200; "Disputed amount: ₹700. It is not paid until both sides agree. Only on the worker half: day 11" | PASS | [set2-extra-hole-390.png](screenshots/mcp/set2-extra-hole-390.png) |
| 3-wrong-half | 390 | Not a pair, nothing paid | "Halves do not match"; "These two halves do not belong together. Nothing is paid."; no amount; Mark as paid disabled | PASS | [set3-wrong-half-390.png](screenshots/mcp/set3-wrong-half-390.png) |
| 4-two-shifts | 390 | Genuine pair, 20½ days, 1 advance, ₹14,250 | "Genuine pair"; 20½ days × ₹700 = ₹14,350 − 1 × ₹100 = ₹14,250 | PASS | [set4-two-shifts-390.png](screenshots/mcp/set4-two-shifts-390.png) |
| 1-genuine | 1280 | Genuine pair, 22 days, ₹15,200 | "Genuine pair"; 22 days × ₹700 = ₹15,400 − 2 × ₹100 = ₹15,200 | PASS | [set1-genuine-1280.png](screenshots/mcp/set1-genuine-1280.png) |
| 2-extra-hole | 1280 | as above | "Genuine pair, holes differ"; ₹15,200; ₹700 disputed; only on the worker half: day 11 | PASS | [set2-extra-hole-1280.png](screenshots/mcp/set2-extra-hole-1280.png) |
| 3-wrong-half | 1280 | Not a pair, nothing paid | "Halves do not match"; "Nothing is paid."; no amount; Mark as paid disabled | PASS | [set3-wrong-half-1280.png](screenshots/mcp/set3-wrong-half-1280.png) |
| 4-two-shifts | 1280 | Genuine pair, 20½ days, 1 advance, ₹14,250 | "Genuine pair"; 20½ days × ₹700 = ₹14,350 − 1 × ₹100 = ₹14,250 | PASS | [set4-two-shifts-1280.png](screenshots/mcp/set4-two-shifts-1280.png) |

**All 8 checks passed** (4 sets × 2 widths).

Extra: with the language set to Hindi in Settings, set 1 at 390 px showed "असली जोड़ी" (Genuine pair) and
"22 दिन × ₹700 = ₹15,400 − 2 × ₹100 = ₹15,200"
([set1-genuine-hi-390.png](screenshots/mcp/set1-genuine-hi-390.png)). The language was set back to English afterwards.

## Page health

- **Console:** 0 errors and 0 warnings over the whole session (`browser_console_messages`, all messages, level
  warning and above).
- **Sideways scroll at 390 px:** none. `document.documentElement.scrollWidth` was 390 on the scan page and on every
  result.

## What went wrong on the way

Nothing failed. Two small things needed a second approach, and neither is an app fault:
- The big amount uses rolling digits, so its raw text holds every digit. Kiro read the amount from the formula line
  and from the spoken summary instead.
- In Hindi the "Choose photos" button has a Hindi label, so Kiro clicked it by its position next to the file input.

## Limits of this check

- The photos are made by the app's photo simulator, not taken with a phone. This checks the deployed site and the
  upload path, not a real camera.
- It ran in headless Chromium on a Mac. Safari and real phones were not covered by this check.

## How MCP helped

Before MCP, Kiro tested the flow through custom DevTools-protocol scripts with a fake camera. Each check needed a
script to write and keep working. With the Playwright MCP, Kiro checked the real deployed site from chat, with real
file uploads and screenshots, and there was no script to write or maintain. The same steps can be run again from the
"Live check (MCP)" hook.

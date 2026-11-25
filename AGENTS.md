# Jamie's Agent Instructions

These are common instructions for Jamie's agents across all scenarios.

## General Guidelines

- Never use the em dash "—". Use plain dash "-" instead.
- When writing commit messages, NEVER auto-add your agent name as co-author.
- Never manually modify `CHANGELOG.md` files or any files that are marked as auto-generated.
- Use code comments sparingly, and keep them concise when they are used.
  - Prefer self-explanatory code; reserve comments for the "why" rather than the "what".
- When writing or substantially editing long Markdown files, put each full sentence on its own line.
  - Preserve normal Markdown structure, but avoid wrapping multiple sentences onto one physical line.
- When making technical decisions, do not give much weight to development cost.
  - Instead, prefer quality, simplicity, robustness, scalability, and long-term maintainability.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user experiences it.
  - This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  - If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed.
- Apply that same high standard to engineering excellence:
  - Lint issues
  - Test failures
  - Test flakiness
  - If you see one, even if it is not caused by what you are working on right now, still get it fixed.

## Browser Automation

- Use Brave, not Google Chrome, whenever you drive a browser with the chrome-devtools MCP or the chrome-devtools-axi skill.
  - Brave lives at `/Applications/Brave Browser.app/Contents/MacOS/Brave Browser`.
  - For chrome-devtools-axi, set `CHROME_DEVTOOLS_AXI_EXECUTABLE_PATH="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser"` on each command.
  - For the chrome-devtools MCP, launch it with `--executablePath "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser"`.

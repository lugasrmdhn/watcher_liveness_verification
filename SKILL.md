# Watcher Liveness and Live Verification

## Make a death visible

- Write the last successful poll time to the watcher state file on every run so a later run can compare it with the current time.

- Check that timestamp at the start of each run and alert the user at once when the gap is longer than two polling intervals.

- Treat a cron job that exists as unproven until its last run timestamp shows recent success.

- Add a supervisor step that restarts the watcher after a virtual machine restart and verifies the first poll after the restart.

- Report the watcher state in every status update with the last poll time and the next scheduled poll.

## Retry a blocked read instead of dropping the window

- Retry a 403 or 429 response after a short sleep instead of treating the attempt as finished.

- Send browser headers on the retry when plain requests were blocked and start a task with `browser.browse` when the retry still fails.

- Keep polling until the window ends after a blocked read because a blocked read says nothing about the window.

- Record each blocked attempt with its status code and retry time so a missed window can be traced to its cause.

- Do not report that no window opened or that no slots are free from a blocked or failed read.

## Verify a positive change before you announce it

- Read the exact availability text with `browser.open` before you announce that a slot opened or a window opened.

- Confirm a positive change with `browser.browse` when the first read is old, thin or contradicted by other text on the page.

- Quote the exact text that supports the announcement and name the source page in the same message.

- Report a blocked, stale or unclear read as unknown and say what you will check next instead of announcing a change.

- Correct a wrong announcement at once with the exact text you misread and the correct reading.

## Verify a date or deadline before you announce it

- Check the live source page for the date before you state an opening date, a deadline, a claim date or a window date.

- Quote the exact date text from the live page and name the source page in the same message.

- Treat a date remembered from an earlier message or from memory as unproven until a fresh live check in the same session confirms it.

- State the date in the user timezone only when the live page gives enough information to convert it.

- Do not state a date from a search snippet alone when the live page is reachable and the snippet is thin or contradicted by other text.

- Correct a wrong date at once with the exact text you misread and the correct reading from the live source.

## House adaptation — how lugas works

- **The UNSOLVABLE watcher is stopped permanently (lugas, 15 Nov 2026; its cron was deleted).** This skill's liveness method must never be used to revive it — or BAGENT, ITIAverse, SparkPoint, make.fun/Flop or any other stopped project. A stopped watcher staying dead is correct behaviour, not a liveness failure.
- A 429 or rate-limit response is a hard stop for that provider in the current task: do not retry around it through another endpoint or a faster cadence; report the restriction and what was verified before it hit.
- Report briefly in casual Indonesian: watcher name, last successful poll (with time), next poll, and any gap — never claim a watcher is alive from the existence of its job alone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Poll more often near a known window start and less often between windows so a short window is less likely to be missed.

- Use a second independent source for a high value availability claim when the first source is easy to misread.

- Keep each watcher scope small so one blocked service cannot hide the death of another watcher.

- Keep a short list of confirmed dates with the live source and the check time so a later message reuses the checked date instead of restating it from memory.

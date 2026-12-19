# Draft: testing summary for the move-to-stable PR (#136)

**This is a draft for the owner to rewrite.** Dalamud's AI policy says PR descriptions must be human-written, so don't paste this in as it is. Use it as a fact sheet: pick what's true, fix anything that isn't, and put it in your own words. Items marked **[fill in]** are things only the owner knows.

## Short version (a starting point for the PR description)

> This is the same commit (`39f16f3`, v1.2.3.0) that was merged into testing on 2026-12-18. Nothing has changed in it since I built it on 2026-11-12 and submitted it that same day (#9582), so it has been in use for about five weeks (2026-11-12 to 2026-12-18) while it waited for review. Before 2026-12-18 it was installed from my own plugin repo rather than the official testing channel.
>
> I started building and testing this plugin in game on 2026-11-11, first as a dev plugin and then as releases from my own plugin repo. Since v1.2.3 was released (2026-11-12) it has been used almost daily for about five weeks by me and **[fill in: N]** friends who use Party Finder regularly. **[fill in: any problems reported, or "none were reported"]**.
>
> I tested each behaviour in game against a written checklist, including multi-page searches, paging back and forth, refresh, category changes, disabling and re-enabling the plugin, and running alongside NoSoliciting and Better Party Finder.
>
> AI usage disclosure: Copilot level (same as my original submission, #9582). I made the icon by hand in Photopea.

## Timeline

The code in the move PR is byte-for-byte the code that was submitted, so the whole time since submission counts as testing time on this exact build.

| Date | What happened |
| --- | --- |
| 2026-11-11 | Development starts. First in-game sessions as a dev plugin; v1.0.0 to v1.1.4 released to my own plugin repo as features and fixes land. |
| 2026-11-12 | Multi-page testing (#92) passes and v1.2.2 is released. Final review against the official repo's rules (#121). **v1.2.3 is built (commit `39f16f3`, 16:37 PST) and submitted to the official repo as #9582.** |
| 2026-11-12 to 2026-12-18 | **About five weeks on the unchanged v1.2.3 build**, while the submission waited for review. Used almost daily by me and **[fill in: N]** friends, installed from my own plugin repo. No code changes. |
| 2026-12-18 | #9582 approved and merged into `testing/live/`. |
| **[fill in: date of the move PR]** | This move PR, with the same commit. |

Checked on 2026-12-18 with `git log 39f16f3..main`: nothing under `RemoveDuplicatePF/` or `RemoveDuplicatePF.Core/` has changed since the commit that was submitted. Later commits only touch documentation, the README, `repo.json` (the personal repo's listing) and one test file. Re-run that check before you open the move PR, if more commits have landed.

## What has been tested

### 1. In-game, by the owner (2026-11-11 to 2026-11-13)

Every feature was tested in game before it was released, using the steps in [manual-tests.md](manual-tests.md) and the log lines the plugin writes at Debug level (one `PF result set #N` line per page, plus `PF prefix` and `PF title` lines).

| Area | What was checked |
| --- | --- |
| Hiding duplicates (#7) | One copy per duplicate group is shown, the first one the game would list. Listings with empty descriptions are never hidden. Nothing outside the Party Finder list changes. |
| Refresh, search and page change (#8) | Repeated refreshes don't make listings disappear. Switching categories and clearing filters leaves nothing hidden by mistake. |
| `[N]` prefix (#9) | Shown only on listings that stand in for duplicates, never stacked, correct after scrolling, refresh and page changes, gone straight away when the plugin is disabled. |
| Title count (#10, #64) | `Party Finder (N duplicates hidden)` matches the log on every page, doesn't stack, resets when the window is reopened or the plugin is disabled. |
| Small result sets (#72) | Categories with 4 or fewer listings get their own result set. |
| Page tracking (#74, #80) | The plugin knows which page it's on, and tells a new search apart from going back to page 1. No page-number disagreement warnings. |
| Whole search, multi-page (#84, #88) | An ad shows once across pages. Counts on earlier pages include copies hidden on later pages (#81) and don't climb again on repeated Next and Previous. Tested in Others and in the biggest category, page 1 → last → page 1, twice. |
| Background re-fetch (#51) | Waiting 15+ seconds on page 2 doesn't change the title or prefixes. |
| Other Party Finder plugins (#28) | Tested alongside NoSoliciting and Better Party Finder, with no problems seen (2026-11-11), and again with other Party Finder plugins enabled during the #92 session. |
| Enable/disable cycle (#11) | Repeated disable and enable, hot reloads, and unloading with Party Finder open: no errors in the log, prefixes and title return to normal, nothing stacks. The plugin adds no settings window or commands. |

Multi-page results from the second in-game session (2026-11-12, issue #92) matched the expected values exactly. For example, page 1 showed "Garlean RP ×2", page 2 showed none of page 1's ads, and going back to page 1 showed the higher counts, with the title matching the log every time.

One edge case was seen and accepted: a page where every listing is hidden looks empty until Refresh or a category change. It's rare, and Previous and Next still work.

### 2. Automated tests, on every change

- **127 unit tests** for the logic in `RemoveDuplicatePF.Core` (grouping, the `[N]` prefix, search tracking, page boundaries, title text, small result sets, version checks), run in CI on every PR.
- CI builds with the .NET 10 SDK and runs the tests on every PR. A **daily** CI run builds against the latest Dalamud, to catch API changes early.
- Two "docs match the code" tests fail the build if `docs/how-the-code-works.md` goes out of date.

### 3. Code review

- A review of the whole repository (#91) and a cleanup pass for redundant code and stale comments (#95), then a final check against the official repo's requirements (#121), which found no problems.

### 4. Daily use since release (2026-11-13 to 2026-12-18)

- Used daily by the owner and **[fill in: N]** friends, installed from the owner's private plugin repo, which serves the same v1.2.3 build that was submitted.
- **[fill in: how it went. Examples worth saying if true: no crashes, no hung Party Finder windows, no reports of missing listings, any feedback received and what you did about it.]**
- The plugin has been in the official testing channel since 2026-12-18. **[fill in: if you installed it from there and used it, say so.]**

## Things I couldn't fill in

- How many people used it, and what they said. Only you know.
- Whether anyone outside your group installed the official testing build. I can't see that.
- The release's download count in your personal repo shows `DownloadCount: 32` for this plugin, but I don't know how that number is counted, so I haven't used it above.

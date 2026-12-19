# Moving Remove PF Duplicates from testing to stable

A guide for promoting the plugin from `testing/live/` to `stable/` in [goatcorp/DalamudPluginsD17](https://github.com/goatcorp/DalamudPluginsD17) (#136). The plugin was accepted into testing on 2026-12-18 ([#9582](https://github.com/goatcorp/DalamudPluginsD17/pull/9582)).

**Status:** the owner opened the move PR as [#9725](https://github.com/goatcorp/DalamudPluginsD17/pull/9725), from branch `remove-pf-duplicates-stable` on their fork. The steps below describe how it was prepared and are kept as a reference for later moves. The one-off draft files (the manifest draft and the PR description fact sheet) were removed once the PR was open (#142); they're in the git history.

## What a move is

A move is a normal PR to DalamudPluginsD17 that renames the plugin's folder:

```
testing/live/RemoveDuplicatePF/manifest.toml      ->  stable/RemoveDuplicatePF/manifest.toml
testing/live/RemoveDuplicatePF/images/icon.png    ->  stable/RemoveDuplicatePF/images/icon.png
```

The `commit` in the manifest can stay the same. The build bot rebuilds that commit and the PR is labelled `move channel`. Once merged, everyone gets the plugin, not just people who opted in to testing builds.

## What the rules say

I checked the official README, the Dalamud publishing docs and the AI policy, and read two recent moves ([#9633 ToucanTally](https://github.com/goatcorp/DalamudPluginsD17/pull/9633) and [#9624 Gratis](https://github.com/goatcorp/DalamudPluginsD17/pull/9624)).

- **No written minimum.** None of those sources sets a minimum time in testing, a user count or a feedback requirement. Reviewers decide. The README only says that new plugins should go to testing first.
- **One reviewer is enough.** Updates, which includes moves, need one team member's approval. New plugins needed four. The bot reports an average merge time of about 14 to 19 hours for updates.
- **Other developers waited.** ToucanTally had been in testing for about two weeks and listed what testers had verified. Gratis waited two weeks "to ensure stability". Neither is a rule, but a short PR description saying what testing was done is the norm.
- **A version bump is optional.** ToucanTally moved the same commit with no bump. Gratis bumped the version "to differentiate". Our own notes (DEVELOPMENT.md section 10) say no bump is needed, and these two examples agree. Not bumping means no new commit, so the build is identical to what was tested.

## The AI disclosure: add it to the manifest (corrected 2026-12-18)

**Recommendation: add the block in the move PR.** The official README, under "Policies and guidelines", says: "Please make sure to **indicate the level of AI usage in your manifest.toml**, as indicated in our policy." The AI policy page says the same. The submission PR #9582 disclosed "Copilot" in its description, but the merged manifest has **no** `ai_disclosure` block.

An earlier version of this guide said to leave it out, because a maintainer backfilled the block into other plugins. That was a wrong reading. A backfill on 2026-12-05 (goaaats, `1fba628c`, 70 manifests, each with a comment like `# Parsed from PR disclosures (#9453)…`) looks like a one-time catch-up for plugins that predate the rule. It doesn't show the team will add the block for new submissions. #9582 is the only new plugin merged since, and it didn't get one. RepairMe's author, who submitted after the backfill, wrote the block themselves (#9614). The packager treats the block as optional and no workflow checks for it, so leaving it out wouldn't fail the build, but it's against the README.

Add this to `stable/RemoveDuplicatePF/manifest.toml`:

```toml
[plugin.ai_disclosure]
assets = false
code = "copilot"
context = "<one or two sentences in your own words>"
```

- Allowed `code` values: `none`, `hint`, `assist`, `pair`, `copilot`, `auto`. Use the level that's true; your submission said `copilot`.
- `assets` is `false` because you made the icon by hand in Photopea.
- `context` is optional free text shown to users.
- The policy says disclosures and PR descriptions must be human-written, so the text should be yours, not mine. Repeat the disclosure in the PR description too.

## Steps

1. **Check the testing build.** Confirm the official testing build installs cleanly and does what the plugin should do. Open `/xlplugins`, enable "Get plugin testing builds" in the experimental settings, and check that the plugin is listed there. The earlier testing by hand counts, so note what you tested for the PR description.
2. **Sync your fork.** Update `main` in `pearstopher/DalamudPluginsD17` from goatcorp's `main`. Use "Sync fork" on GitHub, or `git fetch upstream` and `git merge upstream/main`. The old `remove-pf-duplicates` branch is out of date and should not be reused.
3. **Create a new branch** from the updated `main`, for example `remove-pf-duplicates-stable`. The README asks for a new branch for every change.
4. **Move the folder.** Use `git mv testing/live/RemoveDuplicatePF stable/RemoveDuplicatePF`. `testing/live/RemoveDuplicatePF` must no longer exist afterwards. Don't leave a copy in both places.
5. **Edit `stable/RemoveDuplicatePF/manifest.toml`.**
   - Keep `commit = "39f16f3d2fd15aa1e57a80d36f07758606aa33ed"` for a pure move, or point it to a newer release commit if you ship a fix at the same time (see "If you want a new version" below).
   - Update `changelog` so a stable-channel user sees a sensible first message. The current text, "First official release...", already reads fine. ToucanTally replaced it with a short description of the plugin because stable users never saw the testing changelogs.
   - Add the `[plugin.ai_disclosure]` block (see above). The `context` used is word for word from the owner's #9582 description.
6. **Open the PR** to `goatcorp/DalamudPluginsD17`. Suggested title: `[Testing → Stable] Remove PF Duplicates 1.2.3`. In the description, written by you, say:
   - it's the same commit that's been in testing since 2026-12-18 (or what changed);
   - what you tested and for how long, and any feedback received;
   - the AI disclosure (Copilot, icon made by hand).
7. **Let the bot build.** It posts a build result with the stable channel label. If the build fails for a reason that isn't a real problem, comment `bleatbot, rebuild`.
8. **Wait for review.** One approval from the team is enough. Reply to any questions in your own words.
9. **After the merge**, wait for the repo to refresh, then check in game that the plugin shows up in `/xlplugins` with testing builds switched **off**. Also check that your own install, if it's on the testing build, keeps working and updates cleanly. I couldn't confirm how Dalamud treats someone already on the testing build when the same version appears in stable.
10. **Clean up in this repo.** DEVELOPMENT.md section 10 and `docs/dalamud-repo-standards.md` are updated (#142). Once the move is merged: add the install instructions back to the README (`/xlplugins`, search for **Remove PF Duplicates**), and close #136.

## If you want a new version

The move PR can also change `commit`. Do that only if you have a real fix. It needs the usual release first (bump `<Version>`, tag, release, as in DEVELOPMENT.md section 8), and the new commit goes into the same PR. That adds review work, so for a plain promotion the same commit is simpler.

## Risks and things I couldn't confirm

- **How long in testing is enough.** There's no written rule, so a reviewer might ask for more time or more feedback. A short wait costs nothing.
- **Whether a reviewer will want anything different in the disclosure.** The README says it belongs in the manifest, so adding it should be fine. If you're unsure of the wording, ask in the Discord.
- **How the testing and stable channels behave for someone already on testing.** I read the manifests and PRs, not the installer's code for this case, so the step 9 check in game is the real answer.
- **Install counts.** I can't see who installed the testing build, so I can't tell you how many people tested it.

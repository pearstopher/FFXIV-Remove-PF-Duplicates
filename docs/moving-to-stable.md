# Moving Remove PF Duplicates from testing to stable

A guide for promoting the plugin from `testing/live/` to `stable/` in [goatcorp/DalamudPluginsD17](https://github.com/goatcorp/DalamudPluginsD17) (#136). The plugin was accepted into testing on 2026-12-18 ([#9582](https://github.com/goatcorp/DalamudPluginsD17/pull/9582)).

**Nothing here has been done yet.** Every step that touches goatcorp's repo waits for the owner's go-ahead.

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

## The AI disclosure: not the author's job (researched 2026-12-18)

**Recommendation: don't add the block.** Repeat the disclosure in the move PR's description, in your own words, and leave the manifest alone. What I found in the official repo:

- **A maintainer adds the block.** On 2026-12-05 goaaats committed "Backfill AI declarations into all plugins that have one" (`1fba628c`, 70 manifests). Each block carries a comment such as `# Parsed from PR disclosures (#9453). Highest declared level "copilot" in #9453.` The level comes from the disclosure in the PR description. That's the same kind of disclosure #9582 has, including "Copilot".
- **Authors didn't write it.** HitSpark's submission (#9453) contained only `manifest.toml` and `icon.png`. Its disclosure ("Ai: Level Copilot") was in the PR description, and the block was added later by the backfill. LootView's latest PR (#9714, 2026-12-17) also disclosed only in the description, and its manifest keeps the maintainer's block as it was. The authors' later commits left it untouched.
- **Some authors do write it.** RepairMe's author added the block with a `context` line in their own PR (#9614, merged 2026-12-10). So it's accepted either way, not required.
- **Nothing enforces it.** The packager accepts the block as optional (`ai_disclosure: Optional[AiDisclosure]`), and none of the workflows check for it.
- **What I couldn't confirm:** whether the team will run the backfill again for plugins merged after 2026-12-05. #9582 is the only new plugin merged since, so there's no other example. If you want certainty, ask once in the Discord, or in the move PR: "my #9582 disclosure is in the PR description; should it also be in the manifest?"

The older notes below are kept for the "add it yourself" option.

## If you decide to add the block anyway

The policy at [dalamud.dev/plugin-publishing/ai-policy](https://dalamud.dev/plugin-publishing/ai-policy) says the disclosure belongs in `manifest.toml` as an `[plugin.ai_disclosure]` block. The submission PR #9582 disclosed "Copilot" in its description, but the merged manifest has **no** `ai_disclosure` block. Other manifests, such as `stable/Gubal`, have a comment saying the block was "Parsed from PR disclosures", so the team's tooling may add it itself, but it didn't happen for ours.

Options for the move PR (owner's call):

1. **Add the block to the manifest** so the stable listing carries it. This is the safest option:

   ```toml
   [plugin.ai_disclosure]
   assets = false
   code = "copilot"
   context = "<one or two sentences in your own words>"
   ```

   Allowed `code` values: `none`, `hint`, `assist`, `pair`, `copilot`, `auto`. `context` is optional free text shown to users. `assets` is `false` because you made the icon by hand in Photopea.
2. **Leave the manifest alone** and repeat the disclosure in the PR description, in case the team adds the block.

Either way, the policy says disclosures and PR descriptions must be human-written, so the text should be yours, not mine. If you want certainty, ask in the Discord first.

## Steps

1. **Check the testing build.** Confirm the official testing build installs cleanly and does what the plugin should do. Open `/xlplugins`, enable "Get plugin testing builds" in the experimental settings, and check that the plugin is listed there. The earlier testing by hand counts, so note what you tested for the PR description.
2. **Sync your fork.** Update `main` in `pearstopher/DalamudPluginsD17` from goatcorp's `main`. Use "Sync fork" on GitHub, or `git fetch upstream` and `git merge upstream/main`. The old `remove-pf-duplicates` branch is out of date and should not be reused.
3. **Create a new branch** from the updated `main`, for example `remove-pf-duplicates-stable`. The README asks for a new branch for every change.
4. **Move the folder.** Use `git mv testing/live/RemoveDuplicatePF stable/RemoveDuplicatePF`. `testing/live/RemoveDuplicatePF` must no longer exist afterwards. Don't leave a copy in both places.
5. **Edit `stable/RemoveDuplicatePF/manifest.toml`.**
   - Keep `commit = "39f16f3d2fd15aa1e57a80d36f07758606aa33ed"` for a pure move, or point it to a newer release commit if you ship a fix at the same time (see "If you want a new version" below).
   - Update `changelog` so a stable-channel user sees a sensible first message. The current text, "First official release...", already reads fine. ToucanTally replaced it with a short description of the plugin because stable users never saw the testing changelogs.
   - Leave the `ai_disclosure` block out (recommended, see above), unless you decided otherwise.
6. **Open the PR** to `goatcorp/DalamudPluginsD17`. Suggested title: `[Testing → Stable] Remove PF Duplicates 1.2.3`. In the description, written by you, say:
   - it's the same commit that's been in testing since 2026-12-18 (or what changed);
   - what you tested and for how long, and any feedback received (a fact sheet is in [stable-pr-testing-draft.md](stable-pr-testing-draft.md));
   - the AI disclosure (Copilot, icon made by hand).
7. **Let the bot build.** It posts a build result with the stable channel label. If the build fails for a reason that isn't a real problem, comment `bleatbot, rebuild`.
8. **Wait for review.** One approval from the team is enough. Reply to any questions in your own words.
9. **After the merge**, wait for the repo to refresh, then check in game that the plugin shows up in `/xlplugins` with testing builds switched **off**. Also check that your own install, if it's on the testing build, keeps working and updates cleanly. I couldn't confirm how Dalamud treats someone already on the testing build when the same version appears in stable.
10. **Clean up in this repo** (I can do this once the move is merged):
    - update DEVELOPMENT.md section 10 and `docs/dalamud-repo-standards.md`, which still say the submission is "waiting for review";
    - add the install instructions back to the README: `/xlplugins`, search for **Remove PF Duplicates**;
    - close #115 and #136.

## If you want a new version

The move PR can also change `commit`. Do that only if you have a real fix. It needs the usual release first (bump `<Version>`, tag, release, as in DEVELOPMENT.md section 8), and the new commit goes into the same PR. That adds review work, so for a plain promotion the same commit is simpler.

## Risks and things I couldn't confirm

- **How long in testing is enough.** There's no written rule, so a reviewer might ask for more time or more feedback. A short wait costs nothing.
- **Whether the team will add `ai_disclosure` themselves.** Unknown. Adding it yourself avoids the question.
- **How the testing and stable channels behave for someone already on testing.** I read the manifests and PRs, not the installer's code for this case, so the step 9 check in game is the real answer.
- **Install counts.** I can't see who installed the testing build, so I can't tell you how many people tested it.

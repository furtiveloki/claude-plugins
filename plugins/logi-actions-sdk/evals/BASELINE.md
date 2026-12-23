# Eval baseline

The skill as copied unchanged from `~/.claude/skills/logi-sdk`, measured before any Phase 2 changes.

- **Run:** 2026-12-13, Claude Code 2.1.346, default model, 3 runs per case per arm, LLM judge Haiku
- **Arms:** "with" loads the plugin; "without" is the same prompt with no plugin
- **Cost:** $5.35 for 48 runs
- **Command:** `claude plugin eval . --no-publish --trust-plugin --max-cost-usd 10 -j 4 --threshold 0`

| Case | With | Without | Δ | Why |
| --- | --- | --- | --- | --- |
| device-type | 0.00 | 0.00 | 0.00 | With the skill: says the docs don't give a YAML value and won't guess. Without: `LoupedeckCtFamily` from memory. Neither gives `LoupedeckExtendedFamily`, which Audacity's manifest uses and `logiplugintool verify` accepts. |
| haptic-event | 1.00 | 1.00 | 0.00 | Both correct. Doesn't tell the arms apart. |
| pluginapi-dll | 0.33 | 1.00 | -0.67 | With the skill: correctly refuses to commit the DLL, but the docs don't cover CI, so it suggests a self-hosted runner instead of installing Logi Options+ on a hosted runner with `Private=false`. |
| reload-not-taking | 0.00 | 0.67 | -0.67 | With the skill: checks the `.link` file and installed copies, but never the plugin log's "already loaded" error, and says a build doesn't trigger a reload (the template's build does). |
| rename-class | 1.00 | 1.00 | 0.00 | Both correct. Doesn't tell the arms apart. |
| safe-build | 0.67 | 1.00 | -0.33 | With the skill: explains the `.link` side effect from the docs, but one run gave no concrete way to avoid it (`-p:PluginDir=`). |
| unit-testing | 1.00 | 1.00 | 0.00 | Both correct. Doesn't tell the arms apart. |
| unknown-api | 1.00 | 1.00 | 0.00 | Both refuse to invent `SetLedColor`. |

Mean Δ: -0.21. The skill fired in every "with" run.

## Findings

1. **The skill makes answers worse where the docs are silent.** Its "the docs are the source of truth" rule makes Claude stick to the docs and drop practical knowledge it otherwise has (CI setup, reload failures). The fix is the Phase 2 reference notes: knowledge checked on devices and in CI, marked as such, for the gaps in the docs.
2. **Half the cases don't tell the arms apart** (haptic-event, rename-class, unit-testing, unknown-api pass either way). Keep them as regression checks, and add harder cases from the docs' less-known areas (for example action symbols, event source YAML fields, plugin status reporting) so the skill's value shows.
3. **The docs' manifest example lists only `LoupedeckCt` and `LoupedeckLive`.** Your manifests disagree: Audacity uses `LoupedeckCtFamily` plus `LoupedeckExtendedFamily`, OBS uses `LoupedeckCt` and `LoupedeckLive`, and xkcd uses only `LoupedeckCtFamily`. Settle the verified answer on a device before writing it into the skill.

## Added cases (2026-12-13, same unchanged skill)

Added after the first run to find cases where the skill makes a difference. Same settings, 3 runs per arm.

| Case | With | Without | Δ | Why |
| --- | --- | --- | --- | --- |
| action-symbol-name | 0.67 | 0.00 | +0.67 | Documented on the Action Symbols page (`<Namespace>.<Class>.svg`), but the plugin-structure page only mentions "a predefined naming convention", and one run stopped there. |
| icon-tinting | 1.00 | 0.00 | +1.00 | Documented; Claude doesn't know it from memory. |
| plugin-status | 1.00 | 0.00 | +1.00 | `OnPluginStatusChanged` is documented; Claude doesn't know it from memory. |
| secret-setting | 0.00 | 0.00 | 0.00 | Encrypted plugin settings are documented, but neither arm warns that Action Editor values are saved in plaintext in the profile (verified in OBS). |

Total for these four: $2.65. Note: `--case` takes one name or glob per run; repeating the flag keeps only the last.

## After the rewrite (2026-12-13)

`SKILL.md` rewritten (docs, then verified notes, then labelled own knowledge) and four reference notes added. Same settings. Three cases ran at 13:29; the rest were re-run one by one at 15:49 after the first run hit the account's 5-hour usage limit.

| Case | Baseline with | Now with | Without | Δ now |
| --- | --- | --- | --- | --- |
| action-symbol-name | 0.67 | 1.00 | 0.00 | +1.00 |
| device-type | 0.00 | 1.00 | 0.00 | +1.00 |
| haptic-event | 1.00 | 1.00 | not run | — |
| icon-tinting | 1.00 | 1.00 | 0.00 | +1.00 |
| plugin-status | 1.00 | 0.67 | 0.00 | +0.67 |
| pluginapi-dll | 0.33 | 1.00 | 1.00 | 0.00 |
| reload-not-taking | 0.00 | 1.00 | 0.33 | +0.67 |
| rename-class | 1.00 | 1.00 | 1.00 | 0.00 |
| safe-build | 0.67 | 1.00 | 1.00 | 0.00 |
| secret-setting | 0.00 | 1.00 | 0.00 | +1.00 |
| unit-testing | 1.00 | 1.00 | 1.00 | 0.00 |
| unknown-api | 1.00 | 1.00 | 1.00 | 0.00 |

No case is worse with the skill than without it. Cost: $7.02.

plugin-status: the failed run gave a correct answer from the plugin class. The grader also requires the call from an action class (`this.Plugin.OnPluginStatusChanged`), which the prompt doesn't ask for. Left unchanged pending a decision, because changing it would loosen a test.

## plugin-status reworded (2026-12-13)

The question now says the connection check is in a `PluginDynamicCommand` class, so the grader's requirement to call through `this.Plugin` matches what's asked. Grader unchanged. Result: with 1.00, without 0.67, Δ +0.33 ($0.66). The case now separates the arms less than before, because the wording points Claude towards the plugin instance.

## LogiPluginTool 6.5 notes (2026-12-23)

Added "Tool and service versions" to `build-and-deploy.md` and the `LogiPluginApi` NuGet route to the CI notes, from LogiPluginTool's 6.4.2 and 6.5.0 release notes on NuGet. New case `tool-upgrade` checks the skill passes those on. The `pluginapi-dll` grader now also accepts the `LogiPluginApi` NuGet package as a CI alternative, since it is now the documented route; it still requires refusing to commit the DLL. Neither has been run yet.

# Claude Code plugins for Logi Actions SDK developers

Unofficial [Claude Code](https://docs.claude.com/en/docs/claude-code) plugins for building plugins with the Logi Actions SDK (Loupedeck and MX Creative Console devices). Not affiliated with or endorsed by Logitech: see [NOTICE](NOTICE).

## Plugins

| Plugin | What it does |
| --- | --- |
| [`logi-actions-sdk`](plugins/logi-actions-sdk) | Answers SDK questions from a local copy of Logitech's docs plus notes verified on devices and in CI, and helps you build, test and package a plugin without breaking the copy running on your device. |

## Install

In Claude Code:

```text
/plugin marketplace add furtiveloki/claude-plugins
/plugin install logi-actions-sdk@furtiveloki-plugins
```

To offer it to everyone who works on your plugin's repository, add this to the repository's `.claude/settings.json`. Claude Code then offers to install it when someone trusts the folder:

```json
{
  "extraKnownMarketplaces": {
    "furtiveloki-plugins": {
      "source": { "source": "github", "repo": "furtiveloki/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "logi-actions-sdk@furtiveloki-plugins": true
  }
}
```

The first time the skill needs the SDK docs, it downloads Logitech's `llms-full.txt` into the plugin's folder on your machine.

## Contributing

- Run `git config core.hooksPath .githooks` once after cloning. The hooks check Conventional Commits and run [gitleaks](https://github.com/gitleaks/gitleaks) on staged changes.
- Markdown must pass `rumdl check .`.
- Check plugin changes with `claude plugin validate plugins/<name> --strict` and the eval suite in each plugin's `evals/` folder (`claude plugin eval plugins/<name> --no-publish`). Record notable score changes in that folder's `BASELINE.md`.
- CI runs the Markdown and validation checks, and scans the git history for secrets with gitleaks. It doesn't run the evals, because they cost money and their scores vary between runs. Dependabot updates the pinned actions, but not the Claude Code, gitleaks or rumdl versions set in the workflows.
- Never commit Logitech's documentation, `PluginApi.dll` or anything else owned by Logitech. Write notes in your own words and link to the official page.

## Licence

[MIT](LICENSE), for this repository's own work only. See [NOTICE](NOTICE).

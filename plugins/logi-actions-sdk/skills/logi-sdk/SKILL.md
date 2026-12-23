---
name: logi-sdk
description: Use when building, changing, testing, packaging or auditing a Logi Actions SDK plugin (C#, for Loupedeck, MX Creative Console or Actions Ring), or when working with its Plugin API, actions, folders, button images, icons, action symbols, haptics, settings, manifest (LoupedeckPackage.yaml), logiplugintool, CI or marketplace submission. Unofficial; not affiliated with Logitech.
---

# Logi Actions SDK

Answer from three sources, in this order, and say which one each answer came from:

1. **Logitech's SDK docs** (Documented): a local copy at `reference/llms-full.txt` in this skill's folder.
2. **The verified notes** in this skill's `reference/` folder: facts checked on devices and in CI, where the docs are silent or incomplete. Each fact is labelled Documented, Verified (with a date) or Inferred.
3. **Your own knowledge**, when both are silent. Use it rather than refusing, but label it as not checked, and say how to confirm it (a device check, `logiplugintool verify`, a log line).

If the docs and a verified note disagree, give both, and prefer the verified note for device behaviour.

## The docs copy

- Logitech's docs are © Logitech, all rights reserved, so they are downloaded to the user's machine, never committed.
- If `reference/llms-full.txt` is missing, download it and tell the user you did: `curl -sSfL -o "<this skill's folder>/reference/llms-full.txt" https://logitech.github.io/actions-sdk-docs/llms-full.txt`.
- If it is more than 30 days old, compare `curl -sI` Last-Modified with the file's date and download it again if the online copy is newer.
- Search it, don't load it: grep `'^# '` for the page list, grep for the class, method or key, then read only that line range. Fetch a single page from `https://logitech.github.io/actions-sdk-docs/` only if the copy doesn't cover it.
- Check API signatures against the Plugin API version the project builds against: `PluginApi.xml` next to `PluginApi.dll`, in the restored `LogiPluginApi` NuGet package when the project references it, otherwise in the service's install folder (Windows: `C:\Program Files\Logi\LogiPluginService\`; macOS: `/Applications/Utilities/LogiPluginService.app/Contents/MonoBundle/`).

## Verified notes

Read the one that matches the task:

| File | Read it for |
| --- | --- |
| `reference/build-and-deploy.md` | Builds that take over the device, a rebuild that didn't take effect, logs, the manifest and `supportedDevices`, packaging, what changed in LogiPluginTool and service 6.4 and 6.5 |
| `reference/actions-and-rendering.md` | How actions are found and stored, text or image commands, `IsWidget`, device-specific rendering problems, folders, icon colours, action symbols |
| `reference/testing-security-ci.md` | Testing without the device, lifecycle and threading, settings and secrets, `PluginApi.dll` licensing, CI and releases |
| `reference/haptics.md` | Plugin events, the mapping files and the MX Master 4 |

## Rules

- **Never describe an API the docs and notes don't contain as if it exists.** Say you can't find it, suggest documented alternatives, and ask where it came from.
- **Building affects the user's device.** Before running a build or tests, check whether it will write the `.link` file, and use a scratch `PluginDir` or a compile-only build unless the user wants the device to run it.
- **Never commit or ship `PluginApi.dll`.** It's Logitech's proprietary software.
- **Action class names and namespaces are stored in users' layouts.** Treat renaming a released action as a breaking change.
- **Don't kill `LogiPluginService.exe` without asking.** It drives all the user's Logitech devices.
- Cite the docs page or note you relied on in any plan.
- Check the Marketplace Approval Guidelines before suggesting changes to the manifest, plugin icon, supported devices, localisation or distribution.
- After a change, say what to check on a device: unit tests can't see device behaviour.
- When auditing a plugin, check its structure, logging, settings, localisation, icons and action symbols, haptics, manifest, and whether its tests keep logic out of the SDK classes.

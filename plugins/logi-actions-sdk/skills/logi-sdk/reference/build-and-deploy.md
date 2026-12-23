# Building, loading and packaging

Labels: **Documented** (in Logitech's SDK docs, page named), **Verified** (checked on a device or in CI, with the date), **Inferred** (reasoned, not yet checked: say what would confirm it).

## A build takes over the device

- **Documented** (Testing and Debugging; Getting Started step 6): the template project's build writes `<Name>Plugin.link` into the Logi Plugin Service `Plugins` folder (`%LOCALAPPDATA%\Logi\LogiPluginService\Plugins\` on Windows, `~/Library/Application Support/Logi/LogiPluginService/Plugins/` on macOS). The file holds the build output path, and while it exists the service loads the plugin from there instead of the installed copy.

- **Verified** (2026-09 to 2026-12, several plugins): the template's post-build step also opens `loupedeck:plugin/<ShortName>/reload`, so the running service switches to the new build straight away. A build in a second clone or worktree therefore takes over the device too.

- The template sets the folder with an MSBuild property, `PluginDir`. To build or test without touching the device, point it at a scratch folder:

  ```bash
  dotnet test path/to/Tests.csproj -p:PluginDir=<scratch-dir>/pluginlink/
  ```

  The reload request is still sent, which is harmless: the service reloads the plugin it already has.

- To check only that the code compiles, run the compile target, which skips the post-build steps: `dotnet msbuild src/<Project>.csproj -restore -t:Compile -p:Configuration=Debug -p:SolutionDir=<repo root>/`.

- **Verified**: build from the solution, or pass `SolutionDir`. Building the plugin project on its own can leave intermediates in `src/obj/` whose generated files later break builds with duplicate-attribute errors. Deleting `src/obj/` fixes it.

- A test project that references the plugin project builds it, so a bare `dotnet test` at the repo root has the same side effect.

## A rebuild that didn't take effect

- **Verified** (2026-09-19): the reload is sometimes refused. The first line of the plugin's log then reads `Cannot load plugin from '...' because plugin '<Name>' is already loaded`, and the old code keeps running and keeps writing to the same log, so the log looks fresh while the behaviour is stale. It happens intermittently, not every time.
- Check, in order:
  1. The top of `%LOCALAPPDATA%\Logi\LogiPluginService\Logs\plugin_logs\<Name>.log` for that error.
  2. The DLL's timestamp in the build output against the log's timestamps.
  3. That the `.link` file points at the configuration you rebuilt (`bin\Debug` or `bin\Release`) and the right clone.
  4. Whether an installed `.lplug4` copy of the same plugin sits in the `Plugins` folder (**Documented**: Installation and Uninstallation). Remove it with `logiplugintool uninstall <Name>`.
- Then reload with `loupedeck:plugin/<Name>/reload` (**Documented**), or restart the Logi Plugin Service from Logi Options+ settings.
- Don't kill `LogiPluginService.exe` without asking the user: it drives all their Logitech devices.
- **Documented** (Hot Reloading): `dotnet watch build` in `src/` rebuilds and reloads on every save, with the same takeover effect.

## Logs

- **Documented** (Logging): plugin log at `%LOCALAPPDATA%\Logi\LogiPluginService\Logs\plugin_logs\<Name>.log` (Windows) and the matching folder under `~/Library/Application Support/Logi/LogiPluginService/` (macOS).
- **Verified**: an empty file named `enablelogs` (no extension) in the service's data folder, next to `LoupedeckSettings.ini`, makes the service write extra logs, including raised plugin events (`Logs\messages\eventSources`, `Logs\testing\event_sources.txt`). It slows the service down: delete the file afterwards.

## The manifest (`package/metadata/LoupedeckPackage.yaml`)

- **Documented** (Plugin Structure): `supportedDevices` is optional, and the docs' example lists only `LoupedeckCt` and `LoupedeckLive`.
- **Verified** (2026-11, with `logiplugintool verify`): `supportedDevices` values must be `Loupedeck.DeviceType` names, and `verify` rejects unknown ones. A manifest listing `LoupedeckCtFamily` (Loupedeck CT, Live, Live S) and `LoupedeckExtendedFamily` (MX Creative Console keypad and dialpad) passes `verify`. Recommend listing `LoupedeckExtendedFamily` for the MX Creative Console, then pack and run `verify`.
- **Verified** (2026-10, MX Creative Keypad): a plugin whose manifest lists only `LoupedeckCtFamily` still loads and runs on the keypad. So the list doesn't stop a plugin loading; what it changes for marketplace listing is **unconfirmed**.
- **Awaiting confirmation** (asked Logitech, 2026-12-13): the manifest's `supportedDevices` values are exactly the names in the `DeviceType` enum (DeviceType API page): `LoupedeckOriginalFamily`, `Loupedeck10`, `Loupedeck15`, `LoupedeckCtFamily`, `Loupedeck20` (CT), `Loupedeck30` (Live), `Loupedeck50` (Live S), `LoupedeckExtendedFamily` (MX Creative Console), `Loupedeck70` (Keypad), `Loupedeck71` (Dialpad), `Loupedeck72` (Actions Ring). This matches `verify` rejecting unknown names. It conflicts with the docs' manifest example, whose `LoupedeckCt` and `LoupedeckLive` aren't enum names, although published plugins ship those values. Until Logitech replies, recommend enum names and say this is being confirmed.
- **Verified**: `pluginFolderWin` and `pluginFolderMac` must name the build output folder (`bin`). Without `pluginFolderMac`, macOS ignores the plugin, even for local testing.
- **Verified**: `name` must match `PluginShortName` in the csproj, and the plugin class is `<name>Plugin`.
- Don't add keys from memory: check Plugin Structure and Distributing the Plugin, then run `verify`.

## Packaging

- `logiplugintool` is a .NET tool. Pin it in `dotnet-tools.json` and run `dotnet tool restore`, so local and CI builds use the same version.
- `dotnet logiplugintool pack ./bin/Release ./<Name>.lplug4`, then `verify <package>` (checks the manifest), `metadata <package>` (shows what it parsed) and `install <package>`.

## Tool and service versions

Source: LogiPluginTool's release notes on NuGet (nuget.org/packages/LogiPluginTool), read 2026-12-23. They aren't in the SDK docs copy.

- **Documented** (release notes 6.5.0): keep the tool's version in step with the user's Logi Plugin Service. Service 6.5 tightened how it talks to tools, so commands that connect to it, such as `devmode`, fail with a tool older than 6.5. `pack` and `verify` work on files only. When a tool command fails against the running service, compare the tool version (`dotnet tool list`) with the service's before debugging anything else.
- **Documented** (6.5.0): Logi Plugin Service 6.5 and later don't run Node.js (remote) plugins, and `verify` no longer validates them. Only C# plugins are supported.
- **Documented** (6.5.0): service 6.5 no longer ships `websocket-sharp.dll`. A plugin that uses it must reference it so it lands in the build output; `pack` then includes it. A plugin that relied on the service's copy loads on older services and fails on 6.5. Check the package contents (unzip the `.lplug4`) and test on a 6.5 service.
- **Documented** (6.5.0): `verify` fails a package containing a file with an unsafe path, such as one with `..` that points outside the package folder. Build the package from the build output folder, not from paths assembled by hand.
- **Documented** (6.4.2): plugins generated by `logiplugintool` target .NET 10 and need Logi Plugin Service 6.4 or later. They reference the Plugin API through the `LogiPluginApi` NuGet package instead of the installed `PluginApi.dll`, so a build no longer needs the service installed. `pack` no longer bundles `PluginApi.dll` and its dependencies; the service supplies them at runtime.
- **Documented** (6.4.2): `pack` writes `HasHapticMapping` into the package metadata when the plugin has haptic event mappings. Older tools wrote the misspelled `HasHapticsMapping`: repack with 6.4.2 or later.
- **Inferred**: moving an existing plugin to the `LogiPluginApi` package and .NET 10 raises its minimum service to 6.4. Set `minimumLoupedeckVersion` to match, after checking the key's format in Plugin Structure, and run `verify`.
- **Documented** (Marketplace Approval Guidelines): read them before suggesting distribution changes. Open-source content in a plugin must use a compatible licence; MIT is the docs' example, and GPL is not compatible.

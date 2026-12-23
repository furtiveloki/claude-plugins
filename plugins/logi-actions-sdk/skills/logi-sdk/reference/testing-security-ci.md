# Testing, security and CI

Labels: **Documented** (in Logitech's SDK docs, page named), **Verified** (checked on a device or in CI, with the date), **Inferred** (reasoned, not yet checked).

## Testing

- `PluginApi.dll` is reference-only: nobody can read its source, and its base classes need the Logi Plugin Service to behave as they do on a device. Wrong guesses about SDK behaviour compile and then misbehave on the device, where unit tests can't see them.
- Put the seam between "get data or talk to the SDK" and "decide what to do with it". Move the deciding part (state machines, parsing, layout, formatting, ordering) into plain classes or static methods with no SDK types in their signatures, and test those first. Keep the SDK classes (`RunCommand`, `GetCommandImage`, `ApplyAdjustment`, `AddParameter` calls) thin, and check them on a device.
- Don't make subclassing or mocking SDK base classes the main approach: they need the real service.
- Put the SDK and the outside world (the app's API, network, file system, clock) behind small interfaces, so the logic can be tested with fakes.
- **Verified**: a test project that references the plugin project builds it, and that build deploys to the device (see `build-and-deploy.md`). Two working options: compile the plugin's logic folders into the test project as linked files (`<Compile Include="..\..\src\Helpers\**\*.cs" Link="Plugin\Helpers\%(RecursiveDir)%(Filename)%(Extension)" />`), or keep the project reference and always pass `-p:PluginDir=<scratch>`.
- Test projects that compile any SDK-facing code need the Plugin API. With Plugin API 6.4 or later they can reference the `LogiPluginApi` NuGet package (see CI below). Otherwise they reference the installed `PluginApi.dll` (from `C:\Program Files\Logi\LogiPluginService\` on Windows, `/Applications/Utilities/LogiPluginService.app/Contents/MonoBundle/` on macOS), so the machine needs Logi Options+.
- Things worth a test because they fail silently on a device: event names that must match across code and YAML (haptics), every action class having an action symbol and every symbol a class, the manifest's `pluginFolder*` values.
- **Device checks can't be automated.** After a change, say what to check on a device: the action, the device and key size, and the state to look at. A short checklist: actions appear under the right group; parameterised commands ignore a null or empty parameter; the display updates after a state change; offline or failure shows a placeholder, not a blank or frozen key; rebuilding while running leaves no duplicate timers or handlers; each device in `supportedDevices` works.

## Lifecycle and threading

- The plugin constructor should do no I/O. Start things in `Load()` and undo exactly the same things in `Unload()`: unsubscribe, stop timers, cancel work, dispose.
- Don't block SDK callbacks (`RunCommand`, `ApplyAdjustment`, render methods): no `Thread.Sleep`, `.Result` or `.Wait()`. Start async work with `Task.Run`, catch and log its exceptions, then refresh the image.
- Guard `actionParameter` in parameterised commands.

## Settings and secrets

- **Documented** (Managing Plugin Settings): `SetPluginSetting(name, value, backupOnline)` and `TryGetPluginSetting(name, out value)` on `Plugin` (from an action, through `this.Plugin`). Names and values are strings, names are case-insensitive, and the service stores them encrypted. `backupOnline: true` backs the setting up to the user's Logi cloud account.
- Store tokens and passwords there with `backupOnline: false`. Never log them, not even at debug level.
- **Verified** (2026-10): values typed into an Action Editor control are saved in plaintext in the device profile (`ProfileInfo.json`) by the Logi Plugin Service. If a secret has to be entered through one, move it into plugin settings when it's saved, and let an empty field keep the stored value so users can clear the field.
- Keep the settings calls in the plugin class and pass values into services, so the services stay testable.

## PluginApi.dll and licensing

- `PluginApi.dll` and the Logi Plugin Service are Logitech's proprietary software, installed with Logi Options+. Never commit `PluginApi.dll` to a repository or ship it inside a package. Reference it from the install folder with `<Private>false</Private>` in the plugin project, so it isn't copied to the output.
- **Documented** (LogiPluginTool 6.4.2 release notes on NuGet): since 6.4.2 Logitech also publishes the Plugin API on nuget.org as `LogiPluginApi` (first version 6.4.2.3567, .NET 10, Logi Plugin Service 6.4 or later), under the Logitech Marketplace Developer Agreement. Restoring it from NuGet is fine; committing or shipping the DLL still isn't.
- **Documented** (Marketplace Approval Guidelines): plugin licences must be compatible with the Logitech Marketplace Developer Agreement.

## CI

- **Documented** (LogiPluginTool 6.4.2 release notes): a plugin that targets .NET 10 and references the `LogiPluginApi` NuGet package builds without Logi Plugin Service, so CI needs no Logi Options+ install, and can run on Linux for the build and tests. Prefer this for plugins that can require service 6.4 or later.
- **Inferred**: with the NuGet reference, the DLL may be copied to the build output like any package. The 6.4.2 `pack` leaves it out of the package, but keep the check below that fails the build if `PluginApi.dll` is in the Release output, and if it trips, exclude the runtime assets from the reference rather than deleting the check. Confirm by listing `bin/Release` and the unzipped `.lplug4`.
- Pin `logiplugintool` in `dotnet-tools.json` and bump it with the service: see "Tool and service versions" in `build-and-deploy.md` for what changed in 6.4.2 and 6.5.

**Verified** (2026-11, GitHub Actions on `windows-latest`), for plugins that still reference the installed `PluginApi.dll`:

- To build in CI, install Logi Options+ on the runner from Logitech's own download, then build. Check the installer's Authenticode signature (status `Valid`, subject containing `O=Logitech`) before running it, because no hash is published. Run it with `/quiet /analytics no /sso no /update no /dfu no`.
- The installer hands off to a child setup process: `PluginApi.dll` appears up to a minute after it exits, so wait for the file (with a time limit) and then check its signature too.
- Fail the build if `PluginApi.dll` appears in the Release output, so it can never end up in a package.
- Pin every action to a commit SHA, give the workflow a top-level `permissions: contents: read`, and add wider scopes only on the jobs that need them.
- Audit NuGet packages with `dotnet list <project> package --vulnerable --include-transitive`. It doesn't cover the DLLs installed alongside `PluginApi.dll`.
- A release workflow can build the package from a pushed `vX.Y.Z` tag: check the csproj and manifest versions match the tag, pack, run `logiplugintool verify`, and publish.

# Actions, images and icons

Labels: **Documented** (in Logitech's SDK docs, page named), **Verified** (checked on a device, with the date), **Inferred** (reasoned, not yet checked).

## How actions are found and stored

- **Verified**: the SDK finds actions by reflection. Every non-abstract `PluginDynamicCommand`, `PluginDynamicAdjustment`, `PluginDynamicFolder` or `ActionEditorCommand` subclass with a public parameterless constructor appears in the action list. There's no registration file.
- **Verified**: buttons users have placed are stored against the action class's full name (namespace and class). Renaming or moving a released action class breaks every button users placed with it: treat it as a breaking change, or keep the name. Parameter names in parameterised commands are stored the same way, so renaming a parameter breaks its buttons too (**Inferred** from the same mechanism).

## Text or image: pick one

- A `PluginDynamicCommand` shows either text (override `GetCommandDisplayName`) or an image it draws (override `GetCommandImage`). Overriding both is a common mistake.
- **Verified** (2026-09-20, Loupedeck Live S and MX Creative Keypad): an image-only command must set `this.IsWidget = true`, including one with parameters. Without it, the display name is drawn as a title over the image, even though `GetCommandImage` is overridden. The action list still shows the display name. Don't work around it by returning an empty display name.
- **Verified** (2026-09, MX Creative Keypad): `ActionEditorCommand` images never reach the keypad. With `IsWidget = true` and a working `GetCommandImage`, the key only ever shows the static display name, although the same action draws correctly on a Loupedeck CT and `GetCommandImage` is called and returns a valid bitmap. `PluginDynamicCommand` and `PluginDynamicFolder` images do render on the keypad. Build any action that needs a custom image on those, and don't re-debug rendering code when this happens.
- **Verified** (2026-10): once a user types their own caption for a button, it permanently replaces `GetCommandDisplayName`, with no known way to reset it. Draw anything users must always see into the image.

## Refreshing

- `this.ActionImageChanged(parameter)` for one parameter, `this.ActionImageChanged()` for the whole command, `this.AdjustmentValueChanged()` for an adjustment's value, `this.ButtonActionNamesChanged()` after a folder's button list changes. To rebuild parameters at runtime: `RemoveAllParameters()`, `AddParameter(...)` for each, then `ParametersChanged()`.
- `GetCommandImage` is called often. Render from state already in memory: never do I/O or block there.

## Dynamic folders

**Verified** (2026-10, MX Creative Keypad, Loupedeck Live S and CT):

- Folder key images get a caption: the SDK shrinks the image and draws the display name under it. Folders have no `IsWidget`; return `String.Empty` from `GetCommandDisplayName` to let the image fill the key.
- The Back key can't be removed. With `ButtonArea` it takes slot 0 on all three devices. With `None` it stays in slot 0 on the keypad and Live S, and moves to the side strip on the CT. Override `GetNavigationArea`; the `Navigation` property is obsolete.
- Buttons fill left to right, top to bottom, at the device's real width, after the Back key. Extra buttons spill onto an automatic second page.
- `GetButtonPressActionNames(DeviceType)` receives the real device type, so a folder can lay itself out per device.
- Folder overrides are `public`; command and adjustment overrides are `protected`. Check signatures in the API pages before writing one.

## Icon colours

- **Documented** (Vector Images; Icon Templates): icon templates (`.ict`) and plugin colour settings replace the colours of a monochrome SVG (the template's `imageColor`, white by default). Multicolour SVGs keep their own colours. Background and text colours follow the settings either way.
- **Verified** (2026-10-13): drawing a single-colour icon onto a bitmap first did not stop the tinting. Adding a tiny element in a second colour (for example a half-unit `#FF00FF` square in a corner) made every icon keep its colours on the device. Generate the marker with the icon, not by hand.
- **Verified** (2026-10-11): to draw an SVG inside a composed `BitmapBuilder` image, render it at the exact size with `VectorImage` (`Load(svgXml)`, then `ToBitmap(width, height)`), which is public in `PluginApi.dll` but not in the docs. `BitmapImage.FromSvg(xml)` drawn scaled came out blank (it reported a size of -1 x -1).

## Action symbols

- **Documented** (Action Symbols): small SVGs shown next to action names in the Logi Options+ action picker. One per action, in the package's `actionsymbols` folder. Missing ones are replaced with a generic symbol. Restart the Logi Plugin Service after adding them.
- **Documented** (Action Symbols, "naming"; the plugin-structure page only says "a predefined naming convention", so look on the Action Symbols page): the file name is the action class's full name, `<Namespace>.<Class>.svg`, for example `Loupedeck.MyPlugin.MicMuteCommand.svg`. Per-parameter symbols are `<Namespace>.<Class>___<parameter>.svg`, falling back to the class symbol.
- **Verified** (2026-10): black on a transparent background displays correctly in the picker. Loupedeck's own software doesn't show symbols.
- Symbols aren't loaded by code, so they don't need to be embedded resources. A test that checks every action class has a symbol, and every symbol a class, stops them drifting.

## Embedded resources

- **Verified**: the template's resource helper finds embedded files by file name only, so no namespace prefix is needed. The file must be an `<EmbeddedResource>` in the csproj.

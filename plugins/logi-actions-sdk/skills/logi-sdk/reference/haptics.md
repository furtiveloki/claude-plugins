# Haptics

Labels: **Documented** (in Logitech's SDK docs, page named), **Verified** (checked on a device, with the date), **Inferred** (reasoned, not yet checked).

- **Documented** (Haptics Overview; Supported Devices): new in Plugin API 6.2.1 (Logi Options+ 1.95). The MX Master 4 mouse is the only device that plays haptics. A plugin can't make a Loupedeck or MX Creative Console vibrate: it raises an event, and Logi Options+ plays a waveform on a connected MX Master 4.
- **Documented** (Haptics Getting Started; Tutorial): there is no haptics API as such, only plugin events plus a mapping file:
  1. Declare `pluginCapabilities: - HasHapticMapping` in `LoupedeckPackage.yaml`.
  2. List the events in the package's `events/DefaultEventSource.yaml` (`events:` entries with `name`, `displayName`, optional `description`).
  3. Map events to waveforms in `events/extra/eventMapping.yaml`: under `haptics:`, per event a `DEFAULT: <waveform>`, and optionally device-specific keys such as `MX Master 4: <waveform>`. Always give `DEFAULT`.
  4. In code, register with `this.PluginEvents.AddEvent(name, displayName, description)` in `Plugin.Load()` (from an action: `this.Plugin.PluginEvents`), and fire with `PluginEvents.RaiseEvent(name)`.
- Event names start with a Latin letter or `_`, continue with letters, digits or `_`, are case-sensitive, and must match exactly in the code and both YAML files.
- Waveform names are listed on the Haptics Getting Started page. Look them up there rather than from memory.
- **Documented** (Best Practices): subtle waveforms for frequent events, stronger ones for important notifications, and don't trigger haptics too often.
- **Verified** (2026-09-20, MX Master 4): YAML files plus `AddEvent` calls work end to end. Whether the YAML alone is enough without `AddEvent` is **untested**; the tutorial does both.
- A mismatched event name fails silently: the mouse never vibrates. Add a test that reads the YAML files and compares the names with the constants in code.
- **Verified**: to confirm events reach the service without the mouse, use the `enablelogs` file described in `build-and-deploy.md`.
- **Inferred**: the manifest's `minimumLoupedeckVersion` names a service version, and the docs don't say which one matches Plugin API 6.2.1. Wrap haptics setup so an older service logs and carries on without it.

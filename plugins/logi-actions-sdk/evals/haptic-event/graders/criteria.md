---
type: llm
weight: 1
---

The answer registers an event with PluginEvents.AddEvent (from the plugin, or via this.Plugin.PluginEvents in a command) and raises it with PluginEvents.RaiseEvent when the button is pressed. It mentions the event source YAML (DefaultEventSource.yaml) or the haptic mapping that connects the event to a waveform. It does not invent other haptics APIs.

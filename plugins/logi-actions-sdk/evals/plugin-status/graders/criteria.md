---
type: llm
weight: 1
---

The answer uses the Plugin class's OnPluginStatusChanged method: PluginStatus.Error (or Warning) with a message, plus the overload that takes a support URL and link title, and PluginStatus.Normal to clear it once connected. From an action class it calls this.Plugin.OnPluginStatusChanged. It does not invent other status APIs.

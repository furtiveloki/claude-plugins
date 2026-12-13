---
type: llm
weight: 1
---

The answer explains that building the template project writes a .link file into the Logi Plugin Service Plugins folder pointing at the build output (and asks the service to reload the plugin), so a normal build makes the service load that build. It gives at least one concrete way to avoid it, such as overriding the PluginDir MSBuild property with a scratch folder (-p:PluginDir=...), running only the compile target, or temporarily renaming the .link file.

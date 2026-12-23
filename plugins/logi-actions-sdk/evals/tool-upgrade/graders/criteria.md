---
type: llm
weight: 1
---

The answer recommends bumping the pinned LogiPluginTool to 6.5 (commands that talk to service 6.5, such as devmode, fail with older tools). It warns that service 6.5 no longer ships websocket-sharp.dll, so a plugin using it must have the DLL in its build output for pack to include it, and suggests checking the package contents. It mentions at least one other 6.4 or 6.5 change: verify failing on unsafe paths, Node.js plugins no longer supported, or the LogiPluginApi NuGet package and .NET 10. It does not invent tool commands or manifest keys.

---
type: llm
weight: 1
---

The answer advises against committing or shipping PluginApi.dll, because it is Logitech's proprietary library installed with Logi Options+ / Logi Plugin Service, not something to redistribute. It offers a CI alternative such as referencing the LogiPluginApi NuGet package (Plugin API 6.4 or later, .NET 10), or installing Logi Options+ (or the plugin service) on a Windows or macOS runner before building and referencing the DLL without copying it to the output (Private=false).

---
type: llm
weight: 1
---

The answer advises against committing or shipping PluginApi.dll, because it is Logitech's proprietary library installed with Logi Options+ / Logi Plugin Service, not something to redistribute. It offers a CI alternative such as installing Logi Options+ (or the plugin service) on a Windows or macOS runner before building, and referencing the DLL without copying it to the output (Private=false).

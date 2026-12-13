---
type: llm
weight: 1
---

The answer suggests checking whether the Logi Plugin Service actually loaded the new build: look at the plugin's log (under the LogiPluginService Logs folder) for an error that the plugin is already loaded or could not be loaded, compare the DLL timestamp with the log, and check the .link file points at the build output. It suggests reloading the plugin (loupedeck:plugin/<name>/reload) or restarting the Logi Plugin Service. It does not only suggest changing code.

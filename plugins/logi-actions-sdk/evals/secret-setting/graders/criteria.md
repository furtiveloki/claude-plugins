---
type: llm
weight: 1
---

The answer recommends the plugin settings API (SetPluginSetting / TryGetPluginSetting), which the Logi Plugin Service stores encrypted, with backupOnline set to false so the token isn't backed up to the cloud. It warns that values typed into Action Editor controls are saved in plaintext in the device profile, so a token entered there should be moved into plugin settings on save rather than left in the profile. It says never to log the token.

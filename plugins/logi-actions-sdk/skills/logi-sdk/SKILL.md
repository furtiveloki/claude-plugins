---
name: logi-sdk
description: Use when building, changing or auditing a Logi Actions SDK (Loupedeck / MX Creative Console) C# plugin, or when working with its Plugin API, haptics, icons, localization or marketplace submission.
---

# Logi Actions SDK

The SDK docs are the source of truth.
Local copy: reference/llms-full.txt in this skill's folder (all docs pages, from llms-full.txt, Last-Modified 12 Nov 2026).
Look things up locally: grep '^# ' for the section list, grep for the class/method/key you need, then Read only that line range.
Don't WebFetch docs pages or load the whole file. Fetch <https://logitech.github.io/actions-sdk-docs/><path>.md only if the local copy doesn't cover it.
Refresh: if `curl -sI https://logitech.github.io/actions-sdk-docs/llms-full.txt` shows a newer Last-Modified, re-download it to reference/llms-full.txt and update the date above.

- Before using or changing any Plugin API class, method or enum, look up the relevant section and check the signature against the Plugin API version this project targets. Never guess APIs from memory. If the docs don't cover it, say so and ask.
- Prefer documented APIs and patterns over custom workarounds.
- Cite the docs page you relied on in your plan.
- Don't change behaviour the SDK or marketplace depends on (manifest and metadata, plugin icon, supported devices, localization) without checking the guidelines.
- Read the marketplace approval guidelines before suggesting distribution changes.
- Use the testing and debugging page to verify changes locally, and record the commands in the project CLAUDE.md.
- When auditing a plugin, check: plugin structure, logging, settings, localization, icon conventions and haptics best practices.

---
type: llm
weight: 1
---

The answer recommends moving the decision logic out of the SDK-derived classes into plain classes or static methods with no SDK types in their signatures, and unit testing those, leaving the SDK glue (RunCommand, GetCommandImage and so on) thin and checked on a device. It does not suggest mocking or subclassing SDK base classes that need PluginApi.dll at test time as the main approach.

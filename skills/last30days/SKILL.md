---
name: last30days
description: Use the Last30Days research engine when the user explicitly asks for Last30Days or its recent cross-platform research workflow.
---

# Last30Days

Use the [pinned Last30Days skill and runtime](https://github.com/SoundsguyZA/last30days-skill/tree/7b4eb89f74979945734c6c8601ef25f78e5ce476/skills/last30days). The engine requires Python 3.12 or newer.

1. Locate the pinned skill in `sources/last30days-skill/skills/last30days/`, or retrieve the package at the linked revision into the task workspace if the host has a terminal. Keep the runtime scripts and references together. Read the source `SKILL.md` and its runtime reference before invoking the engine.
2. Check the local runtime and available sources. Use already configured public research sources and provider connections within the request. Leave hooks, browser sessions and new provider credentials to explicit user setup. If a provider is unavailable, report which sources were available.
3. Run the research workflow and report its coverage and sources. If the host lacks a terminal or Python, explain that the native engine is unavailable there. When the user still wants the research, use an available web research tool and label the method used.

Handle normal workspace setup on the user's behalf. The workflow uses the existing Aluna Skills MCP connection.
---
name: web-artifacts-builder
description: Use the Anthropic Web Artifacts Builder when the user requests that workflow for a React-based HTML artifact.
---

# Web Artifacts Builder

Open the [pinned source skill](https://github.com/SoundsguyZA/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/web-artifacts-builder/SKILL.md) and use its workflow. Use the pinned starter and build scripts in the workspace when a build is required. Check the host's Node.js and package manager before starting.

When a referenced file or script is needed, use the [matching source directory](https://github.com/SoundsguyZA/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/web-artifacts-builder). If the sources are already checked out, use `sources/anthropics-skills/skills/web-artifacts-builder/`. Otherwise retrieve only the required files from the pinned revision into the task workspace or read them directly when no execution is needed. Preserve the directory layout for assets and scripts. Use the licences that accompany the source files.

Handle retrieval and ordinary workspace setup for the user where the host permits it. For a required runtime, report the specific missing dependency and the smallest available setup step.
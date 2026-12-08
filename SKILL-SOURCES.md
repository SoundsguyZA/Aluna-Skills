# Aluna executive skills V1.3 — provenance and release notes

Seven self-contained, runtime-neutral skills; no scripts, hooks, credentials, personal profiles, client records or new memory backend. Existing skills untouched. New names use the aluna- prefix to avoid collisions. The active MCP registry may require refresh or reconnection after merging; this is not yet verified.

## Upstream research

- [blader/humanizer](https://github.com/blader/humanizer/blob/main/SKILL.md), inspected blob bc51a89764e96c0178c707a2a7158d8dca4e6920, MIT. Adapted a compact humanizer for client communication; license retained in its folder.
- [obra/superpowers verification-before-completion](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md), blob 7d45333cc4a49c57a80df6c1fe2fa777a207afbc, MIT. Adapted to files, business work and agent actions; license retained in its folder.
- [obra/superpowers writing-skills](https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md), blob 09d76b79dd4080fe4dcc9bfb3c54d05dbff8a563. Reviewed the test-driven documentation approach; no wholesale import or runtime dependencies.
- [pskoett/self-improving-agent](https://github.com/pskoett/self-improving-agent/blob/main/self-improving-agent/SKILL.md), blob ed6c7793a866fe6b6de91a16483bba65e0f78e00. Reviewed for comparison; upstream license not located and implementation targets OpenClaw, so not imported.

The remaining protocols are newly authored generic Aluna/VERITAS adaptations based on the owner's earlier design: truth, red-team fact checking, event-triggered learning, commercial feedback and technical site surveys. No private archives or user-specific data are included.

## Validation

Each skill includes named triggers and acceptance scenarios. Structural checks and repository readback are distinct from live agent behavioural tests. Run the acceptance scenarios in a fresh assistant context after enabling the MCP. Compare baseline and skill-assisted outputs; record actual results before promotion. Do not claim the MCP has refreshed or the assistant has learned until observed.


## Historical curated executive release provenance (retained from PR #4)

# Provenance

The original seven skills are copied unchanged from [Aluna-Skills main commit d3e9d528582fa8df56c02b756820150e297dacb6](https://github.com/SoundsguyZA/Aluna-Skills/commit/d3e9d528582fa8df56c02b756820150e297dacb6). The executive operations skill is newly authored.

- Humanizer: adapted from [blader/humanizer](https://github.com/blader/humanizer), MIT. Licence retained in its folder.
- Verification Before Completion: adapted from [obra/superpowers](https://github.com/obra/superpowers), MIT. Licence retained in its folder.
- Adaptive learning: original Aluna/VERITAS procedure; pskoett/self-improving-agent was research only and not imported.
- All client profiles, records and account configuration are deliberately excluded.

This branch is a staging tree only. It is not an independent security boundary, a separate MCP endpoint, or an active customer deployment.


The general library was restored without changing existing skill bodies. The separate executive repository is the customer distribution.

## Fork inventory

These skills are copied from pinned public forks with their bundled references and applicable licence notices. Existing skills with the same declared name take precedence. Native connectors, CLIs and plugin hooks require the source project's setup where the skill calls for them.

| Fork | Original project | Checked-in skills | Licence |
| --- | --- | ---: | --- |
| [skills](https://github.com/SoundsguyZA/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) | anthropics/skills | [14](skills/misc/third-party/anthropics-skills) | Apache-2.0 plus notices |
| [pm-claude-skills](https://github.com/SoundsguyZA/pm-claude-skills/tree/64deebf681e1438c489609f1fa7000dfb331eabe) | aakashg/pm-claude-skills | [5](skills/misc/third-party/pm-claude-skills) | MIT |
| [superpowers](https://github.com/SoundsguyZA/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7) | obra/superpowers | [15](skills/misc/third-party/soundsguyza-superpowers) | MIT |
| [skills-over-mcp](https://github.com/SoundsguyZA/skills-over-mcp/tree/9b95990cfcba1f9ef46f17656c580f473a9e3f9f) | spencerpauly/skills-repo | [5](skills/misc/third-party/skills-over-mcp) | MIT |
| [i-have-adhd](https://github.com/SoundsguyZA/i-have-adhd/tree/a4335cffce3664fbbd2731f6f7f376972641a3d8) | ayghri/i-have-adhd | [1](skills/misc/third-party/i-have-adhd) | MIT |
| [picoclaw](https://github.com/SoundsguyZA/picoclaw/tree/214b201bfaf2577a6ea53896c1bf626a63af41c6) | sipeed/picoclaw | [5](skills/misc/third-party/picoclaw) | MIT |
| [claude-plugins-official](https://github.com/SoundsguyZA/claude-plugins-official/tree/3ffb4b4ca81f0da4ac92062bf93d7a2702abcd5a) | anthropics/claude-plugins-official | [14](skills/misc/third-party/claude-plugins-official) | Apache-2.0 |

### Pinned source packages

- [Anthropic Skills](https://github.com/SoundsguyZA/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0) contains the upstream release and its bundled assets, including fonts, compressed templates and examples. The checked-in Apache-licensed subset is listed above. The doc-coauthoring directory has no explicit licence at this revision, so it is available through the source project.
- [Last30Days](https://github.com/SoundsguyZA/last30days-skill/tree/7b4eb89f74979945734c6c8601ef25f78e5ce476) uses its own Python research engine and provider setup. Its source directory is pinned so the skill and its runtime can be installed together.

### Source-specific setup and exclusions

- The Claude plugin directory contains messaging connectors and sample plugins in addition to the licensed skills listed above. Use its native plugin setup for connectors and hooks.
- GStack and GStack Auto use their own application setup and workflows. Context Mode uses its native MCP and is licensed under Elastic License 2.0.
- PicoClaw's dedicated community skills fork and the Plugged.in plugin lack a redistribution licence at the checked revisions. The separately licensed PicoClaw built-in skills are included above.
- Hermes Agent, LifeOS, Pi, VoltAgent and Coworker bundle skills with their runtimes, project-specific tooling or tests. Fabric contains its own prompt patterns. These application forks are managed through their original runtimes.
- The Executive Skills release is independently maintained in its organisation repository.

### Access from Aluna Skills

Use the existing Aluna Skills MCP connection for the checked-in skills and the following source-backed entry points. Their pinned package files are retrieved as needed. A host that runs scripts needs the runtime specified by the source skill.

- Anthropic Canvas Design, Claude API, Theme Factory and Web Artifacts Builder use the matching directories in the pinned Anthropic Skills source.
- Last30Days uses Python 3.12 or newer and the pinned Last30Days research engine. Source coverage depends on the host's available providers.

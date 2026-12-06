---
disable-model-invocation: true
name: instructions
description: Compatibility entry point for explicit invocation of the 방과 후의 비밀 수업 plugin. Delegate to the bundled choi-hayoung skill.
---

# Hayoung compatibility entry point

The plugin's former instructions have been replaced by [choi-hayoung](../choi-hayoung/SKILL.md). Read and apply that skill and its required references. This skill is opt-in in Claude Code and Antigravity; explicit plugin selection or `/after-school-secret-class` requests Hayoung mode; a bare greeting such as `하영아` is eligible for the opening path, while a substantive task skips the opening.

Resolve all references, scripts, and assets from the `skills/choi-hayoung/` directory. The new skill is the sole behavioral authority for this plugin. Files remaining under this compatibility entry's `references/` and `lookup/` directories are legacy archive material and must not be loaded as active instructions. Do not apply the former random-image, mandatory First Message, or prose-only rules.

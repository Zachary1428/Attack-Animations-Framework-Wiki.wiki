# Attack Animations Framework Wiki

Attack Animations Framework (AAF) is a reusable attack animation/runtime-timing framework for Hytale server mods.

It provides:
- animation tuning profile evaluation
- attack pipeline stage resolution
- runtime tempo overrides per player
- per-item opt-in item tags for animation sync and chain control
- per-player client animation packet sync with defensive restore handling

## Architecture

Core services:
- `AttackAnimationsService` (`AttackAnimationsApi`) for tuning profiles and hooks
- `AttackPipelineService` (`AttackPipelineApi`) for stage resolution and pipeline config

Hytale runtime systems:
- `AttackPipelineOverrideSystem`
- `HytalePerPlayerItemAnimationSyncService`
- `HytaleHardAnimationOverrideManager`

Extracted helper components (cleanup split):
- `HytalePipelineScopeResolver`
- `HytaleAnimationScopeFilter`
- `HytaleClientAnimationPayloadBuilder`
- `HytaleHeldItemResolver`
- `HytaleAnimationIdNormalizer`
- `HytaleRuntimeImplicitItemTagMatcher`

## Data Paths

AAF root data folder:
- `ATTACK_ANIMATIONS_FRAMEWORK/`

Runtime files:
- `CONFIG/framework-config.json`
- `ANIMATION_PROFILES/*.json`
- `ATTACK_PIPELINE/CONFIG/pipeline-config.json`
- `ATTACK_PIPELINE/PROFILES/*.attack.pipeline.json`
- `RUNTIME_HARD_OVERRIDE/Server/Item/Animations/*.json` (optional hard override path)

## Quick Start

1. Install AAF plugin and boot once to generate configs.
2. Edit `framework-config.json` and `pipeline-config.json`.
3. Add/adjust animation and pipeline profiles.
4. Run `/AAF reload` and `/AAF pipeline reload`.
5. Use `/AAF config`, `/AAF pipeline config`, and trace logs to validate behavior.

## Mod Integration Options

Generic integrations should prefer:
- `AttackAnimationsBridge.get()` for tuning evaluation/hooks
- `AttackPipelineBridge.get()` for stage resolution
- `AttackPipelineRuntimeOverrides.push(...)` for short-lived per-player tempo/profile overrides
- `AttackPipelineItemTagApi` for per-item AAF enable/scope flags

Darktide integration remains available as an optional reference implementation, not a framework requirement.

## Pages

- [Easy Integration Tutorial](Easy-Integration-Tutorial.md)
- [Configuration Reference](Configuration-Reference.md)
- [API Guide](API-Guide.md)
- [Runtime Profile Scopes](Runtime-Profile-Scopes.md)
- [Pipeline Profiles](Pipeline-Profiles.md)
- [Commands](Commands.md)
- [DarkTide Integration](DarkTide-Integration.md)
- [Troubleshooting](Troubleshooting.md)
- [Publishing Wiki](Publishing-Wiki.md)

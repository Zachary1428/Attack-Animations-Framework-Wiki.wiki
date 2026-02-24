# Pipeline Profiles

AAF pipeline profiles define stage timing, root interactions, and chain progression.

## File location

- `ATTACK_ANIMATIONS_FRAMEWORK/ATTACK_PIPELINE/PROFILES/*.attack.pipeline.json`

## Top-level schema

- `profileId`
- `enabled`
- `source`
- `entryStageId`
- `stages` (map keyed by stage id)

## Stage schema

- `enabled`
- `stageId`
- `animationId`
- `rootInteractionId`
- `durationSeconds`
- `damageWindowStartSeconds`
- `damageWindowEndSeconds`
- `cooldownSeconds`
- `speedMultiplier`
- `nextStageId`
- `canQueueNext`

## Generic profile strategy

Recommended profile set:
- `default` (stable baseline)
- `melee_tempo` (moderate boost)
- `melee_tempo_ultra` (aggressive test profile)

Use `fullTakeoverProfilePriority` in `pipeline-config.json` to control fallback order.

## Integration stage hints

External mods can pass explicit stage IDs when pushing runtime overrides.
If no stage hint is passed, stage resolution uses the profile entry stage and chain rules.

## Related

- [Configuration Reference](Configuration-Reference.md)
- [Runtime Profile Scopes](Runtime-Profile-Scopes.md)
- [API Guide](API-Guide.md)
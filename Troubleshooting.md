# Troubleshooting

## Symptom: Copper sword speeds up but other weapons do not

Check:

1. `pipeline-config.json` has intended ids in:
   - `runtimeProfileScopedAnimationIds`
   - `clientPacketAnimationIds`
2. Runtime profile id from integrator matches scope key (for example `darktide_blade_tempo_expanded`).
3. Active weapon chain roots are melee and not excluded by scope.
4. Reloaded config or restarted server after changes.

Use logs:

- `[AAF-PIPELINE] Config loaded ... strictRuntimeScopes=... scopedProfiles=...`
- `[AAF TRACE] profile=... animationId=...`

## Symptom: Animation speed leaks after swapping items

Check:

1. Held item metadata contains expected attack-speed enchant state.
2. Runtime override expires properly.
3. Client packet sync restore path is running.

Look for:

- `[AAF-PIPELINE CLIENT SYNC] ... mode=restore ...`
- `held_item_guard`
- `held_animation_scope_mismatch`

## Symptom: No visible speed change

Check:

1. `clientPacketAnimationSyncEnabled=true`
2. `clientPacketAnimationScale > 0`
3. `clientPacketAnimationMinSpeed` and `clientPacketAnimationMaxSpeed` are sane.
4. Runtime override is actually being pushed while attacking.
5. Profile rules match the animation/interactions being used.

## Symptom: Override not starting

Check:

1. `hardOverrideEnabled=true`
2. `overrideInteractionTypes` includes active chain types.
3. Scope tokens include active profile ids and weapon families.
4. `fallbackToVanillaOnFailure=true` to avoid dead interaction states while tuning.

# Configuration Reference

## `framework-config.json`

Core animation tuning service config.

- `traceLoggingEnabled`
- `defaultProfileId`
- `minSpeedMultiplier`
- `maxSpeedMultiplier`
- `minRuntimeSeconds`
- `minCooldownSeconds`
- `profileByAnimationsId` (maps animation family to profile id)

Example:

```json
{
  "traceLoggingEnabled": true,
  "defaultProfileId": "default",
  "profileByAnimationsId": {
    "Sword": "default"
  }
}
```

## `pipeline-config.json`

Custom attack pipeline and packet sync config.

Main keys:

- `experimentalCustomPipelineEnabled`
- `hardOverrideEnabled`
- `fallbackToVanillaOnFailure`
- `fullTakeoverEnabled`
- `overrideInteractionTypes`
- `weaponRootAllowTokens`
- `animationCadenceHijackEnabled`
- `animationProgressHijackEnabled`
- `clientPacketAnimationSyncEnabled`
- `clientPacketAnimationScale`
- `clientPacketAnimationMinSpeed`
- `clientPacketAnimationMaxSpeed`
- `clientPacketAnimationIds`
- `defaultProfileId`
- `minStageSeconds`
- `comboResetSeconds`

Scoped runtime keys:

- `strictRuntimeProfileScopesEnabled`
- `runtimeProfileScopedAnimationIds`
- `runtimeProfileScopedRootAllowTokens`

When strict runtime scope is enabled, runtime overrides only affect ids/roots registered for the matching profile key.

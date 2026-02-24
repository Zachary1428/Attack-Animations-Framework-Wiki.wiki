# Configuration Reference

This page documents AAF runtime config files and high-impact keys.

## 1. `framework-config.json`

Path:
- `ATTACK_ANIMATIONS_FRAMEWORK/CONFIG/framework-config.json`

Primary keys:
- `traceLoggingEnabled`
- `defaultProfileId`
- `minSpeedMultiplier`
- `maxSpeedMultiplier`
- `minRuntimeSeconds`
- `minCooldownSeconds`
- `profileByAnimationsId`

Purpose:
- controls baseline profile evaluation and clamps used by `AttackAnimationsService`

## 2. `pipeline-config.json`

Path:
- `ATTACK_ANIMATIONS_FRAMEWORK/ATTACK_PIPELINE/CONFIG/pipeline-config.json`

### Core pipeline toggles
- `experimentalCustomPipelineEnabled`
- `traceLoggingEnabled`
- `hardOverrideEnabled`
- `fallbackToVanillaOnFailure`
- `fullTakeoverEnabled`

### Interaction scope
- `overrideInteractionTypes`
- `weaponRootAllowTokens`
- `strictRuntimeProfileScopesEnabled`
- `runtimeProfileScopedAnimationIds`
- `runtimeProfileScopedRootAllowTokens`

### Tempo/cadence/progress controls
- `animationCadenceHijackEnabled`
- `animationCadenceScale`
- `animationCadenceMaxExtraPerTickSeconds`
- `animationProgressHijackEnabled`
- `animationProgressScale`
- `animationProgressMaxExtraPerTick`

### Hard asset override controls
- `hardAssetAnimationOverrideEnabled`
- `hardAssetAnimationRequiredPluginIds`
- `hardAssetAnimationOnlyWhenDarktidePresent` (legacy compatibility flag)
- `hardAssetAnimationOverrideMultiplier`
- `hardAssetAnimationOverrideMaxSpeed`
- `hardAssetAnimationDefaultAttackSpeed`
- `hardAssetAnimationIds`

### Runtime override implicit matching
- `runtimeOverrideImplicitProfileTokens`
- `runtimeOverrideImplicitEnchantKeyTokens`
- `runtimeOverrideImplicitMetadataPaths`
- `requireAafItemTagForRuntimeOverride`
- `runtimeOverrideRequiredForChainControl`

### Client packet sync controls
- `clientPacketAnimationSyncEnabled`
- `clientPacketGlobalScopeEnabled`
- `clientPacketAnimationScale`
- `clientPacketAnimationMinSpeed`
- `clientPacketAnimationMaxSpeed`
- `clientPacketAnimationIds`

### Stage timing defaults
- `defaultProfileId`
- `minStageSeconds`
- `comboResetSeconds`
- `chainCooldownScale`
- `minChainCooldownMs`
- `fullTakeoverProfilePriority`
- `profileByAnimationsId`

## 3. Generic default profile naming

Generic baseline IDs now include:
- `melee_tempo_sample`
- `melee_tempo`
- `melee_tempo_ultra`

Legacy Darktide IDs are still supported for compatibility.

## 4. Reload and validation

After config edits:
1. `/AAF reload`
2. `/AAF pipeline reload`
3. `/AAF config`
4. `/AAF pipeline config`

Recommended during tuning:
- temporarily set `traceLoggingEnabled=true` then disable in production.
# API Guide

This page documents the integration surface for external mods.

## 1. Bridges

### `AttackAnimationsBridge`

Class:
- `com.tenebrislux.attackanimations.api.AttackAnimationsBridge`

Usage:
- `AttackAnimationsBridge.isReady()`
- `AttackAnimationsBridge.get()` -> `AttackAnimationsApi`

`AttackAnimationsApi` highlights:
- `reload()`
- `evaluate(AnimationTuningRequest)`
- `registerProfileProvider(...)`
- `registerTuningHook(...)`
- `onEvent(...)`

### `AttackPipelineBridge`

Class:
- `com.tenebrislux.attackanimations.pipeline.api.AttackPipelineBridge`

Usage:
- `AttackPipelineBridge.isReady()`
- `AttackPipelineBridge.get()` -> `AttackPipelineApi`

`AttackPipelineApi` highlights:
- `reload()`
- `isEnabled()`
- `getConfigSnapshot()`
- `resolveStage(explicitProfileId, playerAnimationsId, stageId, tempoMultiplier)`

## 2. Runtime override API

Class:
- `com.tenebrislux.attackanimations.pipeline.api.AttackPipelineRuntimeOverrides`

Methods:
- `push(playerId, explicitProfileId, explicitStageId, tempoMultiplier, ttlMs)`
- `clear(playerId)`
- `getActive(playerId, nowMs)`

Notes:
- runtime override entries are short-lived and TTL-clamped
- tempo multiplier is clamped to safe runtime ranges

## 3. Item tag API

Class:
- `com.tenebrislux.attackanimations.pipeline.api.AttackPipelineItemTagApi`

Metadata root:
- `aaf.pipeline`

Keys:
- `enabled`
- `profileId`
- `animationSync`
- `chainControl`

Common flows:
- enable item for AAF:
  - `AttackPipelineItemTagApi.enable(stack, profileId)`
- disable item for AAF:
  - `AttackPipelineItemTagApi.disable(stack)`

Behavior:
- per-item control (not global)
- supports selective animation sync or chain control disabling

## 4. Recommended integration pattern

1. Check `AttackPipelineBridge.isReady()` once at startup.
2. During combat, push runtime override only when your mod condition is active.
3. Keep TTL short and repush while condition remains active.
4. Use item tags to constrain AAF behavior to the intended item instances.
5. Clear runtime override when condition ends.
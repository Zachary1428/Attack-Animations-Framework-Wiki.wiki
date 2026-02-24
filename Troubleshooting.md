# Troubleshooting

## 1) Animation speed leaks after swap

Checks:
- runtime override TTL/clear behavior in integrator
- `runtimeOverrideRequiredForChainControl=true`
- strict runtime scopes configured correctly
- item tag state (`aaf.pipeline`) on held vs non-held items

Expected AAF log patterns:
- restore mode logs from client sync
- held item guard/scope mismatch reasons

## 2) No visible speed difference

Checks:
- `clientPacketAnimationSyncEnabled=true`
- non-zero `clientPacketAnimationScale`
- min/max packet speed bounds not clamping too tightly
- scoped animation IDs include the active weapon family

## 3) Only one weapon family changes speed

Checks:
- include all required families in:
  - `runtimeProfileScopedAnimationIds`
  - `runtimeProfileScopedRootAllowTokens`
  - `clientPacketAnimationIds`

## 4) Pipeline stage feels desynced from visual swing

Tune:
- profile stage `durationSeconds`
- profile stage `cooldownSeconds`
- `chainCooldownScale`
- `minChainCooldownMs`

Then reload pipeline and retest chain flow.

## 5) Hard override not applying

Checks:
- `hardAssetAnimationOverrideEnabled=true`
- required plugins listed in `hardAssetAnimationRequiredPluginIds` are loaded
- `hardAssetAnimationIds` contains intended animation families

## 6) Excessive logs

Set:
- `traceLoggingEnabled=false` in framework/pipeline configs after tuning.
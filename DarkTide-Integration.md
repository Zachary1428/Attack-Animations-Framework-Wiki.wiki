# DarkTide Integration

Darktide can integrate with AAF as an optional consumer.
AAF itself is generic and does not require Darktide.

## Integration points

Darktide-side calls typically use:
- `AttackAnimationsBridge` for tuning evaluation
- `AttackPipelineBridge` for stage/runtime profile resolution
- `AttackPipelineRuntimeOverrides.push(...)` for temporary tempo boosts

## Recommended mapping

- Darktide enchant/aspect conditions decide when to push overrides
- AAF runtime profile IDs should map to generic profile names where possible:
  - `melee_tempo`
  - `melee_tempo_ultra`

Legacy IDs like `darktide_blade_tempo` remain supported.

## Guarding behavior

AAF supports item-level guards via `AttackPipelineItemTagApi` and optional implicit metadata matching:
- runtime profile tokens
- enchant key tokens
- metadata path tokens

These controls prevent overrides from leaking to unrelated held items.

## Reload order during testing

1. Reload AAF (`/AAF reload`, `/AAF pipeline reload`).
2. Reload Darktide definitions (`/DRPGAdmin reloaddefs`).
3. Test held-item swaps and non-enchanted baseline behavior.
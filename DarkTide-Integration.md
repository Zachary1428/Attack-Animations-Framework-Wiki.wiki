# DarkTide Integration

DarkTide can push temporary AAF runtime overrides per player via `AttackPipelineRuntimeOverrides`.

## Required Pieces

1. AAF installed and loaded.
2. DarkTide dependency wall allows attack speed + AAF integration.
3. DarkTide `attack-speed-tuning.json` references an AAF profile id.
4. AAF pipeline scope includes that runtime profile id.

## DarkTide Tuning File

`DARKTIDINGS/ATTACK_SPEED/attack-speed-tuning.json`

Important fields:

- `frameworkProfileId`
- `shiftMultiplier`
- `maxShift`

Example:

```json
{
  "frameworkProfileId": "darktide_blade_tempo_expanded",
  "shiftMultiplier": 1.35,
  "maxShift": 4.0
}
```

## Metadata Guard

AAF client sync guard validates held item enchant metadata before applying DarkTide runtime packet speedup.

Accepted metadata sources:

- `darkrpg.enchantments`
- `Enchantments`

This prevents unintended packet speed application to non-target held items.

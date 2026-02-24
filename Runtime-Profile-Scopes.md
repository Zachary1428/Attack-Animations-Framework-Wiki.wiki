# Runtime Profile Scopes

Runtime profile scopes are the main safety mechanism that prevents global speed bleed.

## Keys

Configured in `ATTACK_PIPELINE/CONFIG/pipeline-config.json`:
- `strictRuntimeProfileScopesEnabled`
- `runtimeProfileScopedAnimationIds`
- `runtimeProfileScopedRootAllowTokens`

## Behavior

- scope matching is case-insensitive
- exact profile key match is preferred
- fallback matching uses contains/token similarity
- if strict mode is enabled and no scope matches, override effects are blocked

## Example

```json
{
  "strictRuntimeProfileScopesEnabled": true,
  "runtimeProfileScopedAnimationIds": {
    "melee_tempo": ["Sword", "Axe", "Pickaxe", "Hatchet"]
  },
  "runtimeProfileScopedRootAllowTokens": {
    "melee_tempo": [
      "Weapon_Sword_Primary",
      "Weapon_Axe_Primary",
      "Weapon_Pickaxe_Primary",
      "Weapon_Hatchet_Primary"
    ]
  }
}
```

## Recommended setup

- keep scope lists narrow and explicit
- keep `clientPacketAnimationIds` and scope IDs aligned
- include every intended weapon family
- validate with trace logging, then disable trace

## Legacy compatibility

Legacy profile IDs (for example Darktide-specific IDs) can coexist with generic IDs in the same scope maps.
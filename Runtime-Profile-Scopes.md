# Runtime Profile Scopes

Runtime profile scopes are the primary control for restricting animation speed changes to specific requested targets.

## Why Use It

- Prevent global packet speed bleed
- Prevent cross-weapon leakage when swapping items
- Ensure only explicitly requested runtime profiles can drive speed changes

## Config Keys

Set in `ATTACK_PIPELINE/CONFIG/pipeline-config.json`:

- `strictRuntimeProfileScopesEnabled`
- `runtimeProfileScopedAnimationIds`
- `runtimeProfileScopedRootAllowTokens`

Example:

```json
{
  "strictRuntimeProfileScopesEnabled": true,
  "runtimeProfileScopedAnimationIds": {
    "darktide_blade_tempo_expanded": ["Sword", "Axe", "Pickaxe"]
  },
  "runtimeProfileScopedRootAllowTokens": {
    "darktide_blade_tempo_expanded": [
      "Weapon_Sword_Primary",
      "Weapon_Axe_Primary",
      "Weapon_Pickaxe_Primary"
    ]
  }
}
```

## Matching Behavior

- Runtime profile id matching is case-insensitive.
- Exact key match is preferred; token/contains fallback is supported.
- If strict mode is enabled and no scope key matches, runtime packet/pipeline speed changes are blocked.

## Best Practice

- Keep scope ids narrow for feature-specific profiles.
- Include all intended families (`Sword`, `Axe`, `Pickaxe`, etc.).
- Use trace logging during tuning, then disable it in production.

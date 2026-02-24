# Easy Integration Tutorial

This is the fastest path to integrate your mod with AAF.

## What you get

- Per-player attack tempo boosts
- Optional per-item gating
- Reliable validation using AAF logs

## 1) Push runtime tempo overrides

```java
import com.tenebrislux.attackanimations.pipeline.api.AttackPipelineBridge;
import com.tenebrislux.attackanimations.pipeline.api.AttackPipelineRuntimeOverrides;

import java.util.UUID;

public final class MyAafIntegration {
    public static void applyTempo(UUID playerId, double multiplier) {
        if (playerId == null) return;
        if (!AttackPipelineBridge.isReady()) return;

        AttackPipelineRuntimeOverrides.push(
                playerId,
                "my_tempo_profile", // optional
                null,               // optional stage id
                multiplier,         // e.g. 1.20 to 1.60
                1200L               // TTL in ms
        );
    }
}
```

Notes:

- Re-push while effect is active.
- If you stop pushing, AAF falls back to normal timing.

## 2) Optional item-level opt-in

```java
import com.hypixel.hytale.server.core.inventory.ItemStack;
import com.tenebrislux.attackanimations.pipeline.api.AttackPipelineItemTagApi;

public final class MyItemTagging {
    public static ItemStack enableAaf(ItemStack stack) {
        return AttackPipelineItemTagApi.enable(
                stack,
                "my_tempo_profile",
                true,  // animationSync
                true   // chainControl
        );
    }
}
```

Important:

- Tagging returns a new `ItemStack`; write it back to inventory/equipment.

## 3) Bring-up config (recommended)

In `ATTACK_ANIMATIONS_FRAMEWORK/ATTACK_PIPELINE/CONFIG/pipeline-config.json`:

- `runtimeOverrideRequiredForChainControl: true`
- `requireAafItemTagForRuntimeOverride: false`
- `strictRuntimeProfileScopesEnabled: false`
- `traceLoggingEnabled: true`

After validation, tighten rules if needed.

## 4) Reload and verify

Commands:

- `/AAF reload`
- `/AAF pipeline reload`
- `/AAF pipeline config`

Key log signals:

- Healthy: `mode=apply`
- Missing runtime input: `candidate=blocked_no_runtime_override`
- Scope/tag guard: `reason=runtime_profile_item_guard`

## 5) Resolve stage runtime data directly

```java
import com.tenebrislux.attackanimations.pipeline.api.AttackPipelineBridge;
import com.tenebrislux.attackanimations.pipeline.api.AttackStageRuntime;

AttackStageRuntime stage = AttackPipelineBridge.get().resolveStage(
        "my_tempo_profile",
        "Sword",
        "primary_1",
        1.35
);
```

Use this when you need exact duration/cooldown/root data.

## 6) Common failures

- No speedup: override not pushed or pipeline disabled.
- Only one weapon works: scope/profile mapping missing for other animation families.
- Speedup drops instantly: TTL too short and not refreshed.
- Logs look active but feel unchanged: multiplier/profile timings too close to vanilla.


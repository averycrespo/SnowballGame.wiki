# `SnowballGameAPI`

**Package:** `me.Cool_Wizard26.snowballGame.api`

---

## Overview

`SnowballGameAPI` is the core API class for managing the mechanics of the Snowball Game plugin.  
It provides static methods to handle ball launching, hitting, catching, bouncing, and interaction logic involving players, projectiles, blocks, and entities within the game.  
This API integrates with Bukkit events, custom tasks, and configuration to implement gameplay features such as ball physics, cooldowns, particle effects, and messaging.

---

## Static Fields

- `private static SnowballGame plugin` — Reference to the main plugin instance.

---

## Key Methods

### `launch`

```java
public static Projectile launch(
    ProjectileSource shooter,
    ItemStack hand,
    boolean isPitching,
    String ballType,
    String ballName,
    Vector velocity,
    Vector spinVector,
    double acceleration,
    double random,
    Particle tracker,
    Location rPoint,
    Vector vModifier
)

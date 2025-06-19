# `BallBounceEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.entity.EntityEvent`

---

## Description

`BallBounceEvent` is a custom Bukkit event that is triggered whenever a snowball (or any `Projectile`) bounces off a block in the Snowball Game.  
It provides contextual data about the block hit, the projectile’s state before bouncing, and whether it's the first bounce.

This event can be used by developers to hook into and respond to bounce behavior for snowballs or other projectiles.

---

## Constructor

```java
public BallBounceEvent(Projectile what, Block block, Projectile before, boolean first)

# `BallHitEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.entity.EntityEvent`

---

## Description

`BallHitEvent` is a custom Bukkit event triggered when a projectile (typically a snowball) hits an entity or object in the Snowball Game.  
It provides access to both the current projectile and its state *prior* to the hit, allowing developers to inspect or respond to what happened before impact.

---

## Constructor

```java
public BallHitEvent(Projectile what, Projectile beforeHit)

# `PlayerCatchBallEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.player.PlayerEvent`  
**Implements:** `org.bukkit.event.Cancellable`

---

## Description

`PlayerCatchBallEvent` is a custom Bukkit event that is triggered when a player catches a projectile (such as a snowball) in the Snowball Game.  
It provides information about the projectile caught, the resulting item, whether the catch was direct, and also allows the event to be cancelled.

---

## Constructor

```java
public PlayerCatchBallEvent(Player who, Projectile ball, ItemStack itemBall, boolean isDirect)

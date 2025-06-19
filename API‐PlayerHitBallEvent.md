# `PlayerHitBallEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.player.PlayerEvent`  
**Implements:** `org.bukkit.event.Cancellable`

---

## Description

`PlayerHitBallEvent` is a custom Bukkit event triggered when a player hits a projectile (typically a snowball) in the Snowball Game.  
This event gives access to projectile data, spin effects, trajectory, and tracking visuals such as particles.  
It can be used to modify or cancel the behavior of the hit before it continues its path.

---

## Constructor

```java
public PlayerHitBallEvent(
    Player who,
    Projectile beforeHit,
    Vector spinVector,
    Vector velocity,
    double acceleration,
    double random,
    Particle tracker
)


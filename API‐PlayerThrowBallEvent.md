# `PlayerThrowBallEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.player.PlayerEvent`  
**Implements:** `org.bukkit.event.Cancellable`

---

## Description

`PlayerThrowBallEvent` is a custom Bukkit event triggered when a player throws a ball in the Snowball Game.  
It provides detailed information about the ball item, type, name, velocity, spin, acceleration, randomness, particle tracking, release point, and velocity modifier.  
The event is cancellable to allow control over the throwing action.

---

## Constructor

```java
public PlayerThrowBallEvent(
    Player who,
    ItemStack itemBall,
    Vector velocity,
    Vector spinVector,
    double acceleration,
    double random,
    Particle tracker,
    Location rPoint,
    Vector vModifier
)

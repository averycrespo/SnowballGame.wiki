# `PlayerSwingBatEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`  
**Extends:** `org.bukkit.event.player.PlayerEvent`  
**Implements:** `org.bukkit.event.Cancellable`

---

## Description

`PlayerSwingBatEvent` is a custom Bukkit event fired when a player swings a bat in the Snowball Game.  
This event provides detailed information about the swing, including the bat item, the center of the swing, hit range, applied force, swing rate, bat movement, and a coefficient modifier.  
The event is cancellable, allowing listeners to prevent the swing action.

---

## Constructor

```java
public PlayerSwingBatEvent(
    Player who,
    ItemStack bat,
    Location center,
    Vector hitRange,
    float force,
    double rate,
    Vector batMove,
    double coefficient
)

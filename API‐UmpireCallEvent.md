# `UmpireCallEvent`

**Package:** `me.Cool_Wizard26.snowballGame.api`

---

## Overview

`UmpireCallEvent` is a custom Bukkit event triggered to represent a call or decision made by an umpire (an `ArmorStand`) related to a snowball projectile during gameplay.  
This event is cancellable, allowing listeners to prevent the call's effects if needed.

---

## Superclass and Interfaces

- Extends: `EntityEvent`  
- Implements: `Cancellable`

---

## Fields

| Field      | Type       | Description                                |
|------------|------------|--------------------------------------------|
| `handlers` | `HandlerList` | Static handler list for event registration |
| `cancelled`| `boolean`  | Whether the event is cancelled            |
| `ball`     | `Projectile` | The projectile (snowball) involved in the call |
| `msg`      | `String`   | Message or description of the umpire's call |

---

## Constructor

```java
public UmpireCallEvent(ArmorStand who, Projectile ball, String msg)

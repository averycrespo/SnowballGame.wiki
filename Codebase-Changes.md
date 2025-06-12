## Migration Notes
| Deprecated / Old Version                                                                 | Updated Version                                               | Notes         |
|------------------------------------------------------------------------------------------|----------------------------------------------------------------|---------------|
| `((ArmorStand)entity).getBoots()`                                                        | `armorStand.getEquipment().getBoots()`                        | Deprecated    |
| `coach.setItemInHand(Util.getBat())`                                                     | `coach.setItemInHand(Util.getBat())`                          | Deprecated    |
| `coach.getItemInHand()`                                                                  | `coach.getEquipment().getItemInMainHand()`                    | Deprecated    |
| `coach.setHelmet(newItem)`                                                               | `coach.getEquipment().setHelmet(newItem)`                     | Deprecated    |
| `coach.setChestplate(newItem)`                                                           | `coach.getEquipment().setChestplate(newItem)`                 | Deprecated    |
| `coach.setLeggings(newItem)`                                                             | `coach.getEquipment().setLeggings(newItem)`                   | Deprecated    |
| `coach.setBoots(newItem)`                                                                | `coach.getEquipment().setBoots(newItem)`                      | Deprecated    |
| `thrower.getItemInHand()`                                                                | `thrower.getEquipment().getItemInMainHand()`                  | Deprecated    |
| `ItemStack(Material.STEP, 1, (short)7)`                                                  | `ItemStack(Material.QUARTZ_SLAB)`                             | Deprecated    |
| `ItemStack(Material.SKULL_ITEM, 1, (short)4)`                                            | `ItemStack(Material.SKELETON_SKULL)`                          | Deprecated    |
| `ENTITY_ENDERDRAGON_FIREBALL_EXPLODE`                                                    | `Sound.ENTITY_DRAGON_FIREBALL_EXPLODE`                        | Renamed       |
| `Material.SNOW_BALL`                                                                     | `Material.SNOWBALL`                                           | Renamed       |
| `Material.IRON_FENCE`                                                                    | `Material.IRON_BARS`                                          | Renamed       |
| `Material.WEB`                                                                           | `Material.COBWEB`                                             | Renamed       |
| `Particle.SNOWBALL`                                                                      | `Particle.ITEM_SNOWBALL`                                      | Renamed       |
| `PotionEffectType.SLOW`                                                                  | `PotionEffectType.SLOWNESS`                                   | Renamed       |
| `DirectionalContainer fromdata = (DirectionalContainer)from.getState().getData()`        | Use `BlockFace` / `Location` (SnowballGameListener.java)      | Deprecated    |
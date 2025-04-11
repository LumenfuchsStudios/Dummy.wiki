![Top-down view of the Dummy standing on a grass floor, directly staring at the viewer.](https://github.com/user-attachments/assets/54834e49-c29d-42c9-a92a-57ab54ac0382)

> 
> "The essence of life and death."
> 

The Dummy is a hostile [[pseudo-mob]] who stalks players up to several chunks away. When approached, it releases a deadly blast of grim energy, harming the nearest player in a large radius around itself.

[...]

## Spawning

### Natural Spawning

> [!NOTE]
> This feature requires the *[[Natural Spawning|Settings#natural-spawning]]* setting to be enabled.

The Dummy does not spawn like a regular mob; Instead, a "spawning clock" is individually ticked for every player in the following conditions:

1. The light level is 7 or below;
2. There is at least one non-air block above the player's head;
3. No Dummy entity exists in a 512-block radius.

When all conditions are met, the player's score is increased by 1 per game tick[⁽¹⁾](#reference). Standing in a block with no cover at night only freezes the score; If any other condition fails, the player's score decreases at a rate of 1 per game tick.

Upon reaching a value of `4000` or higher, every tick has a 10% chance to trigger a spawning attempt:

- An "anchor" entity is spawned randomly in a 32x16x32 box around the player.
- The "anchor" verifies the following criteria:
  1. The block _below itself_ __must not__ be in the `#dummy_lib:transparent` block tag.
  2. The two blocks _above itself_ __must__ be in the `#dummy_lib:transparent` block tag.
  3. The light level _at its own position_ __must__ be of light level `7` or below.
  4. If [[Spawn under Skylight|Settings#spawn-under-skylight]] is disabled, there __must__ be at least one non-air block between the anchor and the sky.
  5. A Dummy entity __must not__ exist in a 512-block radius around itself.
- If any of the above conditions are not met, the attempt is failed; The anchor is removed and nothing happens.
- Otherwise, a Dummy is spawned at the anchor's position, which is then removed.

Reaching a score of `8000` or higher, or successfully spawning a Dummy, resets the player's score to 0.

### Dummy Totem

![Player-built structure of four Black Concrete blocks in a T shape, with a Glowstone block at its top.](https://github.com/user-attachments/assets/1e1c2bea-826f-459f-9091-cf616f81e77a)

A Dummy may also be summoned by building a Dummy Totem, created by placing four black-dyed materials in a T shape (shown above), followed by a Glowstone block atop the center upper block. The Glowstone must always be placed last. When activated, all blocks in a 3x3x3 box are broken.

> A "black-dyed material" refers to all blocks from the `#lumenfuchs:dummy_material` block tag:
> 
> - `minecraft:black_concrete`
> - `minecraft:black_concrete_powder`
> - `minecraft:black_glazed_terracotta`
> - `minecraft:black_stained_glass`
> - `minecraft:black_terracotta`
> - `minecraft:black_wool`
> - `minecraft:tinted_glass`
> 
> Any combination of the above materials may be utilized for building a Dummy Totem.

Summoning a Dummy by this method will always decrease the nearest player's [[Purity]] score by 1.

## Drops

### On death

| Item | Roll Chance | Quantity |
| ---- | ----------- | -------- |
| <img src="https://minecraft.wiki/images/Invicon_Black_Concrete.png" alt="Black Concrete" style="width: 16px; height: auto;" /> [Dummy material](#dummy-totem) | 28% | 1 |
| <img src="https://minecraft.wiki/images/Invicon_Endermite_Spawn_Egg.png" alt="Endermite Spawn Egg" style="width: 16px; height: auto;" /> Seeker Spawn Egg | 18% | 1 |
| <img src="https://minecraft.wiki/images/Invicon_Debug_Stick.gif" alt="Debug Stick" style="width: 16px; height: auto;" /> The Cleanser | 11% | 1 |
| <img src="https://minecraft.wiki/images/Invicon_Wither_Skeleton_Spawn_Egg.png" alt="Wither Skeleton Spawn Egg" style="width: 16px; height: auto;" /> Dummy Spawn Egg | 7% | 1 |

#### Rare drops

The Dummy may also drop one of the following when killed:

| Item | Roll Chance | Quantity |
| ---- | ----------- | -------- |
| <img src="https://minecraft.wiki/images/Invicon_Echo_Shard.png" alt="Echo Shard" style="width: 16px; height: auto;" /> Void Shard | 25% | 1 |

## Behavior

... [TODO]

## Reference

[⁽¹⁾](#natural-spawning): On [[Purity]] scores of `-16` and below, this rate is doubled to 2 points per tick; Other values are unaffected.
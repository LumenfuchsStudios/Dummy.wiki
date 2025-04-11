![Top-down view of the Dummy standing on a grass floor, directly staring at the viewer.](https://github.com/user-attachments/assets/54834e49-c29d-42c9-a92a-57ab54ac0382)

> "The essence of life and death."

The Dummy is a hostile [[pseudo-mob]] who stalks players up to several chunks away. When approached, it releases a deadly blast of powerful grim energy, harming the nearest player in a large radius around itself.

## Spawning

### Natural Spawning

> [!NOTE]
> This feature requires the *[[Natural Spawning|Settings#natural-spawning]]* setting to be enabled.

The Dummy's natural spawning is defined by a per-player score; When a player is in a block with light level `7` or below, their score increases by 1 point[⁽¹⁾](#reference) per tick spent in darkness; When outside this range, it decreases at the same rate until resetting at 0.

Upon reaching a score of `4000` or higher, every tick has a chance to spawn an "anchor" entity at a random position in a 32x16x32 box around the player. This "anchor" then begins a series of tests in order to validate a spawn attempt:

* The block _below_ itself __must not__ be in the `#dummy_lib:transparent` block tag.
* The two blocks _above_ itself __must__ be in the `#dummy_lib:transparent` block tag.
* The light level _at its own position_ __must__ be of light level `7` or below.
* A Dummy entity __must not__ exist in a 512-block radius around the "anchor" itself.

If any of these tests fail, the attempt is cancelled. Otherwise, a Dummy is spawned at the position of the "anchor" itself. In either scenarios, the "anchor" is removed after all operations are concluded.

### Dummy Totem

![Player-built structure of four Black Concrete blocks in a T shape, with a Glowstone block at its top.](https://github.com/user-attachments/assets/1e1c2bea-826f-459f-9091-cf616f81e77a)

A Dummy may also be summoned by placing four black-dyed materials in a T shape (shown above), followed by a Glowstone block atop the center upper block. The Glowstone must always be placed last, and causes the Dummy to spawn at the position of the Totem's lower block. When activated, all blocks in a 3x3x3 box centered on the middle block are broken.

A "black-dyed material" comprises all blocks from the `#lumenfuchs:dummy_material` block tag:

- `minecraft:black_concrete`
- `minecraft:black_concrete_powder`
- `minecraft:black_glazed_terracotta`
- `minecraft:black_stained_glass`
- `minecraft:black_terracotta`
- `minecraft:black_wool`
- `minecraft:tinted_glass`

Any combination of the above materials may be utilized for building a Dummy Totem.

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
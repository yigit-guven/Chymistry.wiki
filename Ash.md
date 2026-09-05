# Ash

**Item ID:** `chymistry:ash`

Ash is an item dropped when blocks in the world are destroyed by fire.

## Acquisition

1. **Incineration ([Incineration](Incineration))**:
   * When a block in the `#minecraft:logs` tag is completely destroyed by fire, it has a **70% chance** to drop 1x Ash.
2. **Alembic Distillation Byproduct ([Alembic](Alembic))**:
   * Distilling **Sweet Berries** into [Berry Essence](Berry-Essence) yields **1x Ash**.
   * Distilling **Charcoal** into [Creosote Oil](Creosote-Oil) yields **1x Ash**.

---

## Entity Properties
Ash item entities generated via in-world fire have custom despawn parameters:
* **Lifespan:** The dropped entity will despawn in exactly 30 seconds (600 ticks).
* **Proximity Limit:** The entity will only spawn if a player is within 64 blocks of the fire when the burnout occurs (configurable via `require_player_for_ash`).
* The dropped entity is invulnerable to fire/lava damage.

---

## Usage

* **[Production Composting](Production-Composting)**: Right-clicking a full **Level 7 Composter** with Ash transforms it into a [Niter Soil Composter](Niter-Soil-Composter).
* **[Soap](Soap)**: Saponified with [Animal Fat](Animal-Fat) in a heated **[Crucible](Crucible)**.
* **[Reinforced Glass](Reinforced-Glass)**: Vitrified with [Quicklime](Quicklime) and Sand in a heated **[Crucible](Crucible)**.

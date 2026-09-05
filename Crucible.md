# The Crucible

The **Crucible** is a high-temperature metallurgical and biochemical vessel used for alloy smelting, chemical synthesis, and atmospheric rituals.

<div align="center">
  <img src="images/blocks/irontongs_carry_brickcrucible.png" width="96" style="image-rendering: pixelated;">
</div>

## Crucible Variants

Crucibles come in three material tiers, each engineered to withstand distinct thermal limits:

| Variant | Max Heat | Min Cold | Blast Resistance | Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Brick Crucible** | 64 | -64 | Low | Entry-tier crucible for basic alloys, leather, and soap. |
| **Deepslate Crucible** | 256 | -256 | Medium | Mid-tier crucible for solvents and refined metals. |
| **Netherite Crucible** | 999 | -999 | Immune | Extreme-temperature vessel capable of handling extreme reactions. |

---

## Thermal Mechanics

Crucibles adjust their temperature dynamically depending on the heat or cold source placed directly beneath them:

### Heating Sources (Below Block)
* **Lava**: +0.1665 heat/tick (Rapid heating)
* **Campfire / Soul Campfire / Fire / Soul Fire**: +0.08 heat/tick (Steady heating)
* **Magma Block**: +0.04 heat/tick (Gentle heating)

### Cooling Sources (Below Block)
* **Blue Ice**: -0.1665 cold/tick (Rapid freezing)
* **Packed Ice**: -0.08 cold/tick (Steady cooling)
* **Ice / Snow Block**: -0.04 cold/tick (Gentle cooling)

### Normalization
* If no thermal source is present below, the crucible gradually returns towards **0 Heat** at 0.1 heat/tick.
* **Waterlogged Crucibles**: Being submerged in water forcefully normalizes temperature towards 0 at an accelerated rate (0.5 heat/tick).

---

## Manipulation & Inspection

### [Iron Tongs](Iron-Tongs)
Crucibles cannot be safely moved by hand when hot.
* **Picking Up**: Right-click a Crucible with **Iron Tongs** to lift it. The crucible's contents, temperature, and progress are stored inside the tongs.
* **Portable GUI**: Right-click while holding the Crucible in tongs to open its container interface on the go.
* **Placing Down**: Crouch (Shift) + Right-click a surface to place the crucible back down.

### [Thermometer](Thermometer)
* Right-click any crucible with a Thermometer to read its exact heat level.
* Holding a Thermometer displays a real-time thermal HUD overlay on your screen.

---

## Overheat Hazards

Recipes require heat to fall strictly within their designated `[minHeat, maxHeat]` operating window.

> [!WARNING]
> If a Crucible exceeds the maximum heat of an active volatile recipe, it begins to smoke. If overheated for more than 40 continuous ticks (2 seconds), it triggers an **Overheat Hazard**:
> * **Toxic Cloud**: Discharges a lingering cloud of Poison and Nausea, destroying uncompleted inputs.
> * **Explosion**: Catastrophically detonates, destroying surrounding blocks and evaporating ingredients.

---

## Recipes

| Product | Inputs | Temp Range | Time | Notes |
| :--- | :--- | :---: | :---: | :--- |
| **[Soap](Soap)** x2 | 2x [Animal Fat](Animal-Fat) + 2x [Ash](Ash) | 20 to 1500 | 10s (200t) | Saponification |
| **Leather** x1 | 1x Rotten Flesh + 1x [Sulfuric Acid](Sulfuric-Acid) | 20 to 1500 | 10s (200t) | Acid tanning |
| **[Brass Ingot](Brass-Ingot)** x2 | 1x [Purified Gold Dust](Purified-Gold-Dust) + 1x [Copper Dust](Copper-Dust) | 20 to 1500 | 10s (200t) | Alloy synthesis |
| **[Steel Ingot](Steel-Ingot)** x1 | 1x Iron Ingot + 1x Charcoal | 30 to 1500 | 10s (200t) | Carbon steel forging |
| **[Silver Sludge](Silver-Sludge)** x1 | 1x [Copper Dust](Copper-Dust) + 1x [Nitric Acid](Nitric-Acid) | 20 to 1500 | 10s (200t) | Acid leaching |
| **[Silver Ingot](Silver-Ingot)** x1 | 1x [Silver Sludge](Silver-Sludge) | 20 to 1500 | 10s (200t) | Sludge reduction |
| **[Purified Gold Dust](Purified-Gold-Dust)** x2 | 1x Raw Gold + 1x [Gold Solvent](Gold-Solvent) | 20 to 1500 | 10s (200t) | Noble metal dissolution |
| **[Gold Solvent](Gold-Solvent)** x1 | 3x [Hydrochloric Acid](Hydrochloric-Acid) + 1x [Nitric Acid](Nitric-Acid) + 1x [Reinforced Bottle](Reinforced-Glass-Bottle) | 20 to 1500 | 10s (200t) | Aqua-regia compound |
| **[Plastic Pellets](Plastic-Pellets)** x4 | 1x [Creosote Oil](Creosote-Oil) + 1x [Sulfuric Acid](Sulfuric-Acid) | 20 to 1500 | 10s (200t) | Polymerization |
| **[Reinforced Glass](Reinforced-Glass)** x1 | 1x [Quicklime](Quicklime) + 1x [Ash](Ash) + 1x Sand | 20 to 1500 | 10s (200t) | Thermal vitrification |
| **[Blast-Proof Cement](Blast-Proof-Cement)** x4 | 2x [Quicklime](Quicklime) + 2x Sand + 1x Water Bucket | 20 to 1500 | 10s (200t) | Slurry synthesis (returns bucket) |
| **[Elixir of Vitriol](Elixir-of-Vitriol)** x1 | 1x Herbs (`#chymistry:herbs`) + 1x [Alcohol Bottle](Alcohol-Bottle) + 1x [Sulfuric Acid](Sulfuric-Acid) + 1x [Tinted Bottle](Tinted-Glass-Bottle) | 20 to 50 | 10s (200t) | Overheats to Toxic Cloud! |
| **[Freezing Powder](Freezing-Powder)** x2 | 4x Snowballs + 1x [Niter Dust](Niter-Dust) | -64 to 0 | 10s (200t) | Cryogenic sub-zero reaction |
| **[Freezing Powder](Freezing-Powder)** x2 | 1x Snow Block + 1x [Niter Dust](Niter-Dust) | -64 to 0 | 10s (200t) | Cryogenic sub-zero reaction |

---

## Special Rituals

* **[Storm Ritual](Storm-Ritual)**: Placing **[Storm Powder](Storm-Powder)** and **[Creosote Oil](Creosote-Oil)** into a Crucible under specific hot/cold ambient conditions triggers a local thunderstorm.
* **[Repellent Base](Repellent-Base)**: Placing a Repellent Base inside a Crucible heated above 20 Heat slowly vaporizes the base (consuming durability), generating a monster-spawn suppression field across a 32-block radius.

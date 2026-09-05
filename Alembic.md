# The Alembic

The **Alembic** is an advanced two-block tall distillation and condensation apparatus utilized for fractional distillation, acid synthesis, and essence extraction.

<div align="center">
  <img src="https://raw.githubusercontent.com/yigit-guven/Chymistry/26.2-neoforge/src/main/resources/assets/chymistry/textures/item/alcohol_bottle.png" width="64" style="image-rendering: pixelated;">
</div>

## Structure & Mechanics

The Alembic occupies a 1x2x1 vertical volume (lower furnace base and upper glass alembic cucurbit).

1. **Fuel Source**: The lower furnace base consumes standard furnace fuel (Coal, Charcoal, [Creosote Oil](Creosote-Oil), etc.) to boil reactants.
2. **Reagents**: Up to 4 reactant items are inserted into the distillation retort via the interactive GUI.
3. **Condensation & Placed Bottles**:
   * Volatile distillates cannot be collected directly inside the inventory.
   * Instead, players must **place a bottle block directly adjacent** to the Alembic on the ground:
     * **Glass Bottle**: For organic and mild distillates (Creosote Oil, Berry Essence, Immunity Potion, Disinfectant).
     * **[Tinted Glass Bottle](Tinted-Glass-Bottle)**: For photo-sensitive or volatile brews (Vigor Potion, Liquid Explosive).
     * **[Reinforced Glass Bottle](Reinforced-Glass-Bottle)**: For highly corrosive mineral acids (Hydrochloric, Nitric, Sulfuric) and pure Alcohol.
4. **Dynamic Connection & Visuals**:
   * The Alembic automatically detects adjacent placed bottles, rotates its delivery spout, and establishes a fluid conduit connection.
   * When actively distilling, the retort boils with animated bubble particles and glowing illumination.
   * As distillation progresses, the placed bottle visually fills with colored fluid.
5. **Collection**: Once condensation finishes, right-click the filled bottle block to collect your bottled chemical or elixir!

---

## Distillation Recipes

| Product | Ingredients | Condenser Bottle Required | Burn Time | Byproduct / Remainder |
| :--- | :--- | :---: | :---: | :--- |
| **[Berry Essence](Berry-Essence)** | 1x Sweet Berries | Glass Bottle | 10s (200t) | 1x [Ash](Ash) |
| **[Creosote Oil](Creosote-Oil)** | 2x Charcoal | Glass Bottle | 10s (200t) | 1x [Ash](Ash) |
| **[Alcohol Bottle](Alcohol-Bottle)** | 1x [Berry Essence](Berry-Essence) | [Reinforced Bottle](Reinforced-Glass-Bottle) | 10s (200t) | None |
| **[Hydrochloric Acid](Hydrochloric-Acid)** | 1x [Sulfuric Acid](Sulfuric-Acid) + 1x [Sea Salt](Sea-Salt) | [Reinforced Bottle](Reinforced-Glass-Bottle) | 10s (200t) | None |
| **[Nitric Acid](Nitric-Acid)** | 1x [Sulfuric Acid](Sulfuric-Acid) + 1x [Niter Dust](Niter-Dust) | [Reinforced Bottle](Reinforced-Glass-Bottle) | 10s (200t) | None |
| **[Sulfuric Acid](Sulfuric-Acid)** | 1x [Green Crystal](Green-Crystal) | [Reinforced Bottle](Reinforced-Glass-Bottle) | 10s (200t) | 1x [Rust Powder](Rust-Powder) |
| **[Liquid Explosive](Explosive-Liquid)** | 1x [Sulfuric Acid](Sulfuric-Acid) + 1x [Nitric Acid](Nitric-Acid) + 1x [Animal Fat](Animal-Fat) | [Tinted Bottle](Tinted-Glass-Bottle) | 10s (200t) | None |
| **[Disinfectant](Disinfectant)** | 1x [Alcohol Bottle](Alcohol-Bottle) + 1x Rotten Flesh | Glass Bottle | 10s (200t) | None |
| **[Vigor Potion](Vigor-Potion)** | 1x [Alcohol Bottle](Alcohol-Bottle) + 1x [Berry Essence](Berry-Essence) | [Tinted Bottle](Tinted-Glass-Bottle) | 10s (200t) | None |
| **[Potion of Immunity](Potion-of-Immunity)** | 1x [Soap](Soap) | Glass Bottle | 10s (200t) | None |
| **[Defoliant Potion](Defoliant-Potion)** | 1x Water Potion + 1x [Sulfuric Acid](Sulfuric-Acid) + 1x Spider Eye | [Tinted Bottle](Tinted-Glass-Bottle) | 10s (200t) | None |
| **[Phosphorus](Phosphorus)** | 1x [Sulfuric Acid](Sulfuric-Acid) + 16x Bone Meal | None (Solid Output) | 10s (200t) | 1x Phosphorus |
| **[Repellent Base](Repellent-Base)** | 1x [Alcohol Bottle](Alcohol-Bottle) + 1x Ghast Tear + 1x Nether Wart | None (Solid Output) | 10s (200t) | 1x Repellent Base |

# Gases

Air is a mixture. ZAS³ tracks how much of each gas is in every room and every pipe.

**Gases are invisible.** Use an [atmos analyzer](Atmos-Analyzer) to see them.

## The gases

| Gas | Where it comes from | What it does |
|---|---|---|
| Oxygen, O₂ | Normal air (21 %). The [water electrolyzer](Water-Electrolyzer). Plants | You breathe it. Fire needs it |
| Nitrogen, N₂ | Normal air (79 %) | Nothing. It fills the room out |
| Carbon dioxide, CO₂ | Breathing. Burning | Toxic above 10 kPa. Plants turn it back into O₂ |
| Carbon monoxide, CO | Burning in thin oxygen | Very toxic. Burns |
| Hydrogen, H₂ | The [water electrolyzer](Water-Electrolyzer) | Burns |
| Methane, CH₄ | Creative canisters | Burns. In thin oxygen it burns to CO |
| Nitrous oxide, N₂O | Creative canisters | Toxic. Feeds fire. Breaks down into N₂ and O₂ above about 850 K |
| Water vapour | Burning hydrogen or methane | Nothing. It never condenses |

For their effects on you, see [Breathing and hazards](Breathing-and-Hazards#toxic-gases). For burning, see [Fire](Fire).

With [JEI or EMI](JEI-and-EMI) installed, each gas has a page with its molar mass, heat capacity and tags. With [Mekanism](Mekanism#gases-the-adapter-adds) installed there are six more gases, three of them toxic in tiny amounts. With [NuclearCraft](NuclearCraft#gases) there are eighteen more, nine of them toxic. With [Modern Industrialization](Modern-Industrialization#gases), seven more, one of them toxic.

## Pressure and partial pressure

**Pressure** is how much gas is in a space. Normal air is 101.3 kPa (1 atm).

Each gas's **partial pressure** is its share of that. Normal air has 21.3 kPa of O₂ and 80 kPa of N₂. What you breathe depends on partial pressure, not percentage: 21 % O₂ at half pressure is only 10.6 kPa, too little to breathe.

## Plants

Crops, saplings and leaves in a zone turn CO₂ into O₂ when they have light.

| | Normal | Hardcore |
|---|---|---|
| Crop or sapling, in full light | 0.125 mol O₂ an hour | 0.0625 |
| Leaf block, in full light | 0.0625 mol O₂ an hour | 0.03125 |

Less light makes less, down to none in the dark. Night and weather dim sky light. Eight well-lit crops keep up with one player's breathing under Normal; sixteen under Hardcore.

Plants need CO₂ to work with, and only work in a [zone](Zones-and-Pressure).

## Mixing

Gases in a room mix at once. In a pipe network they mix too. Use a [filter](Filter) to separate them and a [mixer](Mixer) to blend them.

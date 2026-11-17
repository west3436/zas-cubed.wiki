# Suits and internals

To survive bad air you need two things:

- **Something to breathe:** a [gas tank](Gas-Tanks), a mask or helmet that seals your breathing, and internals on.
- **Something to wear:** a suit that protects against the pressure and temperature around you.

A mask alone gets you through smoke or low oxygen. Vacuum, crushing pressure, fire-hot or freezing air need a suit too.

| Gear | Seals breathing | Pressure | Temperature | Notes |
|---|---|---|---|---|
| [Breath mask](Masks) | Yes | No | No | |
| [Gas mask](Masks) | Yes | No | No | Filters CO and N₂O |
| [Softsuit](Softsuit) | Helmet | Low, down to vacuum | 0 to 500 K | No slowdown |
| [Hardsuit](Hardsuit) | Helmet | All | All | Good armour; slows you 10 % a piece |
| [Magnetic boots](Magnetic-Boots) | | All (feet) | All (feet) | Stop airflow pushing you |
| Vanilla armour | | No | Heat up to 400 K | |

Other mods' gear counts too: [Mekanism](Mekanism#breathing-gear)'s scuba gear and MekaSuit, [Ad Astra](Ad-Astra#suits)'s three suits, and [PneumaticCraft](PneumaticCraft#pneumatic-armor)'s Pneumatic Armor, whose air feeds internals.

With [Curios or Accessories](Curios-and-Accessories) installed, a mask and a tank also work from those mods' slots.

## Internals

Press **I** to switch internals on or off. Change the key in Minecraft's controls.

Internals work when all three hold:

1. A head item that seals your breathing: a mask, a softsuit helmet or a hardsuit helmet.
2. A gas tank, with pressure at least its output pressure.
3. The tank's output isn't Closed (0 kPa).

If one is missing, pressing **I** leaves internals off and says why. Take the mask or helmet off, or the tank away, and internals switch themselves off within 2 seconds, with the same message. An empty tank leaves them on, failing, until you refill or switch them off.

| Message | Meaning |
|---|---|
| Internals on: breathing from slot 3 tank | Working. Names where the tank is: a hotbar slot, offhand, head, chest, legs, feet or suit, or "worn" for a [Curios or Accessories](Curios-and-Accessories) slot |
| Internals off: missing mask or helmet | No sealing head item. You breathe the room |
| Internals off: missing tank | No tank found |
| Internals off: empty tank | The tank found is empty or closed |
| Internals off | Switched off |

The [HUD](HUD-and-Sounds) shows an internals row: off, on or failing, and the tank's pressure. Internals stay on through death if you keep your mask and tank. Respawn without them and internals are off.

### Which tank

Internals look in this order and **use the first tank they find, even if it's empty:**

1. Armour: chestplate (its tank slot), helmet, leggings, boots.
2. Offhand.
3. Hotbar, slots 1 to 9.

With [Curios or Accessories](Curios-and-Accessories#tanks) installed, their slots come between the armour and the offhand.

The main inventory isn't searched. Keep spare tanks there, and take empty ones out of the slots above.

**Gear that needs no internals key.** Some gear from other mods supplies you whether internals are on or off, while your breathing is sealed and it can deliver: [Mekanism](Mekanism#scuba-gear)'s scuba tank while it's switched on, and the oxygen in an [Ad Astra](Ad-Astra#suit-oxygen) suit. With internals on, the first tank found is still the one used, if it delivers.

### Breathing from a tank

- You breathe the tank's gas at its output pressure, so set the output right: see [Gas tanks](Gas-Tanks#setting-the-output).
- Your breath goes out into the air around you, with some O₂ turned to CO₂.
- Under water, working internals stop you drowning and refill your air.

## The tank slot

Softsuit and hardsuit chestplates hold a tank.

- **Put a tank in:** in your inventory, right-click the tank onto the chestplate. A tank already there swaps out.
- **Take it out:** right-click the chestplate with an empty cursor.
- It works on a chestplate you're wearing.
- The chestplate's tooltip shows the tank: "Tank slot: …".

## How protection adds up

Each armour slot covers part of the body:

| Head | Chest | Legs | Feet |
|---|---|---|---|
| 30 % | 40 % | 20 % | 10 % |

A piece counts only if it protects against the current conditions. For example, softsuit pieces count in vacuum but not in high pressure.

Only the four armour slots cover the body. A helmet in a [Curios or Accessories](Curios-and-Accessories#masks) slot seals your breathing and covers nothing.

**Pressure:** gaps hurt far more than their size. Missing pieces let the outside pressure through steeply:

| Covered | Pieces | Pressure you feel in vacuum |
|---|---|---|
| 100 % | All four | 101 kPa: safe |
| 90 % | All but boots | 60 kPa: safe |
| 80 % | Helmet, chest, boots | 33 kPa: safe |
| 70 % | No helmet | 17 kPa: **hurts** (below 20 kPa) |
| 0 % | None | 0 kPa: hurts |

**Temperature:** damage falls in step with cover. 80 % cover takes 20 % of the damage.

Armour points don't help against atmospheric damage. Worn protection is what counts.

For what the hazards do, see [Breathing and hazards](Breathing-and-Hazards). Pack makers can give other mods' armour protection: see [Datapack: life support](Datapack-Life-Support#protection).

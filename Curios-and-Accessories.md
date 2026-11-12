# Curios and Accessories

*Not in 1.0.0. Arrives with the next release.*

With [Curios](https://modrinth.com/mod/curios) or [Accessories](https://modrinth.com/mod/accessories) installed, [gas tanks](Gas-Tanks) and [masks](Masks) work from the equipment slots those mods add: a tank on your back or belt, a mask on your head, and your armour and hands free.

Nothing is needed but the mods: the adapters are inside the ZAS³ jar and turn themselves on.

| | |
|---|---|
| Supported | Curios 9.2.0 and newer; Accessories 1.1.0-beta.3 and newer; for Minecraft 1.21.1 |
| An older one | Its slots aren't read, with one warning in the log. Both mods still run |
| Neither | Nothing of the adapters loads |
| Both | Each mod's slots are read |
| Accessories with its Curios compatibility layer | The slots are Accessories' own, and are read once |

## What goes where

| | Curios | Accessories |
|---|---|---|
| Empty tank, oxygen tank, air tank, emergency oxygen tank | Back, belt | Back, belt |
| Breath mask, gas mask | Head | Face |

Curios gives a player no slots by itself, so ZAS³ Atmospherics adds the head, back and belt slots to players. Accessories has its slots already.

## Tanks

[Internals](Suits-and-Internals#internals) look in these slots **after your armour and before your offhand**, and use the first tank they find:

1. Armour: chestplate (its tank slot), helmet, leggings, boots.
2. Accessories' slots, then Curios' slots, each in that mod's own order.
3. Offhand.
4. Hotbar, slots 1 to 9.

- The message names the place: "Internals on: breathing from worn tank".
- The [HUD](HUD-and-Sounds)'s internals row shows that tank's pressure.
- A tank in any slot of either mod is found, not only the back and belt.
- Cosmetic slots aren't read, nor is a Curios slot that another mod has switched off.

## Masks

A mask in Curios' head slot, or in Accessories' hat or face slot, counts as on your head:

- It **seals your breathing**, so internals work and the HUD shows.
- A gas mask there **filters** toxic gases.
- It protects against nothing else, as a mask on your head doesn't.

**With a helmet too,** each gives what it has: a softsuit or hardsuit helmet seals, and a gas mask under it in the extra slot filters.

**Only the seal and the filter count from an extra slot.** A helmet worn there seals your breathing but covers none of your body: for pressure and temperature, wear it as armour. See [how protection adds up](Suits-and-Internals#how-protection-adds-up).

## What others see

ZAS³ draws nothing of its own for a tank or mask in these slots. What shows, if anything, is up to Curios or Accessories.

## For pack makers

What fits a slot is each mod's own item tag: `#curios:back`, `#curios:belt`, `#curios:head`, `#accessories:back`, `#accessories:belt`, `#accessories:face`. ZAS³ Atmospherics adds its tanks and masks to them. Add another item to one and it fits that slot. A tank works there; an item that seals breathing works only in a head slot. See [Datapack: tags](Datapack-Tags#other-mods-slots).

Any slot counts for a tank. For the seal and the filter, only Curios' `head` slot and Accessories' `hat` and `face` slots count: a slot type a pack adds isn't a head slot.

With ZAS³ Atmospherics [switched off](Server-Configuration#zas_atmos-startuptoml), ZAS³ adds nothing to the tags and gives Curios no slots. A tank or mask from another mod still works from a slot.

## For mod developers

Another mod with equipment slots of its own registers them with `ExtraSlots`. See the [API guide](API-Guide#suits-and-life-support).

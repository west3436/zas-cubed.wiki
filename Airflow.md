# Airflow

When air rushes through an opening between two different pressures, it pushes things along with it: toward the low side.

## Who gets pushed

Airflow reaches 9 blocks from the opening, on both sides. The push is strongest at the opening and fades to nothing at 9 blocks.

| What | Moved once the difference reaches |
|---|---|
| Items, XP orbs, arrows and other thrown things | 20 kPa |
| Players and mobs | 65 kPa |
| Minecarts, boats, armour stands | 85 kPa |
| The ender dragon | Never |

At a full atmosphere's difference, the flow next to the opening moves at about 20 blocks a second. You're pulled up to its speed within a few ticks.

**You're not moved** while:

- Wearing [magnetic boots](Magnetic-Boots) switched on.
- Sneaking on the ground.
- Riding something, or on a lead.
- In creative or spectator.

If the opening is low, you're pulled into a crawl.

## Tumbling

Players and mobs the flow lifts off their feet tumble end over end, faster the faster they fly, until they land, reach water or lava, or grab a ladder. Your view never spins: you see your own tumble only in third person. Each player can turn it off with `[effects] tumble` in [client configuration](Client-Configuration).

## Impact

Thrown against a block, you take damage from the speed you lose: up to about 7 HP at a full atmosphere's difference, and at most 12. Armour helps against this.

## Breaking glass

Under the [Hardcore preset](Presets), a pressure difference **above 150 kPa** across a glass block or pane breaks it. It drops nothing.

- A room at normal pressure next to vacuum is only about 101 kPa different, so its windows hold.
- Two glass blocks back to back never break: neither has air on both sides.
- [Reinforced glass](Station-Walls-and-Glass) never breaks.

## Seeing and hearing it

Pale grey wisps stream through the opening, and air hisses. See [HUD and sounds](HUD-and-Sounds).

How fast a room empties is on [Zones and pressure](Zones-and-Pressure#venting).

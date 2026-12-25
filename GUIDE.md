# Guide

Not installed yet? Start [here](README.md#install).

- [Keys](#keys)
- [Highways](#highways)
- [Fast and extreme](#fast-and-extreme)
- [Long trips](#long-trips)
- [Things in the way](#things-in-the-way)
- [Open land](#open-land)
- [Food](#food)
- [Repair](#repair)
- [Autolog](#autolog)
- [Joining as 1.20.4](#joining-as-1204)
- [Other clients](#other-clients)
- [Commands](#commands)
- [Updates](#updates)
- [Your data](#your-data)

## Keys

| Key | What it does |
|---|---|
| V | go and stop |
| Right Alt or F7 | menu |

Holding **back** or **sneak** for a moment stops it too. Change the keys under Options > Controls > Key Binds > Kurohana.

## Highways

- At least 3 blocks wide with 3 free blocks above the floor. Diagonals about 5 blocks wide.
- About 32 blocks of road in front of you.
- Where two highways cross, look clearly along the one you want.

It turns you, walks to a good line and starts. You can look around freely while it goes.

It does not know where you want to stop, so watch your coordinates.

## Fast and extreme

You need:

- a riptide trident. Riptide 3 is best
- a water bucket
- a golden apple, a shield or a spyglass
- for extreme, best a totem in your off hand

![ready for extreme](pictures/hotbar.png)

On a highway the things can be in your bag, Kurohana puts them into the hotbar. Only the totem you put into your off hand yourself.

**Fast** speeds up when it sees enough road.

**Extreme** goes as fast as it can and does not wait for the whole road to load. It can hit things that load too late.

You see less far on both. That is on purpose, so the road ahead loads sooner. Your settings stay as they are.

## Long trips

On fast, on a good highway:

| What | How much |
|---|---|
| 1,000,000 blocks | about 2 hours and 45 minutes |
| one elytra with unbreaking 3 | about 40 minutes, about 250,000 blocks |
| golden carrots | about 25 for an hour |
| xp bottles | about one a minute |

Take golden carrots, xp bottles, an elytra with mending and unbreaking 3, and a spare one. Turn off auto reconnect and leave your autototem on.

When the elytra is almost broken, it stops, repairs it or takes a better one from your bag, and goes on.

About 1,500 blocks before spawn it stops. Press V again to go on.

## Things in the way

With **dodge** on, it tries to hop, steer or brake past blocks, low roofs, doors and holes. A small "ding ding" tells you.

If that does not work, it stops and walks around the thing. If there is no way around, it tells you.

Hard for it:

- long low roofs on diagonals
- 1-block holes on diagonals in normal
- things that are not loaded yet

## Open land

Works on fast and extreme in the overworld, in the End and on top of the Nether roof.

You need:

- **in the hotbar:** riptide trident, water bucket, golden apple (or shield, spyglass) and one full block, best obsidian
- **in the off hand:** a totem or nothing
- **on you:** an elytra with at least 4 minutes left

How it goes:

1. Stand under the open sky, look where you want to go, press V.
2. Turn your head and it turns with you.
3. Press V to stop. **Then you land yourself.**

In the overworld it stays at the height where you press V. It tries to climb over mountains and comes back down after. High up, about y 260 or more, is faster and safer.

Up there it does not eat or repair, and it stops when the elytra has about 2 minutes left.

If it stops by itself, it holds your wings level and tells you to land. If you do nothing for about 15 seconds and autolog is on, it logs you out.

The **highway** switch is not in the menu in the overworld, it does nothing in the air:

![the menu in the overworld](pictures/menu-overworld.png)

## Food

**eat** eats at 7 of 10 food or less, golden carrots first. When you get low on hearts it eats a golden apple before autolog comes.

The autoeat of your client can stay on.

It only eats while you travel on a highway.

## Repair

**mend** throws xp bottles at your feet. You need mending on the elytra and xp bottles in your hotbar or bag.

It repairs before the start when more than a quarter is gone, and on the way when the elytra is almost broken. A nearly broken one takes about 35 bottles.

`/kuro bottles 1` throws faster, `/kuro bottles 5` slower.

## Autolog

It logs you out when:

- you are at 5 hearts or less. The number is yours, golden hearts do not count
- a totem pops
- you are in lava without fire resistance
- you fall, or drop through the highway
- a wither is close and you are slow or stuck

It works while you travel, and after it stopped by itself until you are back at the keyboard. In normal fights it does nothing. It does not look out for players.

It cannot save you from everything.

## Joining as 1.20.4

Fast and extreme need this. [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) 4.4.15 does it, and the setup gets it for you. On 2b2t you do not have to set anything.

The button in the server list:

| It says | What to do |
|---|---|
| 2b2t: ready | nothing |
| 2b2t: not ready | click it |
| 2b2t: add it | click it, it puts 2b2t into your list |
| 2b2t: needs ViaFabricPlus | get version 4.4.15 |

## Other clients

Turn off:

- every elytra module
- auto walk
- rotation lock
- auto reconnect

Leave **autototem** on, Kurohana does not refill your totem. No other mod should use the V key.

You can sort your inventory while it goes, it just gets slower while the inventory is open.

## Commands

Only you see them.

| Command | What it does |
|---|---|
| `/kuro` | menu |
| `/kuro go`, `/kuro stop` | go and stop |
| `/kuro speed fast` | `normal`, `fast` or `extreme` |
| `/kuro highway` | only on highways, or on any flat floor |
| `/kuro dodge` | dodge on or off |
| `/kuro ding` | dodge sound on or off |
| `/kuro sounds` | all sounds on or off |
| `/kuro bottles 2` | how fast it throws xp bottles, 1 is fastest |
| `/kuro fps 60` | most fps while you travel. 0 leaves it to the game |
| `/kuro update` | updates on or off |

## Updates

When the game starts, it looks here for a new version and puts it into your `mods` folder. It runs the next time you start. It only takes files signed by the maker of Kurohana.

Two Kurohana files in `mods` after an update are normal, the old one goes away by itself.

## Your data

- The folder `kurohana-logs` next to `mods` has the last 12 trips. **Your coordinates are in there**, so do not post these files. They stay on your PC.
- At the start it asks kurohana.cc if a key is needed. Right now none is, and it sends nothing about you.
- Like every website, GitHub and kurohana.cc see your IP address.

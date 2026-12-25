# Guide

New here? Start with the [README](README.md). This page has everything else.

- [Start, stop and keys](#start-stop-and-keys)
- [Going fast or extreme](#going-fast-or-extreme)
- [A long trip](#a-long-trip)
- [Things in the way](#things-in-the-way)
- [Over open land](#over-open-land)
- [Food](#food)
- [Repair your elytra](#repair-your-elytra)
- [Autolog](#autolog)
- [Joining 2b2t as 1.20.4](#joining-2b2t-as-1204)
- [What to turn off in other clients](#what-to-turn-off-in-other-clients)
- [Sorting items on the way](#sorting-items-on-the-way)
- [Chat commands](#chat-commands)
- [Trip logs and your privacy](#trip-logs-and-your-privacy)

## Start, stop and keys

| Key | What it does |
|---|---|
| V | go and stop |
| right alt or F7 | open and close the menu |

You can change the keys under Options > Controls > Key Binds > Kurohana.

Holding **back** or **sneak** for a moment also stops it.

When you press V, it turns you along the highway, walks to a good line and starts. Your own view stays free, so you can look around.

A highway has to be at least 3 blocks wide, with 3 free blocks above the floor and about 32 blocks of road. A diagonal has to be about 5 blocks wide. Where highways cross, look clearly along the one you want.

With the switch **highway** off, it starts on any flat floor that is 3 blocks wide and free for 32 blocks in front of you.

If it stops by itself, it tells you why. The text waits until you touch the mouse or a key.

## Going fast or extreme

You need these things:

- a trident with riptide. Riptide 3 is best, less is slower
- a water bucket
- a golden apple, a shield or a spyglass
- 2b2t joined as 1.20.4, see [below](#joining-2b2t-as-1204)
- for extreme: best with a totem in your off hand. Without one it goes too, but it warns you



On a highway, these things can be in your bag. Kurohana puts them into the hotbar before it starts. The totem is different: you or your client must put it into the off hand.

**Fast** only speeds up when it sees enough road. If the server does not take the full speed, it goes on a bit slower and tries again about ten minutes later.

**Extreme** goes as fast as it can and does not wait for the whole road to load. When the chunks come too late, it taps the brake for a moment. It can only brake for what it can see, so you can crash. If your totem is gone on the way, it warns you and goes on.

On both speeds you see less far while you travel. That is on purpose. Kurohana asks the server for fewer chunks, so the road ahead comes sooner. Your own settings stay as they are.

![ready for extreme](pictures/hotbar.png)

## A long trip

What to expect on fast, on a good highway:

| What | How much |
|---|---|
| 1,000,000 blocks | about 2 hours and 45 minutes |
| an elytra with unbreaking 3 | about 40 minutes, or about 250,000 blocks |
| golden carrots | one 57-minute trip used 25, so a stack is plenty for an hour |
| xp bottles | about one for every minute of travel |

Before you go:

1. Take golden carrots, xp bottles and an elytra with mending and unbreaking 3. A spare elytra is a good idea.
2. Turn off auto reconnect in your client. If it stays on, it puts you right back into the danger after an autolog.
3. Keep **autolog 5** on. It does not look out for other players.
4. Leave the autototem of your client on. Kurohana does not refill your totem.

When the elytra has less than 20 points left, it stops, repairs it or takes a better one from your bag, and goes on.

It stops about 1,500 blocks before the middle of the world when you come from far away. The roads are often broken there, and people wait there. Press V again if you really want to go on.

It does not know where you want to stop. Watch your coordinates.

The line on the screen shows your speed in km/h. Below that is the average since the start in blocks per second (bps). 100 bps are 360 km/h.

## Things in the way

With **dodge** on, it tries to get past blocks, low roofs, doors, small holes in walls and holes in the floor without stopping. It hops, steers, or brakes just as much as it has to. A small "ding ding" tells you that it dodges.

It only tries. If it finds no way, this happens:

1. It brakes and walks to a free line next to the thing.
2. If there is no room for that, it walks through or past it and then goes on.
3. If there is no way at all, it stops and tells you.

With **dodge** off, it still steers around things that it sees early enough. For everything else it brakes and starts with step 1.

These can stop it:

- very long low roofs on diagonal highways
- 1-block holes on diagonals in normal mode
- things that are not loaded yet. In extreme you can crash into them

## Over open land

This works in the overworld, in the End and on top of the Nether roof. It is only for fast and extreme.

You need:

- **in the hotbar:** a riptide trident, a water bucket, a golden apple, shield or spyglass, and one full block, best obsidian. The block and the water do not get used up
- **in the off hand:** best a totem, or nothing. Anything else has to go out of that hand
- **on your body:** an elytra with at least 4 minutes left. It must already be on
- 2b2t joined as 1.20.4

Up here it does not take things out of your bag.

How it goes:

1. Stand under the open sky, look where you want to go and press V.
2. It goes. In the overworld it stays at your height, above the Nether roof to about y 200, and in the End close to the top of the world.
3. Turn your head and it turns with you.
4. Press V to stop. It slows down. **Then the elytra is yours and you have to land it yourself.**

If you stand on a long flat road in the overworld, it may take that for a highway and bounce along it at normal speed. Take a few steps to the side, or turn off **highway** with `/kuro highway`.

### Your own height

It stays as high as you are when you press V. So go up first if you want to be high. Over the ground, trees and mountains it keeps about 14 blocks of room: it tries to climb over them and then comes back down to your height.

Low down it often has to brake for hills. High up, about y 260 or more, it is safer and faster.

There is no switch for it. The menu does not show **highway** in the overworld, because it does nothing up there.

![the menu in the overworld](pictures/menu-overworld.png)

### What is different up there

- It does not eat, does not repair and does not change your elytra.
- It stops when the elytra has about 2 minutes left.
- If it stops by itself, it holds your wings level and tells you to land. If you do not touch anything for about 15 seconds and **autolog** is on, it logs you out.
- The hearts and the totem still count until you are on the ground.

## Food

**eat** eats for you while you bounce, when you are down to 7 of 10 food icons or fewer. It takes golden carrots first. It takes a golden apple when you are 2 hearts above your autolog number, so at 5 hearts it eats one below 7. It never waits longer than 6 hearts and never starts above 8. With no other food it eats apples against hunger too. If a single golden apple is what it needs for the trident, it keeps that one, unless you are badly hurt.

The autoeat of your client can stay on. While Kurohana eats by itself, it tells other mods that you are full. If your food gets very low or you have nothing in your hotbar, they see the real number again. Your hearts are never hidden, so an autoeat that also looks at health can still take a bite, and that can lag you back.

It does not eat while you stand around, walk by yourself or cross open land. There your client does it.

## Repair your elytra

With **mend** on, it stands still, looks down and throws xp bottles at its feet. For that you need:

- mending on the elytra
- xp bottles, in the hotbar or in the bag

It does this before the start when more than a quarter of the elytra is gone. It also does it on the way, when the elytra is almost broken or when it has to stop for something else.

A nearly broken elytra takes about 35 bottles. Other worn things with mending take some of the xp too, and then it needs more.

`/kuro bottles 1` throws faster, `/kuro bottles 5` throws slower. The normal number is 2, and it is back at 2 after you restart the game.

## Autolog

Autolog means that it leaves the server for you. The screen then says why. It cannot save you from everything.

**autolog** (at first on, at 5 hearts) logs you out when:

- you are at that many hearts or fewer. Golden hearts do not count
- a totem was used
- you are in lava without fire resistance
- you fall, or drop through the highway
- a wither is close and you are slow or stuck

Other players do not count. If you want a logout for them, use the one of your client.

When does it watch?

- while Kurohana moves you
- after it stopped by itself, until you are back at the mouse or keyboard
- hearts and totem: also while the Kurohana menu is open, and until you have landed after a trip over open land

In a normal fight or while you dig, it does nothing.

If you come back hurt, it does not throw you out again at once. It waits until you are healed or until you lose about half of what you have left.

## Joining 2b2t as 1.20.4

Fast and extreme need this. Normal does not.

You need the mod [ViaFabricPlus](https://modrinth.com/mod/viafabricplus). Kurohana was made with version 4.4.15. After that you do not have to set anything: Kurohana joins 2b2t as 1.20.4 by itself. For other servers, your own setting in ViaFabricPlus stays.

The button at the top of the server list shows how it stands:

| The button says | What to do |
|---|---|
| 2b2t: ready | All good. Do not click it, a click turns it off. |
| 2b2t: not ready | Click it once. |
| 2b2t: add it | Click it. It puts 2b2t into your list. |
| 2b2t: needs ViaFabricPlus | The mod is missing. A click opens its page. |
| 2b2t: needs ViaFabricPlus 4.4.15 | You have a version that Kurohana cannot work with. A click opens the page. |

![ready](pictures/server-list.png)

If you changed something while you were on the server, leave and join again.

## What to turn off in other clients

Turn these off before you press V:

| Feature | Why |
|---|---|
| elytra fly, ebounce, every other elytra module | Two mods cannot steer the same elytra. |
| auto walk | It fights with Kurohana over your keys. |
| rotation lock | Kurohana has to turn you. |
| auto reconnect | It puts you right back into the danger after an autolog. |

**Leave autototem on.** Kurohana does not put a totem into your hand.

Check that no other mod uses the V key, or both start at once.

## Sorting items on the way

You can open your inventory while you bounce and move things. It slows down as long as the inventory is open. This only works when you join as 1.20.4.

While Kurohana moves you, the keys for dropping an item and for swapping hands do nothing.

## Chat commands

Nobody else sees these.

| Command | What it does |
|---|---|
| `/kuro` | opens the menu |
| `/kuro key` | shows if your key is good. With your key behind it, it saves the key |
| `/kuro go`, `/kuro stop` | go and stop |
| `/kuro speed normal` | sets the speed: `normal`, `fast` or `extreme` |
| `/kuro update` | gets new versions by itself, or not |
| `/kuro highway` | only on highways, or on any flat floor |
| `/kuro dodge` | dodge on or off |
| `/kuro ding` | the sound when it dodges, on or off |
| `/kuro sounds` | all sounds on or off |
| `/kuro bottles 2` | ticks between two xp bottles, 1 is the fastest |
| `/kuro fps 60` | most fps while you travel, for a weaker PC. 120 is normal, 0 leaves it to the game |

`/kuro limit`, `/kuro room` and `/kuro view` are for testing extreme. Leave them alone: wrong numbers give you more lagbacks.

## Trip logs and your privacy

Every trip is written into the folder `kurohana-logs`, next to your `mods` folder. The mod keeps the last 12 files. They stay on your PC.

**Your coordinates are in there**, together with the server address and what you carry. The normal game log, `logs/latest.log`, has no coordinates from Kurohana, but it can have names of other players in it. Think about that before you send either of them to somebody.

### What the key check sends

At the start of the game Kurohana asks kurohana.cc if a key is needed. As long as it is free for everybody, it sends nothing about you, not even a key.

When a key is needed, it sends your key and a code for your PC, so that one key cannot be used by many people. The code is made from an ID of your system and cannot be turned back into it. The server only keeps scrambled forms of both. It never gets your Minecraft name, your coordinates or your trip logs from the mod. Like every website, it sees your internet address when you connect, but it does not save it.

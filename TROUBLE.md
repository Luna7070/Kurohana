# Trouble

Kurohana tells you in a short text what is wrong. Search this page for that text (Ctrl+F).

- When something is missing, the menu shows what the speed needs: a tick on what you have, a red cross on what is missing. Food is only shown if you have some, it also goes without. Point at another speed to see its things.
- If the text is gone, look into `logs/latest.log` in your game folder and search for "Kurohana".

**Jump to:** [The game or the menu does not open](#the-game-or-the-menu-does-not-open) · [It does not start](#it-does-not-start) · [It goes, but only at normal speed](#it-goes-but-only-at-normal-speed) · [It lags me back](#it-lags-me-back) · [It brakes or waits](#it-brakes-or-waits) · [It stops](#it-stops) · [Over open land](#over-open-land) · [Food, elytra and items](#food-elytra-and-items) · [I got logged out](#i-got-logged-out) · [Asking for help](#asking-for-help)

![a red message](pictures/message.png)

## The game or the menu does not open

| What you see | Why | What to do |
|---|---|---|
| Fabric says that a mod is missing or does not fit | Kurohana needs Minecraft 1.21.11, Fabric Loader 0.18.0 or newer, and Java 21 | Install what Fabric names there. |
| A window "kurohana setup" opens and the game closes | Fabric API or ViaFabricPlus is missing | Click **install**, then start the game again. ViaFabricPlus is only for fast and extreme, for that it asks one time. |
| The game starts, but there is no Kurohana | The file is in the wrong folder, was unpacked, or you started the game without Fabric | Put the `.jar` into the right `mods` folder, see [Install](README.md#install). |
| Right alt does nothing | Another mod or your keyboard uses that key | Press F7, type `/kuro`, or change the key in the options. |
| V does nothing, or two things start at once | Another mod uses V too | Change one of the two keys. `/kuro go` works too. |
| The menu closes by itself: "a player is near" | It closes when a player comes in sight or when you get hurt, so that you can react | Look around first. |
| There is no 2b2t button in the server list | The window is too small, or buttons of other mods take the space | Make the window bigger. |

## Updates

| Message | Why | What to do |
|---|---|---|
| ... starts next time | A new version is already here | Nothing. It runs after the next start of the game. |
| a new version did not load | Type `/kuro update`, it says the reason. Your version stays and it tries again at the next start | If it says **the mods folder is read-only** or that it **needs** another mod, fix that. Otherwise wait. |
| this version has no updates | It cannot update itself here, for example because a launcher looks after the mods | Get new versions by hand. |

**The game crashes after an update:** delete the newer Kurohana file from the `mods` folder. The old one is still there, and it does not load that version again.

**There are two Kurohana files in `mods`:** that is normal after an update. The old one goes away when the new one has run for a moment.

## The key

Kurohana asks its key server at the start of the game whether you may use it. It never stops a flight that is already going.

| Message | Why | What to do |
|---|---|---|
| no key. /kuro key | A key is needed and you have none in there | Get one, then type `/kuro key` and your key behind it. |
| wrong key, check it | The server does not know it | Look for typing mistakes. |
| key is used on another pc | It belongs to another PC | Reset it, then type it in again. |
| your key is turned off / your key has run out | It is no longer good | Get a new one. |
| key server doesn't answer | No net, a firewall, or the server has a problem | Wait 10 seconds and press V again. After a good answer it also works without the server for 1 to 3 days. |
| your pc clock is wrong | It is off by more than 2 hours | Set the clock and start the game again. |
| checking the key, wait | It is still asking | Wait a moment. |

## It does not start

| Message | Why | What to do |
|---|---|---|
| no highway here | It finds no highway under you, or you stand where two cross | Stand in the middle of the road and look clearly along it. The road needs 3 blocks in width and 3 free blocks above the floor. |
| no flat floor here | **highway** is off, and the floor is not free or flat enough | Look in another direction or go to a better place. |
| no elytra | You have none, or it is used up | Get one. A chestplate with the curse of binding also blocks it. |
| put your elytra on | It could not put the elytra on for you | Put it on yourself. |
| no totem in off hand | Only a warning on extreme. It goes anyway, but a crash can kill you | Put a totem into your off hand, or choose fast. |
| stand on a nether highway (in the menu) | A hint for the first trip | Do that, then press V. |
| set the go key in controls | No key is set for go | Set one in the options, or type `/kuro go`. |
| the menu broke, restart the game | An error in the menu | Restart the game. `/kuro speed` and `/kuro go` still work. |
| get off first | You sit on or in something | Get off. |
| get out of the lava | You are in lava | Get out. |
| not now | You are dead, a spectator, or in creative flight | Try again when that is over. |
| stand on the highway first | You are not standing still on the road, or something pushes you | Stand on the floor of the highway and press V again. |
| this highway is too narrow | A diagonal needs about 5 blocks | Use a wider one. |
| gap here, go a few steps on | There is a hole beside you, and it will not walk past it | Walk a few blocks on, then press V. |
| something in the way, go a few steps on | A block is right beside you | Walk a few blocks on, then press V. |
| could not get ready, close other windows | An open window or another mod kept it from moving your items | Close all windows, let go of all keys and try again. |
| could not change the elytra, close other windows | The same, while it changed the elytra | Close all windows, or change it yourself. |
| take the old trident-bounce mod out first (or: ink-steady) | That older mod does not work together with Kurohana | Remove it from the `mods` folder. |

## It goes, but only at normal speed

| Message | Why | What to do |
|---|---|---|
| normal speed, no riptide trident (or water bucket, golden apple) | This thing is missing | Get it. Instead of the golden apple a shield or a spyglass works too. A riptide trident with almost no durability left does not count. |
| no riptide trident / no water bucket / no golden apple | The same, in the menu | Get it. |
| normal speed, join as 1.20.4 | The server was not joined as 1.20.4 | On 2b2t: leave, click the button in the server list until it says "2b2t: ready", and join again. On another server: choose 1.20.4 in ViaFabricPlus for it. |
| normal speed, get ViaFabricPlus 4.4.15 | The mod is missing, or you have a version that it cannot work with | Install ViaFabricPlus 4.4.15. |
| fast only on a server | You are in singleplayer | Use normal there. |
| normal speed, fast needs the nether | You are on a road outside the Nether | That is normal. For more speed there, see [over open land](GUIDE.md#over-open-land). |
| too narrow, normal speed | The highway is too narrow for the long jumps | Nothing. It tries again now and then. |
| trident things gone, normal speed | The trident, the bucket or the apple is gone from your hotbar | Check your hotbar. Your client may have moved something. |
| lagback, normal speed for a while | The server refused several pushes in a row | Nothing. It tries again after about 40 seconds, later after longer breaks. |

The menu can also say **render distance: 8 or more**. Then set a higher render distance in the video settings.

## It lags me back

A lagback now and then is normal, most of all on extreme. In the 57-minute test on 2b2t there were 75 of them, and it went on after each one. If it happens all the time:

1. Turn off all elytra modules, auto walk and rotation lock in your other client.
2. Choose fast instead of extreme. Extreme often runs into chunks that the server has not sent yet, and then the server pulls you back.
3. If you have changed `/kuro limit`, `/kuro room` or `/kuro view`, set them back: `/kuro limit 9.75`, `/kuro room 14`, `/kuro view 0`.
4. If the server itself is slow, wait a while or choose normal.

| Message | Why | What to do |
|---|---|---|
| turn off your other elytra mod | A second mod opens your elytra, so Kurohana stopped | Turn off elytra fly, ebounce and similar modules. |

## It brakes or waits

These texts are not errors. It goes on by itself.

| Message | What it means |
|---|---|
| waiting for chunks | The road ahead is not loaded yet. |
| server lags | Nothing came from the server for a moment. If it stays like that, the server or your internet is down. |
| repairing your elytra | It throws xp bottles. |

## It stops

| Message | Why | What to do |
|---|---|---|
| ..., no room to go around it | It found no way past the thing | Get past it yourself or clear the way. Then press V. |
| ..., no way through on foot | It started to walk, and then the way was closed | The same. |
| ..., stuck on foot | It walked and got no further | The same. |
| hole ahead | You are right in front of a hole and too slow to jump it | Walk around the hole, then press V. |
| the highway gets too narrow | A diagonal got narrower than about 5 blocks | Walk to the wider part, then press V. |
| stuck | It tried several times and got no further | Look for a block, a mob or a player in the way. |
| invisible block, step around it | The server has a block there that your game does not show. It could not get free | Walk a few blocks to the side and on, then press V. |
| you got teleported, it is off | The server put you somewhere else, for example after a pearl | Look where you are, then start again. |
| you are in another world, it is off | You went through a portal | Look where you are, then start again. |
| spawn ahead, press again to go on | You are about 1,500 blocks from the middle of the world. The roads are often broken there, and people wait there | Press V again to go on, or take another way. |
| no food left | You are too hungry to sprint and have nothing to eat | Eat something, then press V. |
| elytra worn out | The elytra is almost broken, and there is no better one and nothing to repair it with | Change or repair it. |
| something broke, it is off | An error in Kurohana | Make sure that you are safe, then try again. If it happens again, see [asking for help](#asking-for-help). |

In place of the dots it says what is in the way: **wall ahead**, **gap in the highway**, **low roof ahead**, **lava ahead**, **water ahead**, **vines or cobweb ahead**, or **fire or something like it ahead**.

It also stops **without any text** when you press V, back or sneak, when you get into a boat or minecart, or when you die.

Very long low roofs on diagonal highways, and 1-block holes on diagonals in normal mode, are known limits. Go past them by hand.

## Over open land

| Message | Why | What to do |
|---|---|---|
| normal needs a highway | Normal cannot do this | Choose fast or extreme. |
| no riptide trident in the hotbar / no water bucket in the hotbar / no golden apple in the hotbar | Here it does not take things out of the bag | Put it into the hotbar. |
| put your elytra on | You are not wearing it | Put it on. |
| no block in the hotbar | It needs one full block. The block does not get used up | Put one in. Sand, gravel and chests do not work. |
| no totem in off hand | Only a warning. It goes anyway | Put a totem into your off hand. |
| empty your off hand | Something is in that hand that would get used | Put a totem there, or nothing. |
| join as 1.20.4 / get ViaFabricPlus 4.4.15 | Without that it does not start here at all | See [joining 2b2t as 1.20.4](GUIDE.md#joining-2b2t-as-1204). |
| go under the open sky first | There is something above you | Go outside. |
| elytra too worn | Less than about 4 minutes are left | Put on a good elytra. |
| get out of the water first | You stand in water | Go on dry land. |
| could not open your elytra | The elytra did not open after the jump | Go to a place with more room above you and try again. |
| lagback, trying again | The server refused some pushes | Nothing. It tries again. |
| server blocks the push, land now | The server refused too many pushes | Land. Try again later. |
| trident things gone, land now | One of them is gone from the hotbar | Land and check your hotbar. |
| elytra almost broken, land now | About 2 minutes are left | Land now. |
| you touched water, it is off | You came into water or lava | Get out and start again. |
| land now, ... | It had to stop and holds your wings level. The rest of the text says why | Move the mouse, then land. If nobody does and **autolog** is on, it logs you out after about 15 seconds. |
| land it yourself | You stopped it | Land. |

**It bounces on the ground instead of going up:** you stand on a long flat road, and it takes that for a highway. Go a few steps to the side, or type `/kuro highway`.

## Food, elytra and items

| Message | Why | What to do |
|---|---|---|
| no food | You have nothing that it eats | Take golden carrots. It goes anyway, until you are too hungry. |
| can't eat | Three bites in a row did not work | It tries again after 30 seconds. Check that no other mod uses your hand. |
| too hungry, eat something | **eat** is off, and you are too hungry | Eat, or turn **eat** on. |
| no xp bottles (in the menu, when you point at mend) | **mend** is on, but you have none | Take some, or turn **mend** off. It goes anyway. |
| it has no mending (in the menu, when you point at mend) | **mend** only works with mending | Use another elytra, or turn **mend** off. |
| elytra almost broken (in the menu) | Fewer than 20 points are left, there is no better one and nothing to repair it with | Repair or change it. |
| stop first to sort items | The server takes no clicks while you sprint | Stop first, or [join as 1.20.4](GUIDE.md#joining-2b2t-as-1204). |
| once more | You clicked a moment too early | Click again. |

**It does not repair:** it only starts when more than a quarter of the elytra is gone. It also gives up after 24 bottles without any effect. Then other things with mending may have taken all the xp.

## I got logged out

If the text starts with **autolog**, Kurohana did it to keep you alive. Look at the reason before you join again.

| Message | Why | Switch |
|---|---|---|
| autolog at 5 hearts (or another number) | You had this many hearts left | autolog |
| autolog, a totem was used | Your totem saved you | autolog |
| autolog, you were in lava | You were in lava for about half a second without fire resistance | autolog |
| autolog, you were falling | You fell more than 10 blocks without open wings | autolog |
| autolog, you fell through the highway | You dropped more than 5 blocks below the road | autolog |
| autolog, a wither was close | A wither came within 48 blocks while you were slow or stuck | autolog |
| autolog, ... with a text about landing or the elytra | It stopped over open land, and nobody took over | autolog |

- **It logs me out too early:** turn the mouse wheel on **autolog** in the menu for a lower number, or click it to turn it off. If it is off, nothing logs you out when you are dying.
- **I am back on the server at once:** turn off auto reconnect in your client.
- **I died and there was no autolog:** some things kill faster than any autolog. It also only watches while you travel and shortly after.

This one means that the autolog has a problem. **Stop, get to a safe place and restart the game:**

- autolog broke, restart the game

If the text does **not** start with "autolog", it came from the server or from your connection, not from Kurohana.

## Asking for help

Say which version you have, which speed you used and what the message said.

The newest file in `kurohana-logs` and the file `logs/latest.log` help to find the reason. **Your coordinates are in the file from `kurohana-logs`**, and both can have names of other players in them. Only send them to somebody you trust, and never post them in public.

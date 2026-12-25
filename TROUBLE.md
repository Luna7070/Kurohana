# Trouble

Search this page for the text on your screen (Ctrl+F).

![a red message](pictures/message.png)

## The game or the menu

| What you see | What to do |
|---|---|
| Fabric says something is missing | You need Minecraft 1.21.11, Fabric Loader 0.18.0 or newer and Java 21. |
| "kurohana setup" opens | Click **install**, then start the game again. |
| you can't find the `mods` folder | In the game: Options > Resource Packs > Open Pack Folder, then one folder up. No `mods` there? Make one. |
| no Kurohana in the game | The `.jar` has to be in the right `mods` folder, not unpacked. See [Install](README.md#install). Start the game with Fabric. |
| Right Alt does nothing | Press F7 or type `/kuro`. |
| V does nothing, or two things start | Another mod uses V. Change one of the keys. |
| no 2b2t button in the server list | Make the window bigger. |
| a player is near | The menu closes when a player comes. Look around first. |
| the menu broke, restart the game | Restart. `/kuro go` still works. |
| your pc clock is wrong | Set the clock, start the game again. |
| a new version did not load | Type `/kuro update` to see why. It tries again at the next start. |
| this version has no updates | Get new versions by hand. |

**The game crashes after an update?** Delete the newer Kurohana file from `mods`. The old one is still there.

## It does not start

| Message | What to do |
|---|---|
| no highway here | Stand in the middle of the road and look clearly along it. |
| no flat floor here | Look in another direction or find a flatter place. |
| no elytra | Get one. A chestplate with curse of binding blocks it too. |
| put your elytra on | Put it on yourself. |
| no totem in off hand | Only a warning, it goes anyway. |
| stand on a nether highway | Do that, then press V. |
| stand on the highway first | Stand still on the road, press V again. |
| set the go key in controls | Set one in the options, or type `/kuro go`. |
| get off first | Get off what you sit on. |
| get out of the lava | Get out. |
| not now | You are dead, a spectator or in creative flight. |
| this highway is too narrow | Diagonals need about 5 blocks. |
| gap here, go a few steps on | There is a hole beside you. Walk on a bit, press V. |
| something in the way, go a few steps on | Walk on a bit, press V. |
| could not get ready, close other windows | Close all windows, let go of all keys, try again. |
| could not change the elytra, close other windows | The same, or change it yourself. |
| take the old trident-bounce mod out first (or: ink-steady) | Remove that mod from `mods`. |

## Only normal speed

| Message | What to do |
|---|---|
| no riptide trident, no water bucket, no golden apple | Get it. Instead of the apple a shield or spyglass works. |
| normal speed, join as 1.20.4 | Leave, click the button in the server list until it says **2b2t: ready**, join again. |
| normal speed, get ViaFabricPlus 4.4.15 | Install [that version](https://modrinth.com/mod/viafabricplus). |
| fast only on a server | Singleplayer only has normal. |
| normal speed, fast needs the nether | On roads outside the Nether only normal works. For more, see [open land](GUIDE.md#open-land). |
| too narrow, normal speed | Nothing. It tries again now and then. |
| trident things gone, normal speed | Check your hotbar. |
| lagback, normal speed for a while | Nothing. It tries again by itself. |
| render distance: 8 or more | Set a higher render distance. |

## Lagbacks

A few are normal, most of all on extreme. All the time?

1. Turn off elytra modules, auto walk and rotation lock in your client.
2. Use fast instead of extreme.
3. Changed `/kuro limit`, `room` or `view`? Set them back: `/kuro limit 9.75`, `/kuro room 14`, `/kuro view 0`.

**turn off your other elytra mod:** a second mod opens your elytra.

## It waits

It goes on by itself.

| Message | Why |
|---|---|
| waiting for chunks | The road is not loaded yet. |
| server lags | Nothing comes from the server right now. |
| repairing your elytra | It throws xp bottles. |

## It stops

| Message | What to do |
|---|---|
| ..., no room to go around it<br>..., no way through on foot<br>..., stuck on foot | Get past the thing yourself, press V. |
| hole ahead | Walk around the hole, press V. |
| the highway gets too narrow | Walk to the wider part, press V. |
| stuck | Look for a block, a mob or a player in the way. |
| invisible block, step around it | Walk a few blocks to the side and on, press V. |
| you got teleported, it is off<br>you are in another world, it is off | Look where you are, start again. |
| spawn ahead, press again to go on | Spawn is about 1,500 blocks away. V goes on. |
| no food left | Eat, then press V. |
| elytra worn out | Change or repair it. |
| something broke, it is off | Get safe, try again. Tell us if it happens again. |

## Open land

| Message | What to do |
|---|---|
| normal needs a highway | Pick fast or extreme. |
| no riptide trident, water bucket or golden apple in the hotbar | Put it into the hotbar. |
| no block in the hotbar | Put in one full block. No sand, gravel or chests. |
| empty your off hand | Totem or nothing in there. |
| go under the open sky first | Go outside. |
| elytra too worn | Put on one with more than 4 minutes left. |
| get out of the water first | Go on dry land. |
| could not open your elytra | Find more room above you, try again. |
| lagback, trying again | Nothing. |
| server blocks the push, land now | Land, try again later. |
| trident things gone, land now | Land, check your hotbar. |
| elytra almost broken, land now | Land now. |
| you touched water, it is off | Get out, start again. |
| land now, ... | Move the mouse, then land. |
| land it yourself | You stopped it. Land. |

**It bounces on the ground instead of going up?** You stand on a long flat road. Go a few steps to the side or type `/kuro highway`.

## Food and elytra

| Message | What to do |
|---|---|
| no food | Take golden carrots. |
| can't eat | It tries again after 30 seconds. Another mod may use your hand. |
| too hungry, eat something | Eat, or turn **eat** on. |
| no xp bottles | Take some, or turn **mend** off. |
| it has no mending | Use an elytra with mending. |
| elytra almost broken | Repair or change it. |
| stop first to sort items | Stop first, or join as 1.20.4. |
| once more | You clicked too early, click again. |

## Autolog

| Message | Why |
|---|---|
| autolog at 5 hearts | You had that many left. |
| autolog, a totem was used | Your totem popped. |
| autolog, you were in lava | No fire resistance. |
| autolog, you were falling<br>autolog, you fell through the highway | You fell. |
| autolog, a wither was close | It came close while you were slow or stuck. |
| autolog, ... with a text about landing | It stopped in the air and nobody took over. |
| autolog broke, restart the game | **Get safe first**, then restart. Autolog does not work until then. |

- **Too early?** Turn the mouse wheel on **autolog** in the menu.
- **Back on the server at once?** Turn off auto reconnect.
- **No "autolog" in the text?** Then it came from the server or your connection.

## Still broken?

Tell us your version, your speed and the message. Do not post files from `kurohana-logs`, your coordinates are in them.

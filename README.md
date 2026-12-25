# Kurohana

Kurohana takes you along the Nether highways of 2b2t. Stand on a highway, press one key, and it bounces along with your elytra until you press the key again.
It is a client mod for Minecraft 1.21.11 with Fabric.

**This is a beta, a test version.** Things can break. It is free and needs no key right now. That can change later, and we will say so before it does.

![on a highway](pictures/highway.png)

**Only use it where it is allowed.** Other servers may ban you for mods like this one.

## Install

**The easy way:** get `kurohana-...mrpack` from the [newest release](https://github.com/Luna7070/Kurohana/releases/latest). In Prism Launcher choose **Add Instance**, then **Import**, and pick that file. The Modrinth App can import it too. It makes a new instance and downloads Fabric API, ViaFabricPlus and, if you want them, four mods for more fps (Sodium, FerriteCore, ImmediatelyFast, Entity Culling). They all come from Modrinth. Put your client in there too if you use one, then go on with step 5.

**By hand,** into the instance you already have:

1. Install [Fabric](https://fabricmc.net/use/) for Minecraft 1.21.11.
2. Get Kurohana here: https://github.com/Luna7070/Kurohana/releases/latest
3. Put the `.jar` file into your `mods` folder. Do not unpack it.
4. Start the game. If something is missing, the Kurohana setup opens. Click **install**: it gets [Fabric API](https://modrinth.com/mod/fabric-api) and [ViaFabricPlus](https://modrinth.com/mod/viafabricplus) 4.4.15 from Modrinth. Then start the game again.
5. Open the server list. The button at the top should say **2b2t: ready**. If it says **add it** or **not ready**, click it.

![the server list](pictures/server-list.png)

You can also double click the file in the mods folder to open the setup. That needs Java on your PC, starting the game does not.

## Your first trip

1. Put on an elytra and take some food, best golden carrots.
2. In your other client, turn off everything that moves you with an elytra.
3. Press **right alt** (or **F7**) and click **normal**. Close the menu with the same key.
4. Stand on a Nether highway, look along it and press **V**.
5. Press **V** again to stop.

If it does not go, a red text tells you why. [TROUBLE.md](TROUBLE.md) explains every one of them.

## The three speeds

| Speed | How fast | What you need | How risky |
|---|---|---|---|
| normal | 170 km/h | an elytra | Lowest. It brakes for what it sees. |
| fast | about 360 km/h on average | a riptide 3 trident, a water bucket, a golden apple, shield or spyglass, and 1.20.4 through ViaFabricPlus | Medium. It only speeds up when enough road is loaded. |
| extreme | about 400 km/h on average | the same as fast, best with a totem in your off hand | High. You can crash into things that were not loaded yet. |

- The numbers for fast and extreme are from the real 2b2t. The best long test was 57 minutes at 113 blocks per second. Your speed depends on the server and on your connection.
- Fast and extreme only work like this in the Nether. After the install, **fast** is selected. If something for it is missing, it tells you and goes at normal speed.
- Extreme also starts without a totem, but then a crash can kill you. It warns you.

## The switches in the menu

![the menu](pictures/menu.png)

Something missing? Then the menu shows it:

![something is missing](pictures/missing.png)

| Switch | At first | What it does |
|---|---|---|
| eat | on | Autoeat while you bounce. The one of your client can stay on. |
| autolog 5 | on | Logs you out at 5 hearts or on a totem pop. Turn the mouse wheel on it to change the number. |
| mend | on | Automend. Throws xp bottles to repair your elytra. The elytra needs mending. |
| highway | on | Only starts on a highway. Off: starts on any flat floor with enough free space. |
| dodge | on | Tries to get past blocks, low roofs and holes without stopping. It does not always work. |
| updates | on | Gets new versions by itself. They start the next time you start the game. |

In the overworld there is no **highway** switch. It stays as high as you are when you start. See [over open land](GUIDE.md#over-open-land).

## Good to know

- It was tested mostly on a private test server, and less on the real 2b2t.
- Very long low roofs on diagonal highways can stop it. So can 1-block holes on diagonals in normal mode.
- It does not know where you want to go. Watch your coordinates and stop it yourself.
- It always makes the game bright, as if you had night vision. There is no switch for that.

## Updates

When the game starts, Kurohana looks on GitHub for a newer version. If there is one, it puts it into your `mods` folder, and it starts the next time. It only takes files that are signed by the maker of Kurohana. It sends nothing about you, but GitHub sees your IP address, as with every download.

You do not want that? Click **updates** in the menu, or type `/kuro update`.

## More

- [GUIDE.md](GUIDE.md): long trips, open land, repair, autolog, joining as 1.20.4, other clients, commands
- [TROUBLE.md](TROUBLE.md): what each message means and what to do
- [CHANGELOG.md](CHANGELOG.md): what is new

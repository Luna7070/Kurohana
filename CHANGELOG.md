# Changelog

## 1.0.8

The first public test version, a beta.

**New**

- Extreme starts faster. Fast does too.
- It gets through more low roofs, doors and small holes. It brakes only as much as it has to.
- It tries to hop over holes in the floor.
- A small "ding ding" tells you that it dodges. `/kuro ding` turns it off.
- In the overworld it stays at the height where you press V. It only goes higher when something is in the way.
- It repairs the elytra faster with xp bottles. `/kuro bottles` changes how fast it throws.

- The menu has a new look. When something is missing, it shows the items that a speed needs, with a tick on what you have and a red cross on what is missing.
- It gets new versions by itself. Click "updates" in the menu to turn that off.

- Extreme and open land also start without a totem. You only get a warning.
- A small setup gets the other mods it needs. It opens when you start the game and something is missing.
- The autoeat of your client can stay on. Kurohana eats a golden apple before autolog kicks in.
- It asks kurohana.cc at the start of the game if a key is needed. At the moment none is.

**Fixed**

- With nothing to eat but enchanted golden apples, it eats them as early as other food. Before, it waited until you were nearly starving.
- V always stops it now, also while it goes around something.
- When an invisible block holds you, it tries to free itself. If that does not work, it tells you.
- It no longer logs you out with "you fell through the highway" when the chunks only came late.

**Known limits**

- Dodging does not always work. Then it goes around the thing, or it stops.
- Very long low roofs on diagonal highways can stop it.
- 1-block holes on diagonals in normal mode can stop it.
- In extreme you can crash into things that were not loaded yet.
- It was tested mostly on a private test server.

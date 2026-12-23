# Trade & Battle: Card Hero – English Translation

This patch translates the Japanese Game Boy Color game *Trade & Battle: Card
Hero* (トレード&バトル カードヒーロー) into English.

## Download

Download the IPS patch from the [Releases](../../releases/latest) page.

## What you need

- The IPS patch from this page.
- Your own copy of the original Japanese ROM. We do not supply the ROM. Do not
  ask us for it.
- An IPS patcher, for example [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
  (in a web browser) or Floating IPS (Windows).

The patch operates only with this ROM:

| Property | Value |
| --- | --- |
| Size | 2,097,152 bytes (2 MB) |
| CRC32 | `B18CBA2A` |
| SHA-1 | `9787a4583899720ff80a9e478ca096ba5df38fb3` |

## Apply the patch

1. Make a copy of your ROM. Keep the original file.
2. Open the IPS patcher.
3. Select the copy of the ROM.
4. Select the IPS patch.
5. Apply the patch.
6. Make sure that the patched ROM has these values:

   | Property | Value |
   | --- | --- |
   | CRC32 | `6C41CAF2` |
   | SHA-1 | `fb8e819904d044c116027b886c9f0ff0dd630442` |

If the values are different, your ROM is not the correct version. Use a ROM
that has the values in the first table.

## Play the game

You must start the game in Game Boy Color mode (CGB mode). Do not use the
black and white Game Boy mode (DMG mode). The English text in DMG mode is not
finished. The game can start in DMG mode, but some screens will not be
correct.

1. Use a Game Boy Color, a Game Boy Advance or an emulator.
2. If your emulator or device lets you select the Game Boy model, select
   Game Boy Color (CGB). Do not select Game Boy (DMG).
3. If your device has a Game Boy core and a Game Boy Color core (for example
   the Analogue Pocket), use the Game Boy Color core.
4. Start a new game. We did not test save files from the Japanese game.

## Status

Version 1.0 is complete. All single-player text is in English: the story,
the menus, the cards, the battles and the text in the graphics. The link
cable screens are also in English. We found no more errors after v0.9.3.

If you find an error or a Japanese text, open an
[issue](../../issues). Add a screenshot and tell us where it occurs.

## Link cable play

From v0.9.2, two Game Boy Color consoles with a link cable can battle and
trade cards. On the two consoles, select Link in the title menu, then Link
Up. Both consoles must use the same version of the patch.

At the start of the game, Link is grey and a notice shows. As in the
Japanese game, Link becomes available (black) later in the story.

## Known limits

- We tested link cable play with two linked games in an emulator (mGBA). We
  did not test it on real hardware. If you play it on real hardware, tell us
  the result.
- Some small texts can stay in Japanese. Tell us if you find one.

## Our tools

We made our own tools for this translation. They extract the text from the
ROM, add a font with variable letter widths, and put the English text into
the game. We do not publish these tools.

If you want to use our tools for a translation of your own, contact us. Open
an [issue](../../issues) on this repository.

## Credits

Thanks to my friend Rumaruma for the revision of the translation.

## Legal

This is a fan translation. Nintendo and Intelligent Systems do not support
this project, and we have no connection with them. *Trade & Battle: Card Hero*
is © Nintendo / Intelligent Systems.

The patch does not contain the game. You must have your own copy of the game.

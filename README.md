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
   | CRC32 | `8A967F79` |
   | SHA-1 | `7e169676ce9d124453849e1a67ab1588248532ec` |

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

All single-player text is in English: the story, the menus, the cards, the
battles and the text in the graphics. We continue to play the full game to
find errors.

If you find an error or a Japanese text, open an
[issue](../../issues). Add a screenshot and tell us where it occurs.

## Known limits

- This version does not include link cable play (battle and trade with a
  second Game Boy). The title menu does not show the link option.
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

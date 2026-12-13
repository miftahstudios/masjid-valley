# Masjid Valley

A farming and community game from Miftah Studios. Grow crops, get to know the townspeople and restore the valley's old masjid.

This repository holds the built game. `assets/` is the compiled output (made with Phaser); `fit.css` is a small stylesheet that fits the game to phones. The source project is kept elsewhere.

- Free, with no ads, accounts or trackers. Progress is saved on the device.
- The only music is a duff rhythm, and it can be turned off.
- Religious text and recitation are marked `[PLACEHOLDER — to be supplied]` until reviewed sources are added.

Keys: WASD or arrows move, C uses a tool, X interacts, E menu, F journal, M map. Touch buttons appear on touch screens.

Two edits were made to the compiled script after the build, and a rebuild must carry them over: the touch Menu and Interact buttons listen for `click` instead of `pointerdown` (otherwise the window they open closes again at once), and one line of a villager's dialogue was reworded.

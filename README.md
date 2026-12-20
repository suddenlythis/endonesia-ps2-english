# Endonesia (PlayStation 2) English translation v1.0

An unofficial fan translation patch for **Endonesia** (エンドネシア).
It contains only the changes to the game's disc image, not the game. You need your own disc image
of **Endonesia (Japan)** (SLPM-62047, one CD), the Redump version.

Endonesia is a game about a boy on a strange island, from Vanpool, a studio of former Love-de-Lic
staff, in the family of the video games 'moon' and 'UFO'. There are no battles and no experience points.
You watch the islanders, animals and plants, learn when and where things happen, and use the boy's
power, emo, to free the gods who have been turned to stone.

A fifth-grade boy is playing his recorder in a park. On his way home he gets on a swing, and he
wakes on Endonesia, an island in the south made of clay. Castaways from all over the world live
there, each with a small sorrow of their own. The same ten days repeat until he does what he came
to do, and he is the only one who knows it.

**[Download the patch (v1.0)](https://github.com/suddenlythis/endonesia-ps2-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.webp" alt="Title screen">
</p>

## Progress

Version 1.0: the whole game is translated, the story, the gods, the menus and the pictures with
text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font in the speech balloons, the captions and the menus |
| Story | Done | The opening, every zone, the castaways, the natives, both endings and the staff-roll epilogue |
| The gods | Done | All 50 gods and their scenes. The gods keep their Japanese names, and a Reference Note explains each joke |
| Divine Bulletin Board | Done | Every post on the board, and the Map God's notes on each area |
| Items and menus | Done | Item names, rewards and trophies, the menus, riddles and the memory-card messages |
| Name entry | Done | The hero's name is entered in English letters |
| Pictures with text | Done | Both title logos in English, the title signs, the meters, the menus, the zone names, Game Over and more |
| Tested on | PCSX2 | |

Details are in [What is in English](#what-is-in-english),
[What was changed in the game](#what-was-changed-in-the-game),
[Not translated](#not-translated) and [Known issues](#known-issues) below.

## About the game

| | |
|---|---|
| Released | 31 May 2001, Japan only |
| Publisher | Enix |
| Developer | Vanpool |
| Platform | PlayStation 2, one CD |
| Product code | SLPM-62047 |

**The island.** The field is built from clay and dioramas. The castaways, the animals and the
natives keep their own schedules, and many things happen only on one day at one time.

**Emo.** The boy collects emo, feelings such as Hungry, Lonely or Frustrated, and gives them to people,
animals and things. The right emo at the right moment frees a god from its statue.

**The gods.** About fifty gods sleep in stone statues all over the island. Their names are puns on
celebrities, films and brands, and each one has a short scene when it wakes.

**The ten days.** The island runs on a cycle of ten days. After the tenth day everything goes back to
the first, and the people and animals do the same things again. Freed gods stay free.

**The voices.** Everyone on the island speaks a language of nonsense sounds, so every line in the
game is written on screen. Nothing spoken needs translating.

## Screenshots

| | |
|---|---|
| ![The boy gets on the swing, which starts the game](screenshots/02_swing.png) | ![The God of Names speaks, with a Reference Note about his name](screenshots/03_god_dialogue.png) |
| ![Saya's letter to her mother](screenshots/04_saya.png) | ![The Endonesia logo in the opening](screenshots/05_logo.png) |
| ![The natives find the boy asleep](screenshots/06_natives.png) | ![The first emo, Hungry](screenshots/07_hungry.png) |
| ![Hungry at work on the Mushroom Dog](screenshots/08_mushroom_dog.png) | ![Entering the hero's name](screenshots/09_name_entry.png) |
| ![Exploring the island](screenshots/10_island.png) | ![The pond](screenshots/11_pond.png) |
| ![An item, the Doggy Mushroom](screenshots/12_item.png) |    |

## How to Patch

Short version: patch your `Endonesia (Japan).bin` with the `.xdelta` file, save the result as
`Endonesia (English).bin`, put the `Endonesia (English).cue` from the zip next to it, and open it in
your emulator.

Full instructions, with the checksums to verify your image and the result, are in
[INSTALL.md](INSTALL.md).

Start a new game. A save state made on the Japanese game keeps the old program and text in memory,
so boot the game fresh instead.

## About this translation

**The game's tone.** Endonesia is deadpan and silly, full of jokes, and under it there is a quiet
loneliness, because every castaway is stranded with a sorrow of their own. The translation keeps
both, the jokes as sharp as they are and the sad lines as plain as they are, neither softened nor
made cruder.

**Each in their own voice.** Steve always makes a tree pun, Mr. P flips his syllables, Masanov ends
everything with "you see", the Great God is chummy and a little pompous. Each character keeps the
habits they have in Japanese.

**The gods' names.** The Japanese names are puns on celebrities, brands and plain wordplay. They are
kept as they are, in English letters, for example the God of Names, Futabatei Shimei. When such a
god appears, a small "Reference Note" box explains the joke. The same box explains a few Japanese
references in the gods' scenes, such as the folk tale of Urashima Taro. The brush-lettered Japanese
name stays on the god's picture as art.

**Japan stays Japan.** The boy comes from Tokyo, and the signs of his city stay as they are.

## What is in English

- The whole script: the opening, every zone, the castaways, the natives, the gods, both endings and
  the epilogue quotes in the staff roll, 4,282 lines in all.
- All 50 gods, with their names in English letters and Reference Notes for the Japanese jokes.
- The Divine Bulletin Board, where the freed gods post, and the Map God's notes on each area.
- Item names, rewards, trophies, riddles, the menus and the memory-card messages.
- Name entry in English letters, and the hero's name everywhere it appears.
- Pictures with text: the title logo and the big logo, redrawn in English, the copyright line, the
  title signs (Press START, Keep going, Begin!), the meters (Energy, Tummy, Sleep), the Mandala and
  Map menus, the zone names, the staff page, Game Over, "100 Years Later", the name-entry buttons and
  the God of Encouragement's brush poem.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws
its text. Nothing about the rules, the timing, the events or the story was changed.

- A proportional English font, drawn by new code in the speech balloons, the captions, the board
  and the menus.
- The English text is stored in the space the Japanese font used inside the program. The data file
  that holds the script keeps its size, and nothing on the disc moves.
- The name-entry grid takes English letters.
- The number counters keep the game's own digits.
- Pictures with Japanese lettering were redrawn with the same colours and palettes. The two title
  logos were drawn anew in English, and the animated title logo keeps its wobble.

## Not translated

- The brush-lettered god names on the gods' pictures, which are art. Each god's name is written
  above it in English letters.
- The small kana sprites of the staff roll at the end.
- The street signs of Tokyo in the opening, which are part of the scenery.

## Known issues

- Start a new game. A game saved with the Japanese version was not tested with the patch.
- In some captions the hero's name is drawn with wide gaps between its letters, for example
  "I'm K a i !".
- The two endings and the staff roll were translated and reviewed, but have not yet been played
  through on this version. If anything there looks wrong, please report it.

If you find a problem, please open an issue and say where in the game, in which zone, and on which
day and at what time it happened.

## Technical

- The patch changes one file, the disc image's `.bin`. The patched image has the same size as the
  original, 374,029,152 bytes, and only 634 of its sectors change.
- The patch is made against the image with the checksum in [INSTALL.md](INSTALL.md) and will not
  apply to any other file.
- A save state made on the Japanese game keeps the old program and text in memory, so boot the game
  fresh after patching.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-19 | First release. The whole game, story, gods, board, items, menus and pictures with text |

---

This is an unofficial, non-commercial fan work. Endonesia and everything in it belong to their
owners. The patch contains no game data that can be used without an original disc image.

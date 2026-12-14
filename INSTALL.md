# Installing Endonesia, the English translation (v1.0)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of Endonesia (Japan), the Redump version.

## What you need

- **Endonesia (Japan)** (product code SLPM-62047), as in the Redump version: one `.bin` file with
  its `.cue`.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Endonesia (Japan).bin` | 374,029,152 bytes | `380f42e157bcf388816a30bdf3e6ad0695a2c206` |

  (CRC-32 `a4fd845b`, MD5 `22feb5e0dd6bb9d27ec7a39572bbc55d`.)

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. The download does not include a
  patching program.
- About 1 GB of free disk space.
- A PlayStation 2 emulator, such as PCSX2.

## What is in the zip

| File | What it is |
|---|---|
| `Endonesia-EN-v1.0.xdelta` | The patch for the disc image |
| `Endonesia (English).cue` | The cue sheet for the patched image |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Endonesia (Japan).bin`
2. XDelta patch = `Endonesia-EN-v1.0.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Endonesia (English).bin`.

### With the command line

```
xdelta3 -d -s "Endonesia (Japan).bin" Endonesia-EN-v1.0.xdelta "Endonesia (English).bin"
```

Put `Endonesia (English).cue` from the zip in the same folder as `Endonesia (English).bin`, and open
the `.cue` in your emulator. PCSX2 can also open the `.bin` directly.

### Check the result

| File | Size | SHA-1 after patching |
|---|---|---|
| `Endonesia (English).bin` | 374,029,152 bytes | `7e7f80c8d18c1bd38dc13e896dd47cdf4736a49e` |

The patched image has the same size as the original.

## After patching

Start a new game. An emulator save state made on the Japanese game keeps the old program and text
in memory, so boot the game fresh instead.

On the title screen, press START, then choose Begin! for a new game or Keep going to continue.

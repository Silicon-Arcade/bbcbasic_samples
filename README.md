# BBC BASIC Samples

These are the BBC BASIC programs referenced in Book 2, *BBC Micro Expansion Set*.

The same programs are also in the `hostfs` folder of the `bbcmicro_ref_imp` repo.

## Programs

| Program   | Description                                         |
|-----------|-----------------------------------------------------|
| `COVER1`  | The Book 1 cover, redrawn in Mode 7                 |
| `COVER2`  | The Book 2 cover, redrawn in Mode 7                 |
| `FRACTAL` | An interactive Mandelbrot explorer in Mode 7        |
| `RAGTIME` | *The Entertainer* by Scott Joplin, in three voices  |

## File types

Each program comes in two formats:

- **Tokenized** (no extension, e.g. `FRACTAL`): the program as the BBC Micro saves it with `SAVE`. BASIC keywords are stored as single-byte tokens. Load it on a BBC Micro or emulator with `LOAD "FRACTAL"` or `CHAIN "FRACTAL"`.
- **Plain text** (`.txt`, e.g. `FRACTAL.txt`): a readable listing of the same program, for viewing in an editor or on GitHub.

# Radio Songs

**The song library for [FractalRadio](https://github.com/SashaWildfang/FractalRadio)**, the Fractal Network's
in-game radio: note block songs (`.nbs`), one folder per genre.

**Built by Sasha Wildfang for Fractal Network.**

---

## What's here

**366 songs** in 11 genres. Each folder is a genre in the radio's menu:

| Genre | Songs |
|---|---|
| Electronic | 134 |
| Pop | 45 |
| Rock | 42 |
| Games | 39 |
| Anime | 27 |
| TV & Film | 22 |
| Christmas | 15 |
| Memes | 14 |
| Hip-Hop | 11 |
| Classical & Jazz | 10 |
| Anthems | 7 |

## How servers stay in sync

Servers running FractalRadio read `index.json` on every start-up (or `/radio download`) and match this repository:

- songs added or changed here are downloaded,
- songs removed here are removed from the servers,
- songs an admin added to a server by hand are never touched.

`index.json` lists every song with its path, size and SHA-1, which is how a server knows a song changed. A server
can use a different library by pointing `downloads.repository` in FractalRadio's `config.yml` at it.

## Adding or removing songs

1. Put `.nbs` files in a genre folder, for example `Electronic/`. A new folder becomes a new genre in the menu.
2. Name each file **`Artist - Title.nbs`**. That's exactly what players see.
3. Keep songs between **1m 30s and 4m 30s** (servers can change the limits in `config.yml`), and use vanilla note
   block instruments. Songs built mostly on custom instruments are skipped.
4. Rebuild the index, then commit and push:

   ```bash
   python update_index.py
   ```

   It writes `index.json` from every `.nbs` file (folders starting with `.` are ignored).

Servers pick up the changes on their next restart or `/radio download`.

## Checking how a song sounds

FractalRadio's `tools/` folder has `render_song.py`, which renders a song to a `.wav` the way the radio plays it,
and `check_songs.py`, which compares how songs sound with a resource pack's note sounds.

## Credits

Songs from [Note Block World](https://noteblock.world) are credited in [`CREDITS.md`](CREDITS.md) and shared under
their CC BY-SA 4.0 licence.

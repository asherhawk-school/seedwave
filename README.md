# Seedwave

A streaming-style music player where every song is composed and synthesized live in your browser. There are no audio files. Each track grows from a single number (its seed), and the same seed always plays the same song.

## Run it

Open `index.html` in a modern browser and press play. There is nothing to install or build.

To serve it locally instead:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## What's inside

- **Six sounds:** Lo-fi, Synthwave, Deep House, Ambient, Chiptune and Trap. Each has its own drums, bass, chords, lead and effects.
- **Daily Mixes** that change each day, plus mood playlists and fresh singles.
- **Search becomes a playlist:** type a mood, place or memory, and your words become the seed for 12 new songs.
- **Endless autoplay:** when a queue runs out, more songs in the same style are composed.
- **Regenerate** any playlist, or add 5 more songs to it.
- **Song map:** see a song's intro, verses, hooks, breaks and outro, and click any section to jump to it.
- **Live visualizer** and the song's key, tempo, swing and seed.
- **Liked Songs** are saved in your browser's local storage as seeds.
- **Works on phones,** with a mini player, bottom tabs and a full-screen now-playing view.
- **Keyboard:** Space plays or pauses. Left and right arrows skip back or forward 5 seconds.

## How a song is made

1. **Metadata:** the seed picks a tempo, key, mode (major, minor, Dorian and others), swing amount, title, artist and a structure of 4- and 8-bar sections (intro, verse, hook, break, outro) that lasts about 2½ to 3½ minutes.
2. **Composition:** two chord progressions are chosen (one for verses, one for hooks). A short melodic motif is written relative to each chord, so it moves with the harmony. Drum, bass and comping patterns come from per-genre libraries, and each section turns its own layers on or off.
3. **Synthesis:** a lookahead scheduler running in a Web Worker queues each bar with the Web Audio API. Every voice is built from oscillators, noise, filters and envelopes: FM electric piano, detuned saw pads, pulse-wave chiptune leads, distorted 808s and gated snares. These run through a shared convolution reverb, tempo-synced delay and compressor. Lo-fi adds tape wobble and vinyl crackle.
4. **Arrangement:** filter sweeps open the intros and close the outros, breaks are darker, risers lead into hooks, and a crash marks each hook.

Cover art is drawn the same way, on a canvas from the track's seed.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)

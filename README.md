<p align="center"><img src="docs/icon.svg" width="112" alt="refrain"></p>

# refrain

[Website and samples](https://javimosch.github.io/refrain/)

Free for noncommercial use. **Commercial use needs a licence: javi@intrane.fr** ([terms](COMMERCIAL.md)).

Game sound effects and loopable music from a short text file, for agents. One native binary, no samples.

    curl -fsSLO https://github.com/javimosch/refrain/releases/latest/download/refrain-linux-x86_64
    curl -fsSLO https://github.com/javimosch/refrain/releases/latest/download/refrain-linux-x86_64.sha256
    sha256sum -c refrain-linux-x86_64.sha256
    chmod +x refrain-linux-x86_64 && ./refrain-linux-x86_64 install     # ~/.local/bin/refrain

    refrain new --style lofi --seed 7       # writes lofi_7.ref
    refrain render lofi_7.ref --out out     # one WAV per block, JSON on stdout
    refrain guide                           # the file format

## In a game

    refrain render song.ref --stems --ogg --out music    # NAME.calm|tension|combat + the full mix
    refrain render fx.ref --variants 8 --out fx          # NAME_1..NAME_8

The layers have the same length and add up to the mix (before its limiter). In Godot 4.3+, put them in one
`AudioStreamSynchronized` and fade them:

    var music := AudioStreamSynchronized.new()
    music.stream_count = 3
    for i in 3:
        music.set_sync_stream(i, load("res://music/song.%s.wav" % ["calm", "tension", "combat"][i]))
    $AudioStreamPlayer.stream = music
    $AudioStreamPlayer.play()
    music.set_sync_stream_volume(2, -60.0)   # combat off; raise to 0 when the fight starts

WAV music carries its loop points (Godot reads them by default). For OGG, tick **Loop** in Godot's import settings.

## Layer recordings

Synthesis alone does not make a convincing gunshot or explosion. `sample` layers a real recording into an `sfx` block, so you bring
the recordings (CC0 or licensed: refrain ships none) and refrain does the layering, timing, pitch, filtering, distance, echo and variants:

    sfx tank_gun
      sample raw/gun_close.wav gain 1.0
      sample raw/boom_low.wav at 0.02 pitch 0.8 low 600
      brown dur 2 decay 0.5 low 250 gain 0.4        # synthetic rumble under the recording
      reverb 0.3
      echo 0.45 0.2 0.25

`FILE` is relative to the `.ref` file. WAV (16 or 24-bit) loads directly; ogg, flac, mp3 and float WAV need ffmpeg. Keys: `skip S` (start inside
the recording), `pitch RATIO` (or a glide, `pitch 2>0.5`), and the usual `at`, `dur`, `gain`, `low`, `high`, `drive`, `pan`, `attack`, `decay`. With no `dur` the whole recording plays.
`--variants N` changes the pitch and level of each layer slightly. `pink`, `brown` and `crackle` (sparse clicks) add synthetic layers. Any layer can have a resonant filter sweep (`from HZ low HZ res 0.9`) and tremolo (`am HZ DEPTH`) for whines and buzzes.

Styles: chiptune, synthwave, lofi, cinematic, ambient, fantasy.

`refrain check out/*.wav [--image]` reports peak, loudness (LUFS), clipping and the loop join.
`refrain update` replaces the binary with the latest release, after checking its sha256.
Linux x86-64. `--ogg` and `check --image` need ffmpeg; `update` needs curl.

## Telemetry

refrain sends anonymous usage counts after `new`, `render` and `check`: tool, version, install/run/error, verb, OS,
architecture, exit class and time. No identity, arguments, file names, paths or your data. It says so on stderr the first time.
`refrain telemetry` prints the exact payload. Turn it off with `REFRAIN_TELEMETRY=0`, `DO_NOT_TRACK=1` or
`refrain telemetry --off`; it is off in CI. It waits at most 2 seconds and never changes output or exit code.

More from [Machin Technologies](https://machin-technologies.intrane.fr).

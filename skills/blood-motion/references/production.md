# Building a film

## Tools

Use Python 3.9 or newer, [Blood](https://blood-lang.org) (tested with 0.0.25), and FFmpeg with libx264, AAC and ffprobe on PATH. First build fetches the dependencies pinned in `package.lock`. Check the installed compiler with `blood --version`, `blood guide` and `blood show <symbol>`. Keep the lockfile with the project. Python prepares timing, Blood renders SVG frames and synthesizes and mixes sound, FFmpeg encodes the deliverable.

## Storyboard

Each object in the `story.json` array is one shot. Example for a recorded interview followed by an illustration with a voiceover.

```json
[
  {"scene":"studio_left","seconds":3,"wav":"clips/question.wav","line":"How far can one ride?"},
  {"scene":"bicycle","seconds":5,"sound":"sweep","line":"Start with the hill just outside town."}
]
```

- `scene` names a Blood function. `seconds` is the minimum duration (1 to 600). A voice starts 160 ms in, with at least 440 ms after the clip. Durations round up to a 30 fps grid so draft and final cuts agree.
- `line` supplies caption text and optional speech. Keep one short spoken unit per shot. Subdivision of longer subtitles is approximate. Use separate WAV clips for exact phrase boundaries. Omit the line to leave a shot uncaptioned.
- `wav` selects a recording inside the project, even in narration mode. Keep inputs outside the generated `out/` folder. FFmpeg converts them to mono PCM. Both `studio_left` and `studio_right` animate a waveform from that shot’s audio. A silent studio has a flat waveform.
- Optional incoming `join` values are `cut` (default), `page`, `gear`, `joint`, `clock` or `yarn`. Optional `sound` values are `none`, `chime`, `sweep`, `page`, `sparkle` or `pop`. Edit `score.blood` for the musical theme and `timeline.py` for cue placement. Music starts on films at least 2.5 seconds long.

## New artwork

Add a function in `scenes.blood` with a lowercase snake_case name. Use the same name in the storyboard. The function receives local progress from zero to one and returns an SVG fragment. For example, animate a fictional satellite passing in front of a planet.

```blood
fn transit(p:f32) -> str {
    let v=nebula(4.0*p)
    v.push(at("globe",800.0,450.0,1.35,22.0*p))
    let x=100.0+1400.0*ease(p,0.0,1.0)
    v.push(disc(x,372.0+155.0*p,53.0,"#170d39"))
    v
}
```

Keep full-canvas backgrounds opaque. Add reusable shapes to `art.svg` inside its defs or to `scenery.svg`, a fragment embedded in defs. Use local IDs. `drawing.blood` provides focus, lighting, particles, and wipes. `sky.blood` contains the continuous rooftop and ray diagram, followed by a lunar landscape. Study `bicycle`, `train`, `vinyl` and `concert` in `scenes.blood` and `examples.blood` for other subjects. `schedule.blood` is regenerated, so edit the storyboard or compiler instead.

## Narration and review

Plain `python3 render.py draft` uses music, effects, supplied clips and optional captions. For local English TTS, install [uv](https://docs.astral.sh/uv/) and place [Kokoro ONNX v1.0 files](https://github.com/thewh1teagle/kokoro-onnx/releases/tag/model-files-v1.0) under `$KOKORO_HOME/models/kokoro-v1.0.onnx` and `$KOKORO_HOME/voices/voices-v1.0.bin`. The default root is `~/.cache/hyperframes/tts`. Set `KOKORO_VOICE` to change the English voice. The first narrated run can fetch Python 3.12 and packages via uv. Model files are separate. Unchanged voice lines are cached in out.

```sh
python3 render.py draft --narrate
python3 render.py still --at 2.5 --narrate
python3 render.py final --narrate
```

The draft is 960 × 540 at 30 fps. Stills use a 60 fps frame index. Final is 1920 × 1080 at 60 fps with stereo AAC and selectable captions when text is present. Use `--jobs 1` on small machines. Keep `out/captions.srt` alongside the matching export when sharing it separately. The next run regenerates intermediates. Re-render a given project one job at a time. If a segment fails, sample the reported interval with stills to isolate uncovered corners or invalid SVG.

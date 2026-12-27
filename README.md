# Blood Motion

An agent skill for making animated explainers with [Blood](https://blood-lang.org). Start with a working film, change the story, and draw new scenes in code. The same project produces quick drafts and a 1080p60 master.

![An observer follows a copper Moon. A light diagram gives way to an astronaut watching an eclipse from the lunar surface.](media/eclipse.gif)

[Watch the 17-second example with narration and music](media/eclipse.mp4) · [Read the storyboard](skills/blood-motion/assets/film/story.json) · [Explore the animation](skills/blood-motion/assets/film/sky.blood)

## Install the skill

For Codex, run this once from any directory with Node.js and [the skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add alexanderop/blood-motion --skill blood-motion -g -a codex
```

For another compatible agent, omit `-a codex` and choose the agent during installation. Start a new session and try a prompt like this.

> Use $blood-motion to make a 30-second explainer about why a bicycle stays upright. Follow one cyclist from a wide mountain road down to the moving wheels. Write a short script, build original scenes, and export the MP4.

The skill gives your agent a local renderer, example artwork and production instructions. The agent writes the new shots. Changing only the script will keep the sample imagery.

## Render the sample yourself

Install [Blood 0.0.25](https://github.com/anomalyco/blood/releases/tag/v0.0.25), Python 3.9+ and [FFmpeg](https://ffmpeg.org/download.html) with ffprobe, libx264 and AAC on your PATH. Tested on macOS. Initial setup needs network access to fetch the locked Blood packages.

```sh
git clone https://github.com/alexanderop/blood-motion.git
python3 blood-motion/skills/blood-motion/scripts/new.py my-film
cd my-film
python3 render.py draft
python3 render.py still --at 2.5
python3 render.py final
```

Look in `out/` for the 540p30 draft, a full-size still and the 1080p60 final. These commands produce music, effects and selectable captions. Add a local WAV per shot or use `python3 render.py final --narrate` with [local Kokoro and uv configured](skills/blood-motion/references/production.md#narration-and-review) to include speech. No voice weights or podcast recordings ship with the skill.

## Make your own film

Edit [story.json](skills/blood-motion/assets/film/story.json) to set shots, minimum durations, voice clips, sounds and transitions. Recorded speech can extend a shot. The build recalculates later cues and subtitles. [scenes.blood](skills/blood-motion/assets/film/scenes.blood) maps progress through each shot to its artwork.

- **Camera and character motion** — Explore the telescope, lunar surface, cyclist, locomotive, record player and stage. Reuse props or add your own SVG paths.
- **Podcast studio** — Two microphones move with the conversation. A waveform follows the recorded speech.
- **Sound** — Blood synthesizes the score and effects, then mixes the voice clips. Python prepares timing and splits work across render processes. FFmpeg encodes the MP4.
- **Verification** — Each render runs Blood checks and tests, checks for uncovered corners and verifies frame count, timing, streams and decoding before replacing the output. Run `python3 tests/smoke.py` from the repository root for an end-to-end test without narration weights.

[Shot design guide](skills/blood-motion/references/direction.md) · [Storyboard fields and troubleshooting](skills/blood-motion/references/production.md) · [NASA’s eclipse explanation](https://science.nasa.gov/solar-system/moon/an-almost-total-lunar-eclipse/)

This is an independent project. The eclipse diagram is schematic. The sample uses the synthesized Kokoro af_heart voice. Review the terms for any additional models, fonts or recordings you choose to use.

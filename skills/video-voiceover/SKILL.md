---
name: "video-voiceover"
description: "Adds a warm, calm AI voiceover (Kokoro af_heart) to any video: writes narration for the ear, records timed clips, and mixes with ducked music. Use for voiceover, narration or VO requests."
---

# Video voiceover

Works for any video or brand. Take names, tone and timing from the current project, never from an earlier one.

## Defaults

- Voice: Kokoro-82M v1.0, `af_heart`, speed 1.0. Female, warm, calm. Runs locally, so the script text is not sent to a speech service.
- One narrator for the whole video.
- Quiet music bed that ducks under the voice, if the user supplies music.

Use these without asking unless the user wants something else. If they want a different voice, record the same line in two or three voices and let them choose. Voice prefixes: `af_` American female, `am_` American male, `bf_` British female, `bm_` British male. Set `lang` to `en-gb` for British voices.

## 1. Gather

Find the video (or its planned length), the scenes and their start times, any existing script, any music, and names that may be mispronounced. Watch frames from the video to get scene times if nobody gave them. Ask only for what cannot be found.

## 2. Write for the ear

- One idea per line, one line per scene or beat. Short sentences, plain words.
- Add to what is on screen instead of reading it out.
- Leave silence. Plan on about 2.3 words per second, and fill no more than about 75% of the running time.
- No contracted negation before a vowel: write "is not always", not "isn't always". The voice slurs it.
- Do not end a phrase on verb + "it", such as "just try it". The ending gets swallowed. End on a stronger word.
- Say the product name sparingly, about twice in a one-minute video.
- Write numbers, symbols and abbreviations the way they are spoken.

If the user supplied a final script, keep their wording and suggest changes separately. If you wrote the script, show it to them, and record without waiting unless they asked to approve it first.

## 3. Fix pronunciation

Keep the correct spelling on screen and in captions. Change only the text sent to the voice, using the `say` map: written form to a sound-alike. Example: the brand ZinQ is spoken as "zinc", so `"say": {"ZinQ": "zinc"}`. Build a new map for each project. If you do not know how a name is said, ask.

## 4. Set up

Needs Python, ffmpeg and ffprobe, plus:

```
pip install kokoro-onnx soundfile
```

Download both model files once (about 350 MB together) and reuse them:

- https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/kokoro-v1.0.onnx
- https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/voices-v1.0.bin

If the project already has a working Kokoro setup, use that.

## 5. Record and mix

Write `vo.json`. Only `lines` is required.

```json
{
  "voice": "af_heart",
  "speed": 1.0,
  "lang": "en-us",
  "models": ".",
  "gap": 0.35,
  "say": {"WrittenName": "spoken name"},
  "video": "input.mp4",
  "music": "bed.mp3",
  "music_volume": 0.18,
  "lines": [
    {"id": "s1", "text": "First line.", "at": 0.5},
    {"id": "s2", "text": "Second line.", "at": 5.0}
  ]
}
```

`at` is the start time in seconds. Without it, a line follows the previous one after `gap` seconds. Leave out `video` for audio only. Leave out `music` for voice only.

The mix replaces the video's original audio. If that audio matters, tell the user and mix it in as well.

Save this as `make_vo.py` and run `python make_vo.py vo.json OUTDIR`:

```python
import json, pathlib, re, subprocess, sys
import numpy as np, soundfile as sf
from kokoro_onnx import Kokoro

cfg = json.loads(pathlib.Path(sys.argv[1]).read_text(encoding="utf-8"))
out = pathlib.Path(sys.argv[2]); out.mkdir(parents=True, exist_ok=True)
voice, speed = cfg.get("voice", "af_heart"), cfg.get("speed", 1.0)
lang, gap = cfg.get("lang", "en-us"), cfg.get("gap", 0.35)
models = pathlib.Path(cfg.get("models", "."))
tts = Kokoro(str(models / "kokoro-v1.0.onnx"), str(models / "voices-v1.0.bin"))

def spoken(text):
    for written, said in cfg.get("say", {}).items():
        text = re.sub(rf"(?<!\w){re.escape(written)}(?!\w)", lambda m: said, text, flags=re.I)
    return text

clips, cursor, log = [], 0.0, []
for i, line in enumerate(cfg["lines"], 1):
    name = line.get("id", f"s{i:02d}")
    text = spoken(line["text"])
    audio, sr = tts.create(text, voice=voice, speed=line.get("speed", speed), lang=lang)
    sf.write(out / f"{name}.wav", audio, sr)
    want, dur = line.get("at"), len(audio) / sr
    start = cursor if want is None else want
    if want is not None and clips and want < clips[-1][0] + clips[-1][2]:
        print(f"OVERLAP: {name} starts at {want}s, previous line ends at {clips[-1][0] + clips[-1][2]:.2f}s")
    clips.append((start, audio, dur)); cursor = start + dur + gap
    log.append(f"{name}\t{start:.2f}s\t{dur:.2f}s\t{text}")

track = np.zeros(int(max(s + d for s, _, d in clips) * sr) + sr // 2, dtype=np.float32)
for start, audio, _ in clips:
    p = int(start * sr); track[p:p + len(audio)] += audio
sf.write(out / "narration.wav", np.clip(track, -1, 1), sr)
head = f"Kokoro-82M v1.0, voice {voice}, speed {speed}\n{len(clips)} clips, {sum(c[2] for c in clips):.1f}s speech\n\n"
(out / "voice.txt").write_text(head + "\n".join(log) + "\n", encoding="utf-8")
print(head + "\n".join(log))

if cfg.get("video"):
    probe = subprocess.run(["ffprobe", "-v", "error", "-show_entries", "format=duration", "-of", "csv=p=0", cfg["video"]],
                           capture_output=True, text=True, check=True)
    length = float(probe.stdout)
    end = max(s + d for s, _, d in clips)
    if end > length:
        print(f"TOO LONG: speech ends at {end:.2f}s, video ends at {length:.2f}s and will cut it off")
    cmd = ["ffmpeg", "-y", "-v", "error", "-i", cfg["video"], "-i", str(out / "narration.wav")]
    voice_fx = "[1:a]aresample=48000,loudnorm=I=-16:TP=-1.5,aresample=48000,apad"
    if cfg.get("music"):
        cmd += ["-stream_loop", "-1", "-i", cfg["music"]]
        fx = (f"{voice_fx},asplit=2[v][key];[2:a]aresample=48000,volume={cfg.get('music_volume', 0.18)}[m];"
              "[m][key]sidechaincompress=threshold=0.03:ratio=8:attack=20:release=400[duck];"
              "[v][duck]amix=inputs=2:duration=longest:normalize=0,alimiter=limit=0.89:level=false[a]")
    else:
        fx = f"{voice_fx}[a]"
    cmd += ["-filter_complex", fx, "-map", "0:v", "-map", "[a]", "-c:v", "copy", "-c:a", "aac", "-b:a", "192k",
            "-t", str(length), str(out / "final.mp4")]
    subprocess.run(cmd, check=True)
    print("wrote", out / "final.mp4")
```

Output: one WAV per line, `narration.wav`, `voice.txt` (voice, timings and the exact spoken text) and `final.mp4`.

## 6. Check and deliver

- Fix every `OVERLAP` or `TOO LONG` message by trimming words or moving the start time. Do not speed the voice above about 1.1.
- Check that each line lands on its scene and that the video length is unchanged.
- You cannot judge pronunciation from the text. Ask the user to listen to names and unusual words, then adjust `say` and record again.
- Send the final video, or `narration.wav` if there is no video. Keep the original video untouched.

## Alternatives, only if the user asks

- Microsoft Edge neural voices: tell the user first that this sends the script text to Microsoft.
- Human narrator: make a recording sheet with each line's ID, start time, maximum length, text and a short tone note. Ask for one WAV per line, named by ID, then place them at the same times and use the same mix.